# 更新日志

## v0.2.0

**Index-Translate 全系列（2B / 9B / 35B-A3B）均原生支持端到端图文翻译**，视觉编码器直接投影到语义空间，零外部 OCR 依赖。

### 破坏性变更

- 移除 `image_render`、`ocr_provider`、`ocr_api_base`、`ocr_api_key`、`ocr_api_path`、`ocr_timeout`、`render_font` 配置项

### 移除

- 删除 `ocr.py`（CnOCR / 智谱 GLM-OCR 调用、擦原文写译文、图片重绘）
- 移除 `OcrMixin` 继承与 `main.py` 中的图片回填分支
- `helpers.py` 移除仅回填使用的 `build_json_prompt` 与 `DEFAULT_FONT`

### 变更

- 图片统一走 base64 data URL + 原生视觉，直接返回译文
- `Pillow` 改为可选依赖，仅用于把超长边图片缩至 2048px（官方建议 512~2048px）
- 精简 `asr_api_base` 提示文案
- README 中 OCR 章节替换为图片翻译说明
- `metadata.yaml` 补充 `category: utility`，`repo` 指向本插件仓库

## v0.1.2

- 补齐 `voice.py` 日志脱敏，`helpers.py` 通过 ruff 格式化
- 清理调试输出

## v0.1.1

- 新增 `Index-Nailong 9B/2B`（256K 上下文，长文档整本翻译）
- 新增 `Index-Homura 9B/2B`（可指定音节）

## v0.1.0

- 首个版本：文本翻译、图片翻译、语音翻译
- 长文本按段落自动分段翻译后拼接
