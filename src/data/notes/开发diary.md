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
