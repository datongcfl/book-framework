# Book Framework · 写书框架

把一个项目按「书名 → 序言 → 目录 → 书签 → 章节 → 勘误 → 完书」写成一本书；写每一章时，按需去 [book-shelf](https://github.com/datongcfl/book-shelf) 借专业工具书执行。

**[运转规矩](PROTOCOL.md)**　·　[开新书模板](template/BOOK.md)　·　[产品开发目录配方](presets/product-dev.md)

## 与 book-shelf 的分工

- **book-shelf（工具书库）**：只存跨项目复用的红线、样板与反例，不管具体项目进度与审批。
- **book-framework（写书框架）**：管单个项目的边界、顺序、过章签字、多 Agent 书签交接、勘误插队与完书回库。

## 开一本新书（3 步）

1. 复制 `template/` **和根目录的 `PROTOCOL.md`** 到你的项目目录（如 `docs/book/`，使 `PROTOCOL.md` 与 `BOOK.md` 同级）。
2. 打开 `BOOK.md` 填好「书名」和「序言」，从 `presets/` 挑一份目录配方（或自定章节）填入「目录」；把 `chapters/chapter-template.md` 复制改名为首章文件（如 `chapters/01-assess.md`），并在「书签」指向它。
3. 把下面这段入口指令发给任意大模型开始写第一章。

## 给 Agent 的入口

> 先读同级目录的 `BOOK.md`（书名、序言、目录、书签）和 `PROTOCOL.md`。若「书签」指向的当前章文件尚未创建，先照 `chapters/chapter-template.md` 复制生成后再开工。按目录借齐本章所需的主线书与专项书（按 `BOOK.md` 的「书库位置」读取 `INDEX.md`，默认使用[公开书库总目](https://github.com/datongcfl/book-shelf/blob/main/library/INDEX.md)，无需先克隆书库；合计不超过 3 本）。严格守「序言」铁律与所借红线；上一章未标「已定稿」禁止开下一章；本章完成后在章尾报齐所借各书的核对声明行，更新「书签」并停下等用户过目（基线与候选提交号只在 PR 交接单中汇报，不写进正文文件）。

## 仓库结构

```text
book-framework/
├── PROTOCOL.md                     框架运转规矩（冲突裁决、叠借、闸门、书签、勘误、回库）
├── presets/
│   └── product-dev.md              产品开发默认目录配方（对接 book-shelf 全部 11 本书）
└── template/                       开新书模板（复制到具体项目里使用）
    ├── BOOK.md                     书名、序言、书签、目录、勘误与完书入口
    ├── errata.md                   勘误与变更记录（修 bug / 小修改 / 修订前章）
    ├── epilogue.md                 完书封版与 book-shelf 回库结算表
    └── chapters/
        └── chapter-template.md     单章统一外壳（借阅 → 产物 → 核对签收）
```
