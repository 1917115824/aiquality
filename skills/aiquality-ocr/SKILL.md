---
name: aiquality-ocr
description: 部署、配置和排查 AIQuality 本地 PaddleOCR 服务。涉及 PDF/图片 OCR、模型下载、识别质量或服务限制时读取。
---

# AIQuality 本地 OCR

修改 OCR 部署或排查前读取 `server/ocr/README.md`。PDF 由本地 PaddleOCR 2.9 PP-Structure（CPU）识别，正文与 OCR 补充内容合并，`structureData.pages` 中块 `source` 区分 `pdf_text` 与 `ocr`；DOCX 内嵌图片也走 OCR 路径。

## 启动与验证

- 推荐：`docker compose -f server/ocr/compose.yaml up -d --build`，随后 `curl http://127.0.0.1:8866/health` 返回 `{"ready":true}`。
- 在 `server/.env` 设置 `OCR_SERVICE_URL` 并重启 NestJS；若 NestJS 在容器中，使用容器可访问的主机名，不要指向自身 `127.0.0.1`。
- 服务默认只绑定回环且无鉴权，不要暴露到公网。首次启动下载模型到 `ocr-models` 卷；离线环境需预缓存。
- 历史文档不会自动重识别；重新上传后再审查。

## 故障定位

- `No matching distribution found for paddlepaddle`：检查解释器位数/版本/源。用 64 位 CPython 3.10 虚拟环境运行 `install.py`；不要升级到 PaddlePaddle 3.x，也不要用其他环境的裸 `pip`。
- `not find cls model file path None`：方向分类模型路径未初始化；更新代码后重建/重启；离线时设置 `OCR_CLS_MODEL_DIR` 指向含 `inference.pdmodel` 与 `inference.pdiparams` 的目录。
- 默认一次只处理一份文档，最大 50MB/200 页，NestJS 超时 20 分钟；超时不代表底层计算已终止。
- 低清扫描、复杂多栏、手写和跨页表格可能识别不准，需人工核对。页面有明显图像但无可识别文字时整份解析失败，避免静默遗漏。

## 测试

- `python -m unittest discover -s server/ocr -p 'test_*.py'`
- `node --test server/test/ocr.test.cjs server/test/pdf-text.test.cjs`
- 真实服务验收：`curl -F "file=@your-document.pdf" http://127.0.0.1:8866/recognize`，并对照原件核对结果。
