---
title: "llm-agents"
description: ""
pubDate: 2026-12-17
tags: []
---
使用opencode
使用@general来启动subagent，他工作完会主动给主对话发信息
使用worktree
compact

## subagent
主agent可以调用，完成后会主动返回消息
主agent可以向运行中的subagent追加命令
只能等待子agent回报，无法主动看子agent状态

----
opencode打发：
先plan模式让他规划，
@general （开worktree）完成刚刚的规划
