---
name: aiquality-quality-baseline
description: 运行或扩展 AIQuality 离线审查质量基线。涉及评测数据集、召回/误报/证据/定位指标或上线阈值时读取。
---

# AIQuality 质量基线

操作评测数据前读取 `docs/evaluation/README.md`。该流程离线、确定性，不调用模型、Oracle 或外部服务。

## 硬约束

- 数据集必须记录授权引用、脱敏方式、访问分级、存储与保留规则、人工标注/裁定方式。不要使用未授权或未脱敏样本，也不要从上传权限推断授权。
- 原件留在受限试点存储；仓库 fixture 只保留脱敏摘录，不放凭证、连接信息、密钥或原始标识。
- 只评测五类：`identity`、`commercial_terms`、`attachment_reference`、`explicit_duty_conflict`、`missing_clause`。范围外发现单独列出，不混入分母。
- 指标分开报告：处理覆盖率、发现召回、误报率、证据正确性、定位准确性。没有综合质量分。
- 在业务负责人另行决策前保持 `thresholdPolicy.status = "not_set"` 与 `releaseThreshold: null`；不要发明上线阈值。

## 命令

- 构建：`cd server && npm run build`
- 运行：`npm run evaluate:quality` 或 `npm run evaluate:quality:json`（在 `server/` 下）
- 模板：`node server/scripts/evaluate-review-quality.cjs --template --output /tmp/pilot-baseline.json`（不要与筛选参数合用）
- 自定义数据集：`node server/scripts/evaluate-review-quality.cjs --dataset path/to/redacted-dataset.json --format json --output /tmp/baseline.json`
- 筛选：`--input pdf_ocr --category identity` 等；CLI 只读本地 JSON。

## 解读

- 小型人工 fixture 不能代表生产召回/精确率；模型或解析版本变化需重采 observed findings。
- 处理失败单独可见，不能被发现指标掩盖。标注歧义要裁定，不要静默放宽匹配规则。
