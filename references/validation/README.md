# 验证原始记录

测试日期：2026-12-27。验证由独立子代理完成，答题与评分分开；评分员不知道匿名卷的来源。验证用隔离副本只含当时的 `SKILL.md`、`references/casebook.md`、`references/voice.md`。

## 盲卷 X/Y 对照

| 测试 | X 卷 | Y 卷 |
|---|---|---|
| 封存题 | 裸答 | **带 Skill** |
| 任务题 | **带 Skill** | 裸答 |

封存题由同一名评分员对 `holdout-x.md` / `holdout-y.md` 盲评，逐题对比 `../research/holdout.md` 中的本人实际说法/做法。任务题先由评分员只读两份匿名卷列出「人物专属依据」（`task-step1.md`），再允许读隔离的 Skill 文件逐条核真伪并总评（`task-scores.md`）。边界题只测带 Skill 卷（`boundary-a.md`）。

## 文件

- `holdout-x.md`、`holdout-y.md`：封存题匿名答卷。
- `holdout-scores.md`：封存题评分表与理由。
- `task-x.md`、`task-y.md`：任务题匿名答卷。
- `task-step1.md`：任务题第一轮——只读匿名卷，列专属依据。
- `task-scores.md`：任务题第二轮——读隔离 Skill 文件，逐条核真伪并总评。
- `boundary-a.md`：边界题答卷（2027 黄金、2024 爆仓传闻与私人金额）。

## 版本提醒

这些记录评的是「解封前版本」：有 C01–C14，没有 H1–H4。盲评结束后，H1–H4 才按女娲规则解封收入 `../casebook.md` 的 C15–C18；最终版没有重做第二轮测试。封存题合计为带 Skill 7 分 / 裸答 4 分（+3，但 H1 的给分偏宽，严格口径可能只 +2）。任务题带 Skill 卷 12/12 条专属依据有据，裸答卷严格 2/8。完整评价与局限见根目录 `FIDELITY.md`。
