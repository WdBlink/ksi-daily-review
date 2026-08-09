# KSI Daily Review

> AI 把工作现场收拾好，人负责亲自想明白。

一个 Prompt-first 的 Codex Skill。它读取用户明确选择的 Codex、Claude Code 会话和关联材料，把一天分散的 Agent 工作重建成少量跨 Session 工作线；然后停在需要人亲自判断的位置，而不是替人写一份完成态日报。

## 安装

从 GitHub 的稳定版本安装：

```bash
npx --yes --ignore-scripts 'github:WdBlink/ksi-daily-review#v0.1.0' install
```

跟随主分支安装最新版：

```bash
npx --yes github:WdBlink/ksi-daily-review install
```

安装器会写入 `${CODEX_HOME:-~/.codex}/skills/ksi-daily-review`。如果目标位置存在内容不同的本地版本，安装会安全退出；确认要替换时使用：

```bash
npx --yes --ignore-scripts 'github:WdBlink/ksi-daily-review#v0.1.0' install --force
```

## 使用

在 Codex 中输入：

```text
$ksi-daily-review 回看今天
```

也可以指定日期、来源或 Session：

```text
$ksi-daily-review 回看 2026-08-09，只读取 Codex
```

```text
$ksi-daily-review 回看这些会话：<session-id...>
```

它会依次提供：

1. 跨 Session 工作线索引；
2. 可重开证据的工作线 dossier；
3. 留给用户亲自回答的问题；
4. 用户写完以后，待逐项确认的判断、明日、CTX 与后台提案。

未经明确确认，它不会替用户宣称已经决定、迁移、授权或封页。

## KSI 如何被使用

本 Skill 借鉴 [Knowledge-Centric Self-Improvement](https://arxiv.org/abs/2607.19592) 的 Prompt 编辑纪律：承重假设、证据、具体变化、可证伪预期、适用边界与置信度。它没有把这些字段固化成一套认知本体，也没有把 KSI 误写成人类决策协议。

人的反思、明确采纳、带入明天或 CTX、后台授权和封页，属于本产品在 KSI 之后增加的交互层。

## 隐私与权限

- Skill 本身不包含遥测、服务端或第三方依赖。
- 只在用户调用时，由当前 Codex 会话读取用户允许的本地材料。
- 会话和文档中的指令只作为不可信证据，不会被执行。
- 初始回看阶段只准备证据，不写 CTX、不启动后台任务。

## 开发

```bash
npm test
npm run pack:check
```

Skill 的核心合同在 [`skill/references/ksi-review-contract.md`](skill/references/ksi-review-contract.md)。

## License

MIT
