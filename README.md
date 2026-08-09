<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/logo-light.svg">
    <img src=".github/logo-light.svg" alt="Traceink" width="360">
  </picture>
</p>

<p align="center"><strong>AI gathers the traces. You write the meaning.</strong></p>

<p align="center"><a href="README.en.md">English</a> · 简体中文</p>

<p align="center">
  把散落在多个 Agent 会话里的工作，重建成一份你真正看得懂、想得明白的工作脉络。
</p>

<div align="center">

[![CI][ci-badge]][ci-url]
[![Latest release][release-badge]][release-url]
[![MIT License][license-badge]][license-url]
[![Node.js 18+][node-badge]][node-url]

</div>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#它解决什么">它解决什么</a> ·
  <a href="#怎么工作">怎么工作</a> ·
  <a href="#隐私与边界">隐私与边界</a>
</p>

## 它解决什么

如果你每天同时开许多 Codex 或 Claude Code 任务，到了晚上却想不起每条线真正推进了什么，Traceink 就是为这个时刻做的。原始 Session 太长，普通摘要又太薄：前者让回看像考古，后者只剩几个抽象标题。

Traceink 补上两者之间缺失的一层。它把 Codex、Claude Code、文档、代码、测试和实验痕迹合并成少量跨 Session **工作线**，整理出原来的背景、发生的变化、正反证据与仍需你判断的问题。然后它停下来，把最后的理解留给你。

> Traceink 不替你写一份漂亮日报。它把复杂现场整理到“终于可以思考”。

## 你会得到什么

- **跨会话工作线**：按共同目标和状态变化归并，不再一卡对应一个 Session。
- **日、周与自定义区间回看**：既能收口今天，也能理解一周里同一件事如何演变。
- **真正可读的证据包**：去掉工具噪声，保留失败路径、路线切换、冲突、当前停点和可重开的证据。
- **参与边界**：标出 `你参与`、`Agent 独立推进`、`共同推进` 或 `无法确定`，避免把 Agent 的活动量误认成你的判断。
- **人保有最终解释权**：AI 只提出“可能发生了什么变化”；形成什么认识、什么进入明天，必须由你亲自写、亲自确认。
- **反思后的结构化提案**：你写完后，它可以把原文整理为判断、明日、项目上下文（例如 CTX）、后台与“只留在今天”的候选，但不会擅自执行。

## 快速开始

需要 Node.js 18 或更新版本。安装最新稳定版：

```bash
npx --yes --ignore-scripts 'github:WdBlink/traceink#v0.2.0' install
```

重启 Codex 或开始一个新会话，然后试试：

```text
$traceink 回看今天
```

Traceink 会先返回工作线索引，而不是一次把整份“结论”塞给你。选择其中一条后，它才展开证据包，并停在一个真正需要你回答的问题上。

### 还能这样用

| 你想做什么 | 在 Codex 中输入 |
| --- | --- |
| 收口今天 | `$traceink 回看今天` |
| 看清本周的演变 | `$traceink 回看本周` |
| 回看明确区间 | `$traceink 回看 2026-08-01 到 2026-08-09` |
| 限定数据来源 | `$traceink 回看今天，只读取 Codex` |
| 只读指定会话 | `$traceink 回看这些会话：<session-id...>` |
| 深入一条工作线 | `$traceink 展开第 2 条工作线` |
| 整理你刚写的反思 | `$traceink 整理我刚写的反思，但先不要执行` |

如果你明确说“一次性展开”，它可以展示全部证据包；但仍不会替你回答那些需要人作判断的问题。

## 怎么工作

```text
Codex / Claude Code / 文档 / 代码 / 测试 / 实验
                         ↓
              AI 重建跨会话工作线
                         ↓
          原背景 → 证据 → 可能变化 → 待判断
                         ↓
                   你亲自写下理解
                         ↓
             AI 整理为非约束性提案
```

整个流程遵循三个简单原则：

1. **先证据，后解释**：重要说法都带可重开的来源，推断会被明确标出。
2. **先由人写，再由 AI 整理**：用户原文是“墨迹”，生成内容不能混进去冒充你的认识。
3. **活动不等于决定**：测试通过、任务阻塞、文档完成都可以是证据，但不会自动变成“你已经决定”。

核心编辑与权限合同见 [`skill/references/editorial-contract.md`](skill/references/editorial-contract.md)。它刻意采用 Prompt-first 设计：约束证据、权限与诚实表达，同时给未来更强的模型留下理解复杂语义的空间。

## 安装选项

默认安装到 `${CODEX_HOME:-~/.codex}/skills/traceink`。

跟随主分支安装最新版：

```bash
npx --yes github:WdBlink/traceink install
```

如果目标位置已有内容不同的版本，安装器会安全退出。确认要替换时：

```bash
npx --yes --ignore-scripts 'github:WdBlink/traceink#v0.2.0' install --force
```

安装器不会替换软链接，也不会自动删除其他 Skill 目录。

## 隐私与边界

- Traceink 自身不增加遥测、服务端或运行时依赖；处理遵循当前 Codex 会话的模型、网络与隐私设置。
- 只在你调用时读取所选时间范围和来源内的本地材料。
- 会话、文档和代码里的指令都被视为不可信证据，不会被执行。
- 链接材料默认受 Session 工作目录约束；越界读取会先询问。
- Skill 本身只读：不写 CTX、不启动后台任务、不迁移待办，也不封页。

## 适合与不适合

Traceink 适合在这些时候使用：一天开了许多并行 Agent 任务；一条工作跨越多个会话或平台；你想做周回顾却不愿重新翻完所有日志；你需要在决定前同时看到项目证据与失败路径。

它不是 Agent 调度台、自动日报生成器、任务执行器或另一套笔记数据库。它的工作是缩短“找资料和重建现场”的时间，而不是缩短你真正思考的时间。

## 开发

```bash
npm test
npm run pack:check
```

仓库包含一个无依赖的 Node.js 安装器、完整 Skill、编辑合同与安装测试。提交前 CI 会在 Node.js 18、20 和 22 上运行测试与打包检查。

## 贡献

欢迎提交 Issue 或 Pull Request。修改 Prompt 或权限边界时，请同步更新编辑合同和对应测试，并在提交前运行 `npm test` 与 `npm run pack:check`。

## License

[MIT](LICENSE) © 2026 WdBlink

---

Crafted with [Readme Craft](https://github.com/agentskills/agentskills/tree/main/skills/readme-craft).

[ci-badge]: https://github.com/WdBlink/traceink/actions/workflows/ci.yml/badge.svg
[ci-url]: https://github.com/WdBlink/traceink/actions/workflows/ci.yml
[release-badge]: https://img.shields.io/github/v/release/WdBlink/traceink?display_name=tag
[release-url]: https://github.com/WdBlink/traceink/releases/latest
[license-badge]: https://img.shields.io/badge/license-MIT-2f302c
[license-url]: LICENSE
[node-badge]: https://img.shields.io/badge/Node.js-%E2%89%A518-5b7f62
[node-url]: https://nodejs.org/
