# 老夏声画助手 v1.10.0 | Lao Xia Voice & Screen Assistant

我做了一个 Mac 菜单栏小工具，把语音输入、文字朗读、录音和录屏放在一起。刚出炉，感兴趣、不怕折腾的朋友可以玩玩。

**安装版仅支持 Intel Mac（x86-64），需要 macOS 15 或更新。** Apple Silicon、Windows 和 Linux 的朋友可以下载源码技能包，按自己的系统移植和构建。包内有识别核心、桌面源码和移植说明，其他平台还没有经过验证的成品安装包。

- **跨软件语音输入**。点到你要输入的文本框，长按 `Option（Alt）` 开始说，松开即结束。识别文字会尝试填入当前输入框。自定义输入框的兼容性因软件而异。
- **文字朗读**。目前可朗读助手对话框里的文字。
- **录音**。可录系统播放的声音，也可用电脑内置或 macOS 识别的外接麦克风单独录音。
- **录屏与游戏解说**。屏幕画面和系统声音保存在 MP4，麦克风解说单独存成同名 WAV，两份文件会自动对齐，方便剪辑时分别处理游戏声和人声。

基础语音识别在本机运行。录屏、麦克风和自动填字按功能需要获得相应 macOS 权限。安装包采用固定自签证书，尚未做 Apple 公证。

如果用着不顺手，欢迎单独反馈给我。最好带上设备、系统版本、哪个软件或哪一步遇到了问题，我会继续修改升级。

## 下载哪个包

请在 [Releases](https://github.com/cawallix-arch/laoxia-voice-assistant/releases) 下载对应版本。

- **Intel Mac 安装包** `laoxia-voice-assistant-v1.10.0-b29-macOS15-Intel-with-notices.zip`。解压后将 App 放到「应用程序」或自己的应用程序目录，打开后在菜单栏找到它。已有安装请先退出旧版。首次打开遇到系统提示时，使用 macOS 提供的单应用确认流程。
- **源码技能包** `laoxia-voice-source-v1.10.0-b29-licensed.zip`。从 `SKILL.md` 和构建说明开始。先验证目标系统上的离线识别，再适配该系统的权限、录屏、快捷键和窗口。
- **文件校验** `SHA256SUMS.txt`。

**模型来源与合规 / Model provenance and licensing:** 本地语音模型最初通过 DeepSeek Harness 取得，权重来自 SenseVoiceSmall 和 Silero VAD。详见 [模型来源与许可声明 / Model provenance and licenses](MODEL_LICENSES.md)。

## 许可

本项目原创代码按 [MIT License](LICENSE) 分享。模型和第三方组件沿用各自许可，详情见 [第三方声明](THIRD_PARTY_NOTICES.md)。

---

# Lao Xia Voice & Screen Assistant v1.10.0 (build 29)

A small macOS menu-bar utility combining dictation, text-to-speech, audio recording, and screen recording.

**The ready-to-install build supports Intel Mac (x86-64) and macOS 15 or later only.** The source archive is available for adaptation to Apple Silicon, Windows, and Linux. These platforms have not been validated.

## Features

- **Dictation across applications:** focus a text field, hold Option (Alt) to speak, then release to finish. Transcribed text is inserted where supported; custom text fields may behave differently.
- **Text-to-speech:** currently reads text in the assistant's own dialog.
- **Audio recording:** record system audio or independently record a built-in/external microphone recognized by macOS.
- **Screen recording and game commentary:** save the video and system sound as an MP4 and microphone commentary as a separate, time-aligned WAV for editing.

Basic speech recognition runs locally. macOS permissions are required for microphone recording, screen/system audio capture, and accessibility-based text insertion.

## Download and installation

Go to [Releases](https://github.com/cawallix-arch/laoxia-voice-assistant/releases).

- Intel installer: `laoxia-voice-assistant-v1.10.0-b29-macOS15-Intel-with-notices.zip`. Unzip and move the App to Applications or another application directory. Quit the previous version before opening this one. It uses a fixed self-signed certificate and has not been notarized by Apple. Verify the SHA-256 checksum and use macOS's per-app confirmation if required.
- Source and porting guide: `laoxia-voice-source-v1.10.0-b29-licensed.zip`. Start with SKILL.md and the build/porting documentation. Adapt permissions, shortcuts, recording and desktop integration to the target platform.
- SHA-256 checksums: `SHA256SUMS.txt` in the repository and `voice-licensed-SHA256SUMS.txt` in the Release.

This is an early public release. Please report issues with your hardware, OS version, app and steps to reproduce.

## License

Original code and documentation owned by Lao Xia AI Workbench are available under the [MIT License](LICENSE). Third-party software and weights remain subject to their respective licenses. See the [third-party notices](THIRD_PARTY_NOTICES.md).
