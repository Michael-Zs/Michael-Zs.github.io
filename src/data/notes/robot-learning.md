---
title: "robot-learning"
description: ""
pubDate: 2026-10-23
tags: []
---
![](attachments/Pasted%20image%2020261023210506.png)

- [ ] motion tracking

[人形算法](https://www.bilibili.com/video/BV1CNfzBbEY5/?spm_id_from=333.337.search-card.all.click&vd_source=e2845475854f731bb7132d922cd543d8)
[同济子豪兄教程](https://zihao-ai.feishu.cn/wiki/Q6Gbw9GMPiZQd8kjqz7cpB2Nn4c?fromScene=spaceOverview)

retargeting: 人动捕数据重映射到机器人（GMR算法
DeepMimic!!!!这个值得看
大小两个模型来, RGMT?

## Motion Tracking:
1. 采集数据，遥操作数据
2. 重定向（Retargeting），人类坐标映射到机器人，获得机器人的reference motion(GMR算法)
3. 在仿真环境训练强化学习算法（DeepMimic, AMP)
4. sim2real

> 可用开源方案：BeyondMimic, OmniRetarget, PH Parkour, HumanX
> Hiking in the Wild(类似PH Parkour)
> Deep Whole-Body Parkour
> Robot Parkour Learning

# 具身3流派：
Motion Tracking
VLA
世界模型（特斯拉FSD

# Lerobot 教程
https://huggingface.co/docs/lerobot/introduction_processors

pi05？

强化学习后训练？
RSI？这只是一个harness？

使用Viser来做可视化

# 算法
- [ ] rl, actor critic
- [ ] flow matching
- [ ] vla
- [ ] 特征对齐
- [ ] cfg (class free guidence)
- [ ] diffusion
- [ ] beyond mimic
- [ ] resnet
- [ ] rnn
- [ ] attention
- [ ] alpha nist
- [ ] 影子推理
- [ ] opd
- [ ] dagger
- [ ] vppr
- [ ] 模型的compile
- [ ] fastwam
- [ ] grpo
- [ ] cot
# 教程
minimind


----
夹爪用01，如果离散，token会跳变？bin？state连续，但是action离散
使用jax，效果更好（这也是为什么使用openpi（openpi有两个实现
step开大一点，不要太少，至少1000步
epoch可以跑500？

数据集问题？为什么五分钟，30fps，只有3000条数据？
使用ee pose，数据量要比joint angle大，因为pi05主要基于joint angle来预训练

batch size 32 step 10000

prompt用英文
推理和动作有延迟

----
wam
因果注意力
cosmos
wa0

----
在训练的时候看loss， tensorboard。。。
flowmatching的loss不可靠，降低后平台期的不同点，效果也不一样
要使用开环测试，eval一下
每隔一段时间保存一个ckpt