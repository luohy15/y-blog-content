---
tags: [ai-agent]
---

# 为什么我从 Claude Code 换到 DeepSeek Harness

今年大部分时间，我的 agent 里干活的是 Claude Code，模型是 Claude。

十一月底到十二月初，模型和 harness 这两层都换了：Claude 换成 DeepSeek，Claude Code 换成 DSH。

## 为什么换

**开放权重和开源。** 模型不会被悄悄降智，也不会哪天说没就没。我也越来越觉得这是方向。Linux 我用了很多年，Arch 当过主力桌面，开源对我来说不是新东西。我自己跑 agent，读得懂代码，手里有一堆自己定的 skill 和规则，也不想把整套工作流押在一家公司的闭源程序上。

**DeepSeek 已经过了「够用」这条线，接下来比的是速度和成本。** 模型的智力一旦过关，剩下的就是快和便宜。我自己有一个 benchmark 模块，题目就是我的日常任务。claude-opus-5.5 平均 7.8 分（5 次），deepseek-v4.1-flash-1017 平均 7.0 分（13 次）。因为这些题就是我的日常 case，所以在我看来 DeepSeek 和 Opus 差距不大。DeepSeek 的快服务经常能跑到 1000+ tok/s，这个才是我真正想要的。

![自建 benchmark 对比图：claude-opus-5.5 平均 7.8（5 次），deepseek-v4.1-flash-1017 平均 7.0（13 次）](https://cdn.luohy15.com/images/claude-code-to-deepseek-harness/benchmark-model.jpg)

## 怎么换的

模型先换。大部分 chat 的模型换成了 DeepSeek，外面还套着 Claude Code。两边都说 Anthropic Messages 协议，所以能这么配。换了以后发现我的工作还是可以照常推进，这对我来说还是很惊喜的。

然后就是 harness 了，Claude Code 的 loop 闭源，我只能配置它，不能随意改它发出去的东西。DSH 是 DeepSeek Harness，命令是 `dsh`。现在是 developer preview，MIT 许可，有自己的 agent loop。大部分行为交给插件：工具、会话、存储、模型循环。`dsh` 的 loop 我能读、能改。

我一直在 y-agent（[我的个人 agent](https://luohy15.com/zhs/2026/09/27/my-personal-agent-setup)）上调用不同的 agent，换模型就是改 bot 配置：一个 endpoint、一个 key、一个模型名，todo、note、chat 记录都不在模型里，所以换模型没有把工作搬走。换 harness 是加一个 backend，之前接 Codex、Pi 和 agy 的时候，我已经把启动、输出流、会话恢复、运行中 steer 这套契约统一了。`dsh` 能套进这套契约，就只是再写一个 adapter。

一开始切到 `dsh` 有一些问题，同一个模型、同样的任务，输出明显更差。去网关里看请求body，模型、路由、key 都一样，差别在 thinking 选项：Claude Code 每次调用都发 adaptive thinking，那时的 `dsh` 完全不发，这条路由上被设成了 disabled。

修起来是一个小插件：包住出站请求，把 `thinking` 设成 `adaptive`，effort 取这个 chat 的设置。

我的 DeepSeek 路由走的是 OpenRouter，这个小插件顺手补了那条路上另外三件事。OpenRouter 发来 null 缓存计数时，它把两个字段归零，免得 `dsh` 一开轮就报 `MALFORMED_RESPONSE`。它还给每个请求带上 `x-session-id` 归组用量，把流里报的 `cost` 也捞出来，写进成本记录。

图片输入现在也能用了。y-agent 先把图片放到节点上，`dsh` 用自己的 `read_image` 工具交给视觉模型。

正在跑的 chat 也能插话。headless 的 `dsh` 从 stdin 读到 EOF，本来没有交互通道；一个小插件盯 y-agent 留的消息目录，在下一步边界把新消息交给 `agent.steer()`。

### 再补上请求外面的规则

thinking 补上，质量上的差别就没了。同一个 deepseek-v4.1-flash-1214，走 Claude Code 平均 8.0 分（12 次），走 `dsh` 平均 7.8 分（13 次）。harness 从 Claude Code 换成 DSH，差距也不大。

![自建 benchmark 对比图：deepseek-v4.1-flash-1214 走 claude_code 平均 8.0（12 次），走 dsh 平均 7.8（13 次）](https://cdn.luohy15.com/images/claude-code-to-deepseek-harness/benchmark-harness.jpg)

正式切之前，我过了一遍 readiness 检查。剩下的问题大多和模型质量无关。

- `dsh` 从 `~/.agents/AGENTS.md` 读用户级规则。我的规则原本靠 `~/.claude/CLAUDE.md` 这个软链接加载，到了 `dsh` 这边就断了。会话拿不到 todo、dispatch、发布规则。
- 五个 SKILL.md 因为没加引号的 description 解析失败，`dsh` 直接把 `convert`、`dev`、`email`、`hr` 等从目录里丢了。加上引号就好。
- `dsh` 每开一个 chat 都调一次模型生成标题。大约 55 KB 的请求，生成一个 y-agent 从来不读的标题。我把这行关了。

这些问题后来都补上了。

### 现在

我把两个 DeepSeek bot 改成 `dsh` 优先 backend、Claude Code 第二（兼容历史会话）。URL、模型、key 都没动。

已经开着的 chat 保留启动时的 backend，所以正在跑的东西一个都没搬。要回滚，改的还是同一个设置，不用发版。

## 想法

开放权重和开源，让下一步能做的事不一样了：我可以读 harness，改它，钉住我信的版本，以后把推理挪到自己能控制的地方。

模型流量已经不用预测了。12 月 6 日的 [OpenRouter 模型排行榜](https://openrouter.ai/rankings#top-models) 按周 token 量算，前两名都是 DeepSeek 的模型：DeepSeek V4.1 Flash 1017 是 97.4T，DeepSeek V4.1 Flash 是 13.4T；Claude 最高的 Opus 5.5 排第五，8.66T。

我的看法是：Anthropic 会继续拿走最贵的那部分工作，也就是前沿模型、企业合同、不想自己管模型的人。短期不会变。

开放权重意味着同一个模型可以出现在很多家 provider 上，也可以跑在别人的机器上。这些请求都不进 Anthropic 的账。到 2027 年底，按 token 算，我认为开放权重模型的总量会超过任何一家闭源厂商，DeepSeek 是其中最大的一份。

「一家独大」和「流量最大」不是同一件事。Anthropic 可能继续做最赚钱的那家，DeepSeek 做跑得最多的那个。

对我来说，换过来这一步是单向的。模型换成 DeepSeek，Claude Code 换成 `dsh`，对 Anthropic 的依赖就没了。回去没有理由，除非它再造一个让人离不开的绑定。
