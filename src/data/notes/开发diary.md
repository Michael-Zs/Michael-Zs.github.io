---
title: "开发Diary"
description: ""
pubDate: 2026-12-03
tags: []
---
# 12.3
在使用多agent同步开发的时候，项目管理要做好隔离
特别是需要多机配合的代码，需要做好版本控制
先尝试使用worktree

需要一个todo list
何时分开worktree，合适合并

分为几个概念：
要干的事（会修改代码仓库）：（可以使用worktree），使用TODO记录
要测试/在测试/要运行的最终目标：写在TODO的goal，进行记录

对于一个很大的项目，需要几个东西来保证一致性：
对于节点的拆分，把关，把流程固化
在每个节点，进行可视化/分析/回测

# 12.4
数据的拆分，把config以及可变的拆分出来，做成配置文件

二值化

----
单卡 batch size 32

2000steps（6个epoch），每个epoch保存一次，最后也保存

数据集load是不放回还是随机采样

验证集，不要了，全去训练

learning rate warmup到200之后，不要退火，保持峰值learning rate

----
可以开一个NOTES.md 自己手写一些记忆

在写TODO的时候加(module)对于todo进行分区，这样在worktree多agent的时候，可以让多个不conflict的TODO去同时

模型编译

-----
forcing? 学习输出坐标，抽一个预测头
蒸馏？ VGGT? backbone
在inference的时候不用输出
重建相对位置

类似ViT的思路？

某些token拉个头

actor critic?

world model 动力学？

# 12.5
我做的决策有什么用呢？如果不做决策，让AI自己干下去，会怎么样

- [ ] gemini
- [ ] claude

how to manage opencode sessions?

![](attachments/Pasted%20image%2020261205103749.png)
to fix this, I may redesign the input and output process, modularization

什么部分的代码，是只用一次，所以可以让AI随便干
什么需要给他框架，和架构设计

colah.github.io
robopser
eponaX

可以试试看AGENTS.md

https://arxiv.org/pdf/2410.06940 REPRESENTATION ALIGNMENT FOR GENERATION : TRAINING DIFFUSION TRANSFORMERS I S EASIER THAN YOU THINK
https://arxiv.org/pdf/2510.12276v2 SPATIAL FORCING

![](attachments/Pasted%20image%2020261205114603.png)

针对性的大脑记忆训练，多agent，多TODO

# 12.6
复现和一次性脏活，可以使用GPT，
机构化的工作，使用opencode等agent

如何管理我的prompt树？有些prompt节点我希望保留
在使用之前，好习惯，先/rename

----
session与prompt管理，
我现在已经养成了对于每个feature的session，使用rename，并且对于一次性临时对话，开新窗口使用/fork继续，用完关闭

/timeline很好用

对于模型，我也要写好文档，每次eval，他的openloop eval rrd以及真机视频

# 12.9
多学习，数学
代码未来看的机会很多

# 12.12
规划一下近期的学习方向，
- [ ] 蒸馏一个模型试试
- [ ] RL（课程
- [ ] 复现一篇论文
- [ ] 精读一篇论文
- [ ] 玩一玩scaac sim

https://www.bilibili.com/video/BV1nPCVzFEuN/?trackid=web_pegasus_0.router-web-pegasus-2479516-gfll4.1797156222732.748&spm_id_from=333.1007.tianma.4-4-14.click&vd_source=e2845475854f731bb7132d922cd543d8

https://space.bilibili.com/3747590178868158
具身学习up主

# 12.15
- [ ] lingbot-vla 2.0
