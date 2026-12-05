# 模型来源与许可声明 | Model provenance and license notices

## 中文

老夏声画助手的本地语音识别，最初从 DeepSeek Harness 的可选语音输入模块下载并取得模型资产及固定版本清单，之后将本地识别能力整合到独立菜单栏助手，扩展为跨应用语音输入等用途。

- **DeepSeek Harness**：Copyright (c) 2026 DeepSeek，MIT。来源 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)，本地核实版本 0.2.1-rc.2，提交 `687f282e8625c6b8d11ff58211a90524be2e4317`，原语音模块 `packages/experimental/speech-to-text-sensevoice`。本项目的 `assets.json` 与该模块固定模型记录逐字段一致。保留 DeepSeek MIT 许可及署名。感谢该团队的工作。
- **SenseVoiceSmall**：原始模型来自 Alibaba Group / FunASR / FunAudioLLM SenseVoice。模型权重依据 **FunASR Model Open Source License Agreement v1.1** 使用和分发，保留模型名称、来源和作者。模型代码采用独立的 FunASR MIT 许可，不能用代码许可替代模型权重许可。[SenseVoice 源码](https://github.com/FunAudioLLM/SenseVoice) · [原始模型](https://huggingface.co/FunAudioLLM/SenseVoiceSmall)。
- **sherpa-onnx 模型转换与运行时**：使用 csukuangfj 发布的 [SenseVoiceSmall ONNX INT8 转换](https://huggingface.co/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/tree/2365baeacb507f821a0c8120fcee3d484dba7a07) 及 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.13.8（Apache-2.0）。转换模型仍受原模型许可；ONNX Runtime 及其他第三方依赖保留其各自许可。
- **Silero VAD**：Silero Team，MIT。上游 [snakers4/silero-vad](https://github.com/snakers4/silero-vad)，本版使用 [固定 ONNX 版本](https://huggingface.co/csukuangfj/vad/tree/fba88cd2e921609e7675c3aaf51e0b9b295da4bc)。用于人声活动检测。
- 本应用使用上述已发布模型权重进行本地推理，没有声明对这些模型的原创版权，也没有声称由 DeepSeek、Alibaba/FunASR、sherpa-onnx 或 Silero Team 官方发布、背书或认证。老夏AI工作台仅对有权授权的原创新增代码及文档采用 MIT。

## English

The local speech-recognition assets and pinned model manifest were originally obtained using DeepSeek Harness's optional voice-input provider. The local recognition capability was integrated into this independent macOS menu-bar assistant for cross-app dictation and related uses.

- **DeepSeek Harness**: Copyright (c) 2026 DeepSeek, MIT. [Upstream project](https://github.com/deepseek-ai/deepseek-harness), verified local version 0.2.1-rc.2, commit `687f282e8625c6b8d11ff58211a90524be2e4317`, speech provider `packages/experimental/speech-to-text-sensevoice`. The `assets.json` model manifest exactly matches that provider's pinned model records. DeepSeek's MIT license and attribution are retained.
- **SenseVoiceSmall**: The original model is from Alibaba Group / FunASR / FunAudioLLM SenseVoice. The weights are used and distributed under the **FunASR Model Open Source License Agreement v1.1**, with original model name, author and source preserved. The separate SenseVoice code is MIT-licensed; the code license does not replace the weight license. [Source code](https://github.com/FunAudioLLM/SenseVoice) · [Original model](https://huggingface.co/FunAudioLLM/SenseVoiceSmall).
- **sherpa-onnx conversion and runtime**: Uses csukuangfj's [pinned SenseVoiceSmall ONNX INT8 conversion](https://huggingface.co/csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/tree/2365baeacb507f821a0c8120fcee3d484dba7a07) and [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) 1.13.8 (Apache-2.0). Converted weights retain the original model license; ONNX Runtime and other components retain their respective licenses.
- **Silero VAD**: Silero Team, MIT, [upstream](https://github.com/snakers4/silero-vad), [pinned ONNX artifact](https://huggingface.co/csukuangfj/vad/tree/fba88cd2e921609e7675c3aaf51e0b9b295da4bc). Used for voice activity detection.
- This independent assistant uses published model weights for local inference. It does not claim ownership of third-party models or official affiliation, endorsement or certification by DeepSeek, Alibaba/FunASR, sherpa-onnx or Silero Team. MIT applies only to the original code and documents Lao Xia AI Workbench is entitled to license.

## 文件识别 / Verified asset identity

The installed ZIP's three model assets were hashed and matched both the application's and DeepSeek Harness's pinned records.

| File | SHA-256 |
|---|---|
| model.int8.onnx | c71f0ce00bec95b07744e116345e33d8cbbe08cef896382cf907bf4b51a2cd51 |
| tokens.txt | f449eb28dc567533d7fa59be34e2abca8784f771850c78a47fb731a31429a1dc |
| silero_vad.onnx | a35ebf52fd3ce5f1469b2a36158dba761bc47b973ea3382b3186ca15b1f5af28 |

完整许可文本随源码包的 licenses 目录及安装包的 App Resources/licenses 提供。DeepSeek MIT 许可也随本发布的补充声明提供。各组件许可分别适用；分发时应保留相关作者、模型名称、许可和来源信息。 / Full texts are in the source archive's licenses folder and the installer's App Resources/licenses folder; the DeepSeek MIT license is also provided with these supplementary release notices. Preserve the applicable author, model name, license and source notices when redistributing.
