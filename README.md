# VoiceControl（车机全局离线语音总控）

独立离线语音控制终端（`com.mycar.voice`），基于 `sherpa-onnx` 离线语音识别模型与全局悬浮球，统一语音调度 **MyMusic（音乐）**、**高德车机导航** 与 **PITV（电视直播/点播）**。

- **包名**：`com.mycar.voice`
- **版本**：`0.3` (`versionCode 3`)
- **兼容范围**：Android 7.0+ (`minSdk 24` / `targetSdk 34`)
- **支持架构**：`armeabi-v7a` / `arm64-v8a` / `x86_64`

---

## 📝 更新日志 (v0.3)

- 🎙️ **音频前端降噪与回声消除**：录音链路自动挂载系统级 `NoiseSuppressor` 与 `AcousticEchoCanceler`（设备不支持时安全跳过），降低车机风噪、胎噪及扬声器回声干扰。
- 🔊 **平滑 AGC 动态增益**：基于实时 RMS 电平对有效语音进行平滑增益（`1.0x ~ 8.0x`）与限幅防爆音（`[-0.98f, 0.98f]`），显著改善车机远场及小声说话时的唤醒与识别表现。
- ⚡ **KWS 唤醒与 Endpoint 判停调优**：唤醒词升级为 **`“小智同学”`**（`#0.13` / `keywordsScore=2.0f`），默认唤醒超时调整为 `15 秒`（支持 `10 / 15 / 20 / 25 / 30 / 40 秒` 循环切换），并将 ASR 句中停顿判停时长放宽至 `1.35s`（静音判停 `2.5s`）。

---

## ✨ 核心功能

1. **KWS + ASR 混合离线识别**
   - **待命唤醒**：使用轻量级 `KeywordSpotter`（`assets/kws/`）低功耗监听唤醒词 **`“小智同学”`**。
   - **自由指令识别**：唤醒后切换 `OnlineRecognizer`（`assets/asr/`）识别完整自然语言指令，并在 `VoiceRouter` 结合常用同音纠错与拼音模糊匹配（API 29+）提高车机噪环境命中率。
   - 支持**唤醒模式**（说“小智同学”唤醒 → 执行完自动休眠）与**连续直听模式**切换。
2. **云希语音回复与音乐压低（Duck）**
   - 内置离线云希语音提示音（唤醒回复、执行成功、超时休眠），播报期间自动屏蔽麦克风防自激，并通知 `MyMusic` 自动压低音乐音量。
3. **全局悬浮球（`FloatingVoiceService`）**
   - 支持开机/控制中心一键开启全局悬浮球与坐标位置记忆，关闭主界面时可保留悬浮球后台运行。
   - **动态大小与波形状态**：关闭态 `48dp` 精巧不遮挡，待命/唤醒/执行态放大至 `70dp` 并通过 `VoiceWaveView` 实时显示声音波形与红/蓝/灰状态色；短按开关监听，长按快速回到控制中心。
4. **多应用总控路由（`VoiceRouter`）**
   - **高德导航**：支持“导航到 XXX / 回家 / 去公司 / 打开导航 / 关闭导航”。
   - **PITV 电视**：支持“打开电视 / 换台 / 下一台 / 上一台 / 看 XXX 频道 / 关闭电视”。
   - **MyMusic 音乐**：支持“播放 XXX / 暂停 / 下一首 / 上一首 / 单曲循环 / 定时关闭 / 关闭音乐”。
   - **上下文退出**：说“退出 / 关闭软件 / 关闭应用”时，按最近操作的媒体目标（音乐或电视）精准关闭对应应用。
5. **加密模型打包**
   - 离线 KWS / ASR 模型文件经 `AssetCrypto` + Native C++ 加密打包为 `core.pak` 随包发布。

---

## 📁 代码结构

- `app/src/main/java/com/mycar/voice/MainActivity.kt`：语音控制中心界面与交互设置（唤醒模式、语音播报、超时时间、音量压低、悬浮球位置记忆）
- `app/src/main/java/com/mycar/voice/FloatingVoiceService.kt`：全局悬浮球前台服务与动态尺寸/手势控制
- `app/src/main/java/com/mycar/voice/VoiceCommandEngine.kt`：基于 `sherpa-onnx 2.0.3` 的 KWS + ASR 混合识别与音频采集引擎
- `app/src/main/java/com/mycar/voice/VoiceRouter.kt`：唤醒会话状态机、同音/拼音匹配及导航/电视/音乐跨应用指令路由
- `app/src/main/java/com/mycar/voice/VoiceWaveView.kt`：悬浮球与主界面实时语音波形动画视图
- `app/src/main/java/com/mycar/voice/AssetCrypto.kt`：`core.pak` 加密模型资源加载器

---

## 🛠️ 编译构建

工程根目录下提供 `build.bat`（自动打包加密 `core.pak` 并分 ABI 构建）：

```bat
:: Debug 构建
build.bat assembleDebug --no-daemon

:: Release 构建（已启用 minifyEnabled + shrinkResources）
build.bat assembleRelease --no-daemon
```

输出产物位于 `app/build/outputs/apk/debug/` 与 `app/build/outputs/apk/release/`（按 `armeabi-v7a`、`arm64-v8a`、`x86_64` 分包）。

---

## ⚖️ 免责声明与安全驾驶提示

1. 本项目仅用于个人学习、车机离线语音交互与端侧模型部署技术交流，不提供任何商业服务。
2. **行车安全提示**：驾车过程中请始终以道路安全为第一要务，切勿在高速或复杂路况下分心操作屏幕或调试应用；语音识别受车内噪声与硬件麦克风素质影响可能存在误触发或偏差。
3. 请勿将本项目用于任何商业盈利、非法分发或侵犯第三方合法权益的用途，因不当使用产生的风险与责任由使用者自行承担。
