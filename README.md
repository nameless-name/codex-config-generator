# Codex 配置生成器

为 [Codex CLI](https://github.com/openai/codex) 自定义 provider 生成配置文件。

[codex-config-generator](https://nameless-name.github.io/codex-config-generator/) 打开即用。

## 为什么做这个

Codex 接入第三方 API 需要在 `~/.codex/` 下编写 `config.toml`、`model-catalog.json`、`auth.json` 三个文件。其中 catalog 字段繁多，手写容易出错。

Codex 官方允许通过 provider 的 `/v1/models` 接口自动发现模型，但很多第三方供应商的接口返回格式与 Codex 预期不匹配，导致模型无法识别。官方为此提供了 `model-catalog.json` 作为兜底——用一个本地 JSON 声明所有模型参数，完全绕过远端接口。

[cc-switch](https://github.com/farion1231/cc-switch) 是目前最流行的社区方案，功能全面但需要安装桌面应用、常驻后台运行。如果你接入的供应商已原生支持 Responses API，你需要的其实只是一份格式正确的配置文件——没必要为此启动一个常驻代理。

本项目做一件事：**拉取模型列表，调整参数，导出三个配置文件。** 无安装、无常驻、零运行时开销。

## 功能

- 自动探测 `/v1/models` 和 `/models` 端点，拉取可用模型
- 逐模型设置：推理等级（多选）、上下文窗口、图像输入、并行工具调用
- 拖拽排序、启用/禁用、手动添加模型
- 自定义系统提示词、Sandbox Mode、Approval Policy
- 实时预览并生成 `config.toml`、`model-catalog.json`、`auth.json`，catalog 自动剔除默认值字段
- 一键下载或复制到剪贴板
- 所有设置自动保存到浏览器，刷新不丢失
- API Key 仅存 localStorage，不上传任何服务器
- 单文件纯 HTML/CSS/JS，零依赖，可离线使用

## 致谢

- [Codex CLI](https://github.com/openai/codex)
- [cc-switch](https://github.com/farion1231/cc-switch)
- [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)
- [DeepSeek-V4-Pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)
- [vicanent.gcmp](https://marketplace.visualstudio.com/items?itemName=vicanent.gcmp)
