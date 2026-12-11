# Changelog

All notable changes to this repository are documented here.
格式参考 Keep a Changelog；版本号遵循 Semantic Versioning。

## [0.1.0] - 2026-12-12

### 新增 / Added
- 中文 README（README.md）：受阻路易斯酸碱对（FLP）候选课题摘要。
- English README (README.en.md): bilingual-aligned abstract of the Frustrated Lewis Pair (FLP) candidate topic.
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily；candidateStatement := True；theorem candidate := by sorry）。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
