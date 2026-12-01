---
title: 我也来试试已经 202k star 的 Ponytail 马尾辫
date: 2026-12-01
tags:
  - AI
description: 实测 202k star 的 Ponytail 编码 Skill：QoderCLI + DeepSeek 对比测试，成本、耗时、代码量、token 分别降 79%、97%、73%、76%。
---

Hi\~大家好，我是三金。

不知道大家在开发中有没有过这种困扰：

* AI 接到需求之后直接开启雷霆大思考，把简单问题复杂化
* 代码中已有的公共方法或者标准库不用，非得自己写一套
* 也不协助分析需求是否合理，直接蒙头开干
* 等等其他不规范化的操作

以上这些，不仅会导致任务执行时间长，更会导致不必要的成本浪费。而在开源社区，Ponytail 可以很好的解决这些问题。

Ponytail 是一个可以让代码量、交付时间、费用成本以及 token 消耗都大幅降低的 skill。项目作者有通过 Claude Code + Opus 5.5 做过测试验证，得到以下结论：

![](assets/hero.webp)

但这个值肯定不是绝对的，不同步的项目、不同的模型组合，肯定和作者这个 case 是有很大差距。接下来三金会用 QoderCLI + Deepseek-4.1-flash 来跑一个任务对比看看。

> Github 地址：https://github.com/DietrichGebert/ponytail

### 安装

对于比如 Cursor、Qoder、OpenCode 等 Agent，最简单粗暴的方式就是给它说：参考 https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md 文&#x6863;**，**&#x5E2E;我安装一下 ponytail。

而如果你是用 Codex，我们直接在终端命令行里输入以下指令即可：

```shellscript
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

> 如果使用这俩命令安装不了，可以拉到文末看补充说明中的本地安装方式。

额外解释一下：

要知道，作为 Skill 来说，它本身是被动调用的，也就是只有触发关键词时才会生效。但 Ponytail 没有遵循这套规则，它通过 Hook 的方式做到了始终启用，也就是无需显式调用就可以自动应用于模型的上下文。这是**通过配置 SessionStart Hook + AGENTS.md 来实现**的。

为什么 Ponytail 必须始终启用呢？——因为它是一种旨在规范所有编码任务的实践方式。什么意思呢？简单点来说就是让 AI 在编码过程中标准化、规范化，限制它随意发挥，在任何地方都是同一套方法论：**最小改动**、**YAGNI 优先**。

另外对于 ponytail 的执行强度，这里还划分了四种模式，分别是：lite-精简 \ full-完整 \ ultra-超详 \ off-关闭。默认是 full，一旦设定就会在整个会话中持续生效，直到会话切换或者结束。它**通过 UserPromptSubmit Hook 来实现**。

* lite-精简：在会话内通过 `/ponytail lite` 触发，只关注被要求的部分，通常会提供更小的替代方案供我们选择。
* full-完整：通过 `/ponytail` 触发，完整规则集是：最小完整改动 + 必要检查 + 回复中说明跳过了什么和风险。
* ultra-超详：通过 `/ponytail ultra` 触发，这个强度最大，在 full 的基础上，会在动手前质疑需求本身，对不合理的部分提出不同的意见。
* off-关闭：`/ponytail off` 或者通过 prompt 下发指令，顾名思义，直接停用规则集。想要重启可以执行上面任意一个指令。

基于要借助 Hooks 的能力，需要在启动 Codex 后，输入 `/hooks` 检查一下 Ponytail 需要的两个生命周期是否已经开启。如果未开启，需要开启后重启 Codex。

![](assets/Xmhz2zruCYnXQHRkWBR43Dkgu27jsSTUylYfCt5Mjgc=.webp)

![](assets/q1nz29-gYgtl5Iv7lUzK003BgvwRBXZUXK_KaENBVGI=.webp)

![](assets/WaimccolWA8N2zAG6P4McxWfW0eQRhXZy926RllcjrY=.webp)

![](assets/11pKsTYBiqJ4-ZvAYvelCggpt7ENzQEWxMkPBezCO4g=.webp)

当然如果是在用 Claude Code，我们直接在启动 Claude Code 以后，使用它的 `/plugin` 快捷指令：

```shellscript
# 第一步，先添加插件市场
/plugin marketplace add DietrichGebert/ponytail

# 第二步，再安装 ponytail
/plugin install ponytail@ponytail
```

### 指令介绍

Ponytail 共有 6 个斜杠命令，分别是：

* `/ponytail [lite | full | ultra | off]`：这个在前面已经详细介绍过了，就不再过多赘述。
* `/ponytail band [on | off]`：仅适用于 Claude Code，可以隐藏\展示提示框上方的信息栏。
* `/ponytail band import`：和上面一样，也是仅适用于 Claude Code，把历史会话（成本、智能体时间、token）导入看板。
* `/ponytail-review`：审查当前代码变更，包括 bug、安全、负载、缺测试的风险代码、慢路径、可删减部分；也可用 `uncommitted`、`staged`、`branch` 或 PR 链接指定范围。 
* `/ponytail-audit`：对整个仓库做一次 review 检查，并将结果按重要性排序。
* `/ponytail-debt`：可以将其理解为技术债收割期，它会用 `shortcut:` 注释标记代码片段的作用范围以及变更条件；这个命令可以把全仓库所有这类注释 grep 出来，汇总成一份清单。
* `/ponytail-gain`：显示基准测试的效果计分板（更少代码、更低成本、更快速度）。
* `/ponytail-help`：上述命令的速查表。

### 评测

OK，了解了以上这些基础之后，我们接下来需要实际检测一下 ponytail 的真实效果。在保证「模型：deepseek-4.1-flash」、「工具：QoderCLI」相同的情况下，通过「使用研发工作流 + 相同的业务逻辑收敛任务」来做评测。

未使用 Ponytail 和使用 Ponytail 的结果如下：

| Title    | 未开启 Ponytail      | 开启 Pontail       | 下降比例   |
| -------- | ----------------- | ---------------- | ------ |
| Credits  | 24.8273           | 5.126            | 79.35% |
| 耗时       | 16972.9s          | 523.5s           | 96.92% |
| 代码变更     | 新增 914 行，删除 150 行 | 新增 267 行，删除 19 行 | 73.12% |
| token 消耗 | 1960w             | 473w             | 75.87% |

**未开启 Ponytail**

![](assets/qBrkpL5Zfi7gm-3dz38vXmpGPhxOhDcvIm0ZFynpN48=.webp)

**已开启 Ponytail**

![](assets/VaD_tcOTBu3af7Nn6tWObyRCepLqxJE1NhpWLBzFedY=.webp)

二者的差距还是挺大的，追溯了一下两个会话的日志，发现：

* 在未使用 ponytail 的情况下，整个流程会严格遵守研发工作流：任务澄清 → spec → plan → tasks → developmet → e2e
* 在使用 ponytail 的情况下，主动降级成了：探索已有实现 → 一次范围确认 → 最小实现

那这里可能有人会问，消耗这么小，质量是不是无法保证呢？

我就两个分支分别做了功能验收，发现没有使用 ponytail 的分支反而存在一些小问题，而使用了 ponytail 的分支，由于直接使用了已有代码，反而 100% 保证了功能的完整性。

这样看来，使用 Ponytail 的优势就又多了一项：**除了在成本上消耗更少之外，项目稳定性和质量上也更优**。

#### 补充说明

如果由于网络原因，导致在执行 `codex plugin marketplace add DietrichGebert/ponytail` 等命令时超时，可以直接到 Github 官网下载 ZIP 包，解压后走本地配置的方式：

```shellscript
codex plugin marketplace add <本地 ponytail 的路径>
```

添加插件前需要先修改一下 ponytail 的 `.agents/plugins/marketplace.json` 文件，否则又会走拉取 Github 仓库的方式：

```json
{
  "name": "ponytail",
  "interface": {
    "displayName": "Ponytail"
  },
  "plugins": [
    {
      "name": "ponytail",
       
      # 改这里，源码里走的还是 Github 仓库
      "source": {
        "source": "local",
        "path": "."
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}

```

然后再执行 `codex plugin add ponytail@ponytail` 即可。

