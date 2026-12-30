---
title: "碳基小模型蒸馏大模型之RL策略优化"
description: "从policy-based到actor-critic到xxx-policy-optimization"
publishDate: "2026-12-31T01:51:00+08:00"
tags: ["RL", "LLM"]
language: "Chinese"
---

还是觉得无论如何都应该写点东西。。写东西的时候可以强制我必须学习进去，进入某种心流的状态，无论如何都是好的...

我们考虑这样一个强化学习任务：机械臂。容易发现机械臂是一个连续动作，所有的关节都有自由度，每个自由度都可以施加一个连续的力矩，就无法为无限多个动作逐一输出 $Q$ 值。

我们可以再考虑另一个强化学习任务：大模型。大模型的词表巨大，是一个巨大离散动作空间，假设大模型使用了 DQN 的 argmax 策略，那么大模型势必会在每次都选择概率最高的词，而不是具有随机性的词。

因此针对连续动作空间，针对空间极大的离散空间，不能够再使用 DQN 的方法，或者说任何基于价值的方法都是不太行的，因此我们需要转向基于策略的方法。

## 策略梯度定理

想要建立基于策略的方法，就必须建立基于策略的梯度和更新方法，1992 年，Williams 在 REINFORCE 论文中证明：那个看似无法计算的梯度 $\nabla_\theta J(\theta)$，可以被转化为一个可以用采样来估计的形式。后来 Sutton 等人在 2000 年进一步推广和系统化了这一结果。

首先我们必须形容一个策略有多好，自然能够想到可以用来衡量的就是在所有可能的起点上，策略 $\pi_\theta$ 期望能累积的折扣回报。

$$
J(\theta) = \mathbb{E}_{\pi_\theta}\left[\sum_{t=0}^{\infty} \gamma^t r_t\right]
$$

然而我们会发现回报不仅取决于策略，还取决于未知的环境状态转移概率 $P(s' \mid s, a)$，在对环境未知的情况下，无法直接对环境进行求导。

$$
J(\theta) = \sum_{\tau} P(\tau \mid \theta) \left(\sum_{t=0}^{\infty} \gamma^t r_t\right)
$$

$$
P(\tau \mid \theta) = \underbrace{\rho_0(s_0)} \prod_{t=0}^{\infty} \underbrace{\pi_\theta(a_t \mid s_t)} \cdot \underbrace{P(s_{t+1} \mid s_t, a_t)}
$$

$$
\nabla_\theta J(\theta) = \sum_\tau \nabla_\theta P(\tau \mid \theta)\, R(\tau)
$$

然而 Williams 证明：目标函数 $J(\theta)$ 的梯度不依赖于环境的导数，只依赖于策略本身的导数。

（原文的证明想到 log 跟神谕似的，注意到这一块，这里采用现代教材的办法，虽然这个也挺神谕的）

我们把 $\nabla_\theta P(\tau \mid \theta)$ 先乘一个 $P(\tau \mid \theta)$，再除以一个 $P(\tau \mid \theta)$：

$$
\nabla_\theta P(\tau \mid \theta) = P(\tau \mid \theta) \cdot \frac{\nabla_\theta P(\tau \mid \theta)}{P(\tau \mid \theta)} = P(\tau \mid \theta)\, \nabla_\theta \log P(\tau \mid \theta)
$$

而此时我们对轨迹进行求导：

$$
\log P(\tau \mid \theta) = \log \rho_0(s_0) + \sum_{t=0}^{T-1} \log \pi_\theta(a_t \mid s_t) + \sum_{t=0}^{T-1} \log P(s_{t+1} \mid s_t, a_t)
$$

由于 $\rho_0(s_0)$ 和环境转移概率 $P(s_{t+1} \mid s_t, a_t)$ 都与 $\theta$ 无关，它们的梯度全部归零：

$$
\nabla_\theta \log P(\tau \mid \theta) = \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t \mid s_t)
$$

代回即得到最终的策略梯度：

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t \mid s_t) R(\tau) \right]
$$

这样一来我们就对折扣回报建立了基于策略梯度的更新方法。

### 引理

接下来会多次用到这个定理：

对任意状态 $s_t$，策略对数梯度的期望恒为 $0$：

$$
\mathbb{E}_{a_t \sim \pi_\theta(\cdot \mid s_t)}\big[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\big] = \sum_{a_t} \cancel{\pi_\theta(a_t \mid s_t)} \frac{\nabla_\theta \pi_\theta(a_t \mid s_t)}{\cancel{\pi_\theta(a_t \mid s_t)}} = \nabla_\theta \sum_{a_t}\pi_\theta(a_t \mid s_t) = \nabla_\theta 1 = 0
$$

这说明任何不依赖当前动作 $a_t$ 的量相关的期望均为 $0$。

## REINFORCE

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^{T-1} \nabla_\theta \log \pi_\theta(a_t \mid s_t) R(\tau) \right]
$$

REINFORCE 就是这个定理最朴素的实现：用蒙特卡洛采样来估计期望。

1. 用当前策略 $\pi_\theta$ 跑完一个完整的 episode，记录每一步的状态、动作和奖励
2. 对每一步，计算从那一步到 episode 结束的累积回报 $G_t = \sum_{k=t}^{T-1} \gamma^{k-t} r_{k+1}$
3. 给每一步的回报乘上 $\gamma^t$，用采样来估计梯度 $\nabla_\theta J(\theta) \approx \sum_t \gamma^t \nabla_\theta \log \pi_\theta(a_t \mid s_t) \cdot G_t$
4. 沿梯度方向更新参数：$\theta \leftarrow \theta + \alpha \nabla_\theta J(\theta)$

当然容易发现以上的 $R(\tau)$ 表示的是整条轨迹总回报，而对于 $t$ 时刻，$t$ 之前的回报都是不依赖当前动作的，由之前的引理可以知道，策略梯度实际上可以把过去的回报删掉：

记 $G_t = \sum_{k=t}^{T-1} \gamma^{k-t} r_{k+1}$ 为从 $t$ 时刻起的未来折扣回报：

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^{T-1} \gamma^t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, G_t\right]
$$

这样一来我们就在策略梯度不变的情况下，降低了策略梯度的方差。

## 策略梯度的改进

事实上我们还可以进一步改进策略梯度来使之更稳定。

比如我们可以考虑到：任何依赖状态的一个函数 $b(s_t)$ 都是可以被剔除的，例如取 $b(s_t) = V^{\pi_\theta}(s_t)$，即从状态 $s_t$ 出发的平均期望回报：

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^{T-1} \gamma^t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, \big(G_t - V^{\pi_\theta}(s_t)\big)\right]
$$

这个时候其实已经很接近优势函数的形式了，在期望上，上式就是优势函数：

$$
\mathbb{E}_{\tau}\Big[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\,\big(G_t - V^{\pi_\theta}(s_t)\big)\Big] = \mathbb{E}_{s_t, a_t}\Big[\,\mathbb{E}\big[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\,\big(G_t - V^{\pi_\theta}(s_t)\big) \mid s_t, a_t\big]\,\Big]
$$

$$
\mathbb{E}\big[G_t - V^{\pi_\theta}(s_t) \mid s_t, a_t\big] = \mathbb{E}\big[G_t \mid s_t, a_t\big] - \mathbb{E}\big[V^{\pi_\theta}(s_t) \mid s_t, a_t\big]
$$

$$
= \mathbb{E}_{s_t, a_t}\Big[\nabla_\theta \log \pi_\theta(a_t \mid s_t)\, A^{\pi_\theta}(s_t, a_t)\Big]
$$

但是问题就在于我们还是保持在 REINFORCE 的框架下，还是在用蒙特卡洛的方法来估计状态价值和动作价值，有没有别的办法来估计动作价值和状态价值呢？有的兄弟有的，估计动作价值和状态价值的被称为 Critic，具体的架构还是放到后文吧。

而后来优势函数转为了 TD 误差/GAE，就变成了经典的 PPO。

再后来因为 Critic 网络越来越撑不住了，就出现了没有 Critic 的 GRPO。

事实上我们已经初见端倪了，从以前到现在的主要工作，就是不断地改进策略梯度使之方差降低，而想要让方差降低，就肯定要不断地更新策略对数梯度的乘数，这个乘数也被称为权重信号。

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta}\left[\sum_{t=0}^{T-1} \gamma^t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, \Psi_t\right]
$$

| $\Psi_t$ 的取值 | 含义 | 对应算法 |
| --- | --- | --- |
| $R(\tau)$ | 整条轨迹总回报 | 原始 REINFORCE (Williams 1992) |
| $G_t$ | 从 $t$ 时刻起的未来回报 | 因果 REINFORCE |
| $G_t - b(s_t)$ | 未来回报减状态基线 | 带基线的 REINFORCE |
| $Q^{\pi_\theta}(s_t, a_t)$ | 动作价值函数 | Q Actor-Critic |
| $A^{\pi_\theta}(s_t, a_t) = Q^{\pi_\theta}(s_t, a_t) - V^{\pi_\theta}(s_t)$ | 优势函数 | A2C / A3C |
| $\delta_t = r_{t+1} + \gamma V^{\pi_\theta}(s_{t+1}) - V^{\pi_\theta}(s_t)$ 或 $\hat{A}_t^{\text{GAE}}$ | TD 误差 / 广义优势估计（GAE） | 现代 A2C / TRPO / PPO |

## Actor-Critic

类比于从蒙特卡洛方法转向时序差分方法，我们也可以通过单步估计的办法来解决 REINFORCE 中需要完整轨迹的问题吗？可以的兄弟可以的。

我们再次回忆贝尔曼期望方程：

$$
Q^{\pi_\theta}(s_t, a_t) = \mathbb{E}\big[r_{t+1} + \gamma V^{\pi_\theta}(s_{t+1}) \mid s_t, a_t\big]
$$

假如我们能够学习一个状态价值网络 $V_w(s)$，即可使用 $r_{t+1} + \gamma V_w(s_{t+1})$ 来替代 $G_t$，从而实现了自举：

替换掉 $G_t$ 后，优势的估计就变成了经典的 TD 误差：

$$
\delta_t = r_{t+1} + \gamma V_w(s_{t+1}) - V_w(s_t)
$$

$$
\nabla_\theta J(\theta) \approx \nabla_\theta \log \pi_\theta(a_t \mid s_t) \cdot \delta_t
$$

我们进一步降低了策略梯度的方差，不需要等 episode 结束即可更新，TD 误差仅涉及单步的随机性。

要计算 $\delta = r + \gamma V(s') - V(s)$，你需要知道 $V(s)$ 和 $V(s')$。但在真实问题中，$V$ 是未知的——需要一个网络来估计它。这个网络就是 Critic。

```
Actor（策略网络）           Critic（价值网络）
  输入：状态 s                 输入：状态 s
  输出：π_θ(a|s) 概率分布     输出：V_φ(s) 标量
  作用：选动作                作用：评估状态价值
  参数：θ                     参数：φ
```

Actor 和 Critic 共享输入状态 $s$，但输出不同：Actor 输出动作概率分布，Critic 输出价值标量。
它们通过优势函数 $A \approx \delta$ 协作：Critic 给出评估，Actor 根据评估调整行为。
Critic 本质上就是价值函数 $V(s)$ 的神经网络实现，它独立地学习每个状态的价值；Actor 则是策略 $\pi(a \mid s)$ 的神经网络实现，它根据 Critic 提供的评估来调整自己的行为。

### 实现

在工程上，Actor 和 Critic 既可以共享底层特征提取层，分出 Policy Head 和 Value Head，也可以做成两个完全独立的网络。

TD 目标：

$$
y_t = r_{t+1} + \gamma V_w(s_{t+1}) \cdot (1 - \text{done})
$$

TD 误差：

$$
\delta_t = y_t - V_w(s_t)
$$

Critic 损失函数：类比于回归任务，目标是让 $V_w(s_t)$ 尽量逼近 TD 目标 $y_t$：

$$
L_{\text{critic}}(w) = \frac{1}{2}\big(y_t.\text{detach}() - V_w(s_t)\big)^2
$$

Actor 损失函数：类比于分类任务，目标是选择优势动作：

$$
L_{\text{actor}}(\theta) = -\log \pi_\theta(a_t \mid s_t) \cdot \delta_t.\text{detach}()
$$

<details>
<summary>展开：detach() 是什么？</summary>

返回一个从当前计算图中分离出来的新 Tensor，该结果永远不需要计算梯度。

对 `detach()` 后的张量进行任何后续运算，反向传播 `backward()` 时梯度都不会回传到原张量及其之前的计算图。

因此在 Critic 网络和 Actor 网络中，都需要使用 `detach()` 来阻断反向传播，否则优化器为了降低 `actor_loss`，不仅会改 Actor 的参数，还会顺着 $\delta_t$ 去篡改 Critic 的参数。

类似的可以想到 DQN 的目标网络：这里其实体现了 On-Policy 和 Off-Policy 的区别：

由于 DQN 是 Off-Policy 的，所以如果只用 `detach()`，它只能冻结当前这一步的梯度；一旦主网络参数更新，由于相邻状态高度相似，下一轮算出的目标值 $Q(s_{t+1}, a')$ 也会立刻变化。
因此，DQN 必须额外复制一个独立的目标网络，把目标连续冻结很多步，才能保证训练效果。

相比之下，On-Policy 的 Actor-Critic 每次都用最新策略采样的在线数据，因此不需要目标网络。

</details>

当共享特征提取层时使用联合损失函数：

$$
L_{\text{total}} = L_{\text{actor}} + c_1 L_{\text{critic}} - c_2 H\big(\pi(\cdot \mid s)\big)
$$

$H$ 表示熵正则项：

$$
H\big(\pi(\cdot \mid s)\big) = -\sum_{a} \pi(a \mid s) \log \pi(a \mid s)
$$

熵越大，动作概率越均匀，策略越随机，探索性越强。

Actor-Critic 几乎使用 TD 方法来训练 Critic：

1. **交互**：在状态 $s$ 下，Actor 选择动作 $a$，环境返回 $r$ 和 $s'$
2. **前向传播**：Critic 计算当前预测 $V_\phi(s)$ 和下一步预测 $V_\phi(s')$
3. **计算 TD Error**：$\delta = r + \gamma V_\phi(s') - V_\phi(s)$
4. **更新 Critic**：用 $\delta^2$ 作为损失更新 Critic 的参数 $\phi$
5. **更新 Actor**：用 $\delta$ 作为优势估计更新 Actor 的参数 $\theta$

## 近端策略优化/PPO

在 Actor-Critic 进入现代强化学习之后，众多科技巨头竞相提出了自己的策略优化方法，例如 AlphaGo 的 MCTS、机器人的 SAC、星际争霸 2 的 V-Trace，然而最后脱颖而出成为大模型强化学习主流的是 OpenAI 提出的 PPO。

我累了，就这样吧放假再写。。

## 结语

自认为写的还是很好的，一脉相承，简单直观，虽然刨去了很多代码上的东西，但是那个就是 PyTorch 的比较细致的东西了。

或许不应该从纯粹的功利和效率的角度看待写博客的事情，认为 AI 会替代自己是悲观的，认为自己会在 RSI 建立功勋是自大的，今天的你我，在什么地方，在北邮或者 MIT、在 DeepSeek 或者 Anthropic，对 20 年后的贡献恐怕没有百分之一的区别，残忍的 Scaling Law 会抹去一切，得知这些，所做一切事的发心，都应当是为了自己的爱好和快乐或者钱，然后用钱去换别的爱好和快乐。

just for fun！
