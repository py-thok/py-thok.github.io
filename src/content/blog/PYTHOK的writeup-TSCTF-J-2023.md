---
title: "PYTHOK的writeup TSCTF-J 2023"
description: "本篇wp包括但不限于： 很菜很菜的密码技术 很守规矩的misc/web 绞尽脑汁都想不出来的abstract 等等等等"
publishDate: "2023-09-25 10:00:00"
tags: ["CTF", "Crypto", "Web", "Misc", "TSCTF"]
language: "Chinese"
---

本篇wp包括但不限于：

很菜很菜的密码技术 很守规矩的misc/web 绞尽脑汁都想不出来的abstract 等等等等

感谢各位crypto大佬的狠狠鞭策 

明天还要上课实在没有时间 粗略写写wp 还望各位佬见谅qwq

## MISC

#### 尊嘟假嘟

听题目所给mp3音频，推测应为摩斯密码

丢进au看频谱图!![img](/pic/6.png)

打出摩斯密码转译

#### 异世相遇

###### 

看图知ifs国金中心 原神

搜索关键词得该活动地点位于长沙 角色为提那里 科莱（不玩原神真的知道吗

#### 白夜

等24小时（虔诚

似乎有什么修改器？但我不会（

#### Violet

由[hint](https://www.cnblogs.com/xihui/p/11712662.html)知其为纠错码

1到25换算为二进制 为1的就是对应的纠错码

比如23对应16+4+2+1即为10111说明16 4 2 1即为其纠错码

搓代码

但是不会写脚本 所以就手搓了100个...

#### get the file on blockchain

ipfs题 新东西的应用

将所给cid转码为base58

```python
import base58
base58.b58encode_int(int("1220eb82ecca07c85628a9e6a56a76d6d2c18c93998a727a95c332ca09148a27cccb", 16))
```

运行结果为b'QmeBzJtRrENPMbsXmueBpA6KB9wgsioRPwLF3WVMdHZRz2'

丢进ipfs（正常的好像工作不了不知道为啥。。。

[here]: https://ipfs-checker.1kbtool.com/QmeBzJtRrENPMbsXmueBpA6KB9wgsioRPwLF3WVMdHZRz2

![img](/pic/2.png)

## CRYPTO

#### babyRSA

赶时间取巧了 第一个没做

最后一个为e与phi不互质的情况 取e的因数223与phin求逆元再乘3得d

倒数第三个为[给定dp情况](https://blog.csdn.net/weixin_45369385/article/details/109208109) 

倒数第二个为读代码知e较小且给定多组nc 低加密指数攻击（太懒了就不放代码了

### morethanonce

一个异或题 先打空格和给定密文异或得首字母必为“C” 推测五个元音，直到异或结果均不为乱码

得其为CO

然后单词之间常有空格 补全单词或者用空格异或可解出

### 4k+1

似乎是某种算法？由费马平方和定理知 在某个数是质数的情况下 其为4k+1是其能分解为两数平方和的充要条件 其实应该丢进factordb因式分解的... 但是我试了个网站。。。![img](/pic/3.png)找到pq得解

### Mathematics

给定ne方程

消去e 得![img](/pic/7.PNG)

因式分解得pq

## WEB

#### 十年之约

当然是手打的了（想方法花的时间可能更多

#### must be bot

提交第一次后发现post格式

敲代码提供post文本（需要用到eval函数

运行八次（因为不会写脚本

![img](/pic/4.png)

![img](/pic/5.png)

## REVERSE&PWN

笑死完全不会做

### ABSTRACT

抽象到窒息

#### music

yjzzlzj, cxczlmy 北邮校歌

严谨在这里铸就 抽象从这里萌芽

#### music_revenge

```
sxnsylmdhx
```

搜索李诞 歌

得毛不易歌曲若有缘由最后一句 实现你所有浪漫的幻想

#### abstract

人生得意须尽欢莫使金樽空对月

```
😆💲📈🎉
😭🍺  🌙
```