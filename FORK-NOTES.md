# 这个 fork 是什么

`op7418/Humanizer-zh` 的**非官方维护分支**。

上游停在 `2026-09-23`（对应英文版 v3.0.0），英文版已到 v4.0.0。本分支把 v4.0.0 里真正影响判据的增量移植进来，不做整体重译——25 条既有判据在 v4.0.0 里没变，只调整了示例措辞，重译不划算。

- 分支：`v4-increments`
- 基线：`f4518a8`（fork 时上游 `main` 的 HEAD）
- 上游：https://github.com/op7418/Humanizer-zh
- 英文原版：https://github.com/blader/humanizer

## 移植了什么

| # | 位置 | 内容 | 英文版出处 |
|---|---|---|---|
| 1 | 「编辑约束与优先级」末尾 | 口语和非正式文本不因命中单条模式就整篇重写；两个不相关模式才构成改写理由；愤怒保留原力度 | v4.0.0 CHANGELOG「非正式文本」条款 |
| 2 | 新增 F 组与 §26 | 「写给错的读者」：回复先给结论，不重建读者已有的背景 | v4.0.0 §26 *Writing for the wrong reader* |
| 3 | §32 套话收尾 | 段末用「总而言之／总的来说／最终」把刚说过的话再概括一遍，同属套话收尾，除非带来新判断、数字或行动 | v4.0.0 §2 的 Overall/Ultimately 裁决 |

## 故意没跟的两项

### 一、编号重排不适合提 PR

新 §26 插在前面，原 F 组 6 条（26–31）顺延为 27–32。这是破坏性变更：外部文档、别人的笔记里引用「§27 进行＋动词」的地方会指向错位。

所以本分支**不适合直接向上游提 PR**。要提 PR，得先把编号重排拆出去，只提交三条判据本身——那时模式总数仍是 31，新增内容挂在 §26 之后但不占用既有编号。

### 二、保留「禁补事实」条款

英文 v4.0.0 放开了「允许补充事实」：

> The skill no longer forbids adding facts. … This reverses the no-invention rule from 2.9.0.

本分支**保留**原文第 23 行的禁令：不增加原文或用户未提供的事实、数字、名字、日期、经历、引文、来源。

理由有两条：

1. 中文读者不会核对模型补出的细节。英文语境里读者能自己判断「这个例子是不是编的」，中文公众号、知乎、简报的读者不会。
2. 这条边界是本技能区别于普通润色的核心约束。没有它，「去 AI 味」会滑向「编得更像人」——把文风问题变成事实问题。

这是本地裁决，与上游想跟英文对齐的方向相反，所以同样不适合进 PR。

## 怎么用

```powershell
git clone -b v4-increments git@github.com:wodaimnd/Humanizer-zh.git
```

或直接把 `SKILL.md` 复制到你的 agent skills 目录（Claude Code、DSH 等读的都是这一个文件）。

## 上游更新后怎么同步

```powershell
git fetch origin
git rebase origin/main v4-increments
git push --force-with-lease fork v4-increments
```

用 `--force-with-lease` 而不是 `--force`：万一分支在别处被改过，它会拒绝覆盖，不会静默吃掉别人的提交。

rebase 冲突几乎总出现在 §26 附近和 §32——因为新条目插在那里导致行号漂移。按内容合并，不要按行号。

## 与上游的差异规模

```
 SKILL.md | 38 +++++++++++++++++++++++++++++---------
 1 file changed, 29 insertions(+), 9 deletions(-)
```

## 许可

跟随上游，见 `LICENSE`。
