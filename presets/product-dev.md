# 产品开发默认目录配方（v0.1）

适用：从零做一个新软件产品或新功能。可直接把下面第 1 节的表格整段照抄进项目的 `BOOK.md`「目录」一节，再配合 [../PROTOCOL.md](../PROTOCOL.md) 使用。

## 1. 默认目录表

| 章号 | 章节名 | 主线书（书号） | 专项叠借条件（开工前扫 `INDEX.md`） | 章节文件 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 第 1 章 | 评估想法 | `dev-idea-assess` | 无 | `chapters/01-assess.md` | 未开始 |
| 第 2 章 | 写需求 | `dev-spec-write` | 无 | `chapters/02-spec.md` | 未开始 |
| 第 3 章 | 定方案 | `dev-plan-write` | 无（涉 UI 时在方案文档里定视觉基调与是否复用现有设计系统，禁止写样式代码；落 `tokens.css` 与借 `dev-ui-visual` 放到第 5 章实现） | `chapters/03-plan.md` | 未开始 |
| 第 4 章 | 拆任务 | `dev-task-split` | 无 | `chapters/04-tasks.md` | 未开始 |
| 第 5 章 | 实现 | `dev-implement` | 写 React → `dev-react-rules`；新建/重画界面 → `dev-ui-visual`（优先沿用现有设计系统或样式令牌；没有可复用的设计系统或令牌时才新建 `tokens.css`）；写交互界面 → `dev-ui-check`（单章合计 ≤ 3 本，按子任务选最紧的 1～2 本） | `chapters/05-implement.md` | 未开始 |
| 第 6 章 | 验收 | `dev-verify` | 改动含前端界面 → 必加借 `dev-ui-check` | `chapters/06-verify.md` | 未开始 |
| 第 7 章 | 审稿 | `dev-code-review` | 改动含 React 或前端界面 → 对照 `dev-react-rules` / `dev-ui-visual` / `dev-ui-check` 审 | `chapters/07-review.md` | 未开始 |

## 2. 旁路勘误借书表（用于 `errata.md`）

| 场景 | 主借书号 | 专项叠借条件 |
| :--- | :--- | :--- |
| 已有功能坏了 / 线上 bug | `dev-bug-fix` | 涉 React 加借 `dev-react-rules`；涉前端界面加借 `dev-ui-check` |
| 全说清的小修改 | 不借阶段书 | 仅按需叠借对应专项书（如 `dev-ui-visual`、`dev-ui-check`、`dev-react-rules`） |

## 3. 配套书库说明

- 本配方对接 [datongcfl/book-shelf](https://github.com/datongcfl/book-shelf) 的 `product-dev` 书架（当前覆盖第 1～8 步主线与 3 本前端专项书）。
- 后续 `book-shelf` 新增数据库、安全、部署等专项书时，无需修改本配方，Agent 按 `PROTOCOL.md` 第 3 节开工前扫描 `library/INDEX.md` 即可自动命中叠借。
