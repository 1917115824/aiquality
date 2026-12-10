---
name: aiquality-contract-review
description: 处理 AIQuality 审查链路、证据、覆盖率、发现状态、来源角色和报告导出的行为变更。涉及合同审查结果或工作区时读取。
---

# AIQuality 合同审查

修改审查行为前读取 `GLOSSARY.md`、`docs/adr/0001-contract-review-evidence-boundary.md`、`doc/AI文档智能审查输入输出规格.md`；术语与 ADR 的约束见 `docs/agents/domain.md`。

## 不变量

- 每次审查只有一个用户指定的主合同；关联文件只作背景或核对依据，不单独生成问题，也不进入一键修复。跨文件发现必须定位到主合同，并保留双方可追溯证据。
- 区分审查发现、待核验、已确认问题、已忽略。统计、界面和导出都必须保留这些状态，不能把机器候选说成已确认问题。
- 条款缺失发现只在用户明确指定适用审查依据、且主合同相关内容已完整覆盖时成立；背景资料不自动成为强制标准。
- `complete` 只表示指定来源和单元均成功处理，不代表召回完美。部分完成、失败、待复核及失败/跳过范围必须可见；截断不能变成“零问题”。
- 不输出综合评分、模型置信度、准确率、法律结论或“哪份文件优先”的裁定。
- 证据仅限有界摘录和定位元数据；删除来源时按 `docs/review-evidence-lifecycle.md` 处理，迟到的审查完成不得恢复已删除摘录。
- 网页工作区与 HTML/PDF/Word 导出在来源角色、覆盖率、发现状态、证据、定位质量、依据、推断、建议上保持一致。
- 长文分块需保留稳定来源 ID 与定位；跨块/跨文件候选发现须回查原始来源单元后才报告。

## 修改代码时

- 主要位置：`server/src/modules/review/`、`server/src/modules/document/document-locations.ts`、`server/src/modules/report/`、`client/src/features/review*`、`client/src/components/Review*`。
- 验收优先走用户可见的 seam：提交带角色的来源，用确定性 parser/model 替身执行，检查持久化结果与导出；不要依赖真实模型或 Oracle。
- 运行聚焦测试：`node --test server/test/review-*.test.cjs server/test/report-*.test.cjs server/test/document-locations.test.cjs` 以及相关 `client/test/*.test.cjs`。
- 若改动与已接受的试点规格或 ADR 冲突，显式指出冲突，不静默覆盖。
