# agent-builder-skills

[English](./README.md) | 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE) ![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-7f7f7f)

> 给**造 agent 的人**用的 skill：一份审批层审计清单，一份按症状索引的静默故障排查手册。

大多数 skill 是教 agent 把活干好。这两个是教 agent 帮你加固和排查**你自己正在写的** agent——主循环、事件流、工具结果、压缩、审批、成本记账。

内容来自半年时间打磨 [DeepSeeker-Code](https://github.com/xknk/deepseeker-code) 的过程：359 次提交，其中 129 次在修 bug。里面每一条故障类都真实发生过、被复现过，并且配有「去掉修复就会变红」的测试。

| Skill | 什么时候用 |
| --- | --- |
| [`agent-approval-audit`](./skills/agent-approval-audit/SKILL.md) | 你想知道哪条路径能让工具调用在你不知情的情况下直接执行 |
| [`agent-silent-failure-triage`](./skills/agent-silent-failure-triage/SKILL.md) | 你自己的 agent 卡住、吞消息、把失败的命令说成成功、返回看着合理其实不对的数据、忘掉约束、花的钱比 trace 显示的多——而且哪儿都没报错 |

## 安装

```bash
npx skills add xknk/agent-builder-skills
```

或者把 `skills/<名字>` 文件夹拷进你的 agent 读取的目录：Claude Code 是 `.claude/skills/`，Codex 等共用 `.agents/skills/` 的 agent 是后者。格式是开放的 [Agent Skills](https://agentskills.io) 标准，凡支持 `SKILL.md` 的 agent 都能加载。

## 用法

让你的编码 agent 面向你正在写的 agent 的代码，点名用这个 skill：

```text
用 agent-approval-audit 审计 src/agent/permissions。找出所有能让工具调用
不经确认就执行的路径，并逐条验证。
```

```text
用 agent-silent-failure-triage。我的 agent 有个工具调用一直显示"运行中"，
之后发什么都没回复。复现在 demo.mjs 里。
```

两个 skill 都是方法指南：它们要求 agent 复现故障、用探针确认原因，再用一个「去掉修复就会失败」的测试把修复钉住。

## 里面有什么

**`agent-approval-audit`** —— 十六类绕过及测试向量、需要检查的闸门顺序不变量、报告前先验证的洁净室方法，以及一份「不要报」清单：

- 盖掉强制确认的自动放行路径
- 吞掉第二条命令的 allow 规则，以及靠 `..` 逃出目录的路径规则
- 只看命令头、不看读的是哪个文件的只读免审
- 以可信名义执行仓库代码的包管理器和解释器
- hook 与插件的信任：谁能授予、存在哪儿
- 失败即放行的默认值，以及悄悄关掉某项控制的配置错字

**`agent-silent-failure-triage`** —— 一份约三十条故障类的症状索引，每条带探针、修法和守门测试：

- 生命周期：有开始事件没有结束事件、清不掉的忙碌标志、跑到一半被吞的输入、恢复会话失败、永不触发的重试、异步生成器与定时器管道
- 工具结果："成功"背后缺失的退出码、靠文本猜成败、静默兜底、没有可照抄示例的引导、文本被改坏
- 压缩：经不起摘要的任务锚点、写了一半的摘要、什么都不做的兜底
- 成本：没记账的辅助调用、计费单位、前缀缓存抖动

## 实测结果

两个 skill 各自交给一个全新上下文的编码 agent 盲测，对象是埋了缺陷的小项目——带 skill 跑一次、不带跑一次，同模型、同任务。

| 测试 | 不带 skill | 带 skill |
| --- | --- | --- |
| 审计：14 个埋的绕过，外加 9 个计划外的真洞 | 埋的 10/14，计划外 9/9 | 埋的 14/14，计划外 5/9 |
| 审计：用修订后的 skill 重跑一次 | — | 埋的 14/14，计划外 9/9 |
| 排查：7 个报上来的故障，各带复现 | 7/7 找出 | 7/7 找出；并在副本上改了修复，用一个守门测试验证——原代码 0/10、改后 10/10 |
| 排查：发布前查缺陷，不给症状清单 | 全找出 | 全找出 |

这些结果说明了什么、没说明什么：

- **审计 skill 确实提高了发现。** 不带它时模型漏掉的几类——强制确认被快路径盖掉、脚本运行器被分类器放行、工作区根取自兜底值、路径规则被 `..` 逃出——正是要有经验才想得到去查的。
- **第一次跑并不是全部。** 模型自己也找出了目录里没有的缺陷：前面加个空格就能躲过的 deny 规则、没转义的通配符、经原型链查到的工具名。这些已补进目录，skill 也多了一步「压测匹配器」。用修订后的 skill 第二次跑审计，两批都找全了。
- **几百行的代码，强模型自己就能把静默故障找全。** 排查 skill 没有提高「发现」，它改变的是做到哪一步：带 skill 的那组把修复验证了一遍，而不是只描述。在大的陌生代码库上没有测过。
- **代价。** 带 skill 的那次耗时是不带的 1.1 到 2.4 倍。

## 它们不是什么

- 不是「harness engineering」——给现成的编码 agent 配指令文件和 hook 是另一件事，相关材料已经很多。
- 治不了模型本身的行为问题。管道是对的、模型仍然循环或早退，这两个 skill 会告诉你到此为止。
- 不是沙箱。审计提高的是审批层出错的成本，并不能让一个没有沙箱的 agent 顶得住蓄意攻击。

## 来源

- [DeepSeeker-Code](https://github.com/xknk/deepseeker-code) —— 这些经验提炼自的项目
- [完整踩坑台账](https://github.com/xknk/deepseeker-code/blob/main/docs/%E7%BB%8F%E9%AA%8C%E6%B1%87%E6%80%BB.md) —— 十四章，含按症状反查表

## 许可证

[MIT](./LICENSE)
