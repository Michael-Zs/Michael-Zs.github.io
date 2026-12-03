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
