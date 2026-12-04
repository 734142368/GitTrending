# 📅 OpenGithubs 日榜中文深度汇总（2026-12-03）

> 数据来源：[OpenGithubs/github-daily-rank](https://github.com/OpenGithubs/github-daily-rank) ｜ 共收录 **10** 个热门项目

## 📋 本期速览

| 排名 | 项目 | 语言 | 总 Star | 增长 | 一句话定位 |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | Rust | 6.2k | 🔺769 | 一个用 Rust 编写的开源无标准库 NVIDIA Linux 内核驱动，旨在完全替代官方闭源驱动，并解锁性能限制。 |
| 2 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 🔁 | Assembly | 5.5k | 🔺656 | 一个完全由纯 x86-64 汇编编写的大模型推理、训练与裸机操作系统项目，实现了零 C 语言、零标准库和零依赖。 |
| 3 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) 🔁 | C++ | 11.4k | 🔺460 | CrossDesk是一款轻量级、跨平台的远程桌面软件，支持桌面、浏览器、移动端和终端访问，并能集中管理和控制多台设备。 |
| 4 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) 🔁 | TypeScript | 16.1k | 🔺431 | 这是一个Google Stitch的代理技能库，遵循开放标准，为AI编码代理提供设计、构建和实用工具能力。 |
| 5 | [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) 🔁 | C | 5.4k | 🔺388 | 在arm64 Linux上将macOS的XNU内核作为可加载模块运行，实现macOS用户空间应用与Linux应用并存的原生体验。 |
| 6 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) 🔁 | Rust | 13.4k | 🔺381 | 一个Rust重写工具，支持将现有应用（如TypeScript、Python、Java等）逐步迁移到Rust，通过行为录制与验证确保重写后的功能与原版一致，提升性能和安全性。 |
| 7 | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) 🔁 | JavaScript | 10.9k | 🔺340 | 提供244种像素艺术特效代码库，涵盖多种游戏元素，并支持导出为精灵图或用于浏览器游戏，还附带AI生成工具。 |
| 8 | [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | Python | 4.3k | 🔺316 | 一个开源的 Python 脚本工具，自动向各大个人数据经纪商发送合法的拒绝授权与数据删除请求。 |
| 9 | [nexu-io/opengame](https://github.com/nexu-io/opengame) 🔁 | TypeScript | 5.2k | 🔺301 | 开源的超级游戏智能体，赋能 Claude Code、DeepSeek 等 AI 智能体一键开发、测试并发布 3D 与小游戏。 |
| 10 | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) 🔁 | Rust | 5.7k | 🔺214 | fast-anything 是一款性能优化工具，它能识别应用中的慢函数，利用AI代理将其精准重写为Rust代码，并验证效果，实现跨语言的局部性能飞跃。 |

---

## 🔍 项目功能详解

### 1. [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)

- **热度**：⭐ 6.2k（本期新增 🔺769）｜ **语言**：`Rust`
- **标签**：`Rust` `Linux Kernel Driver` `NVIDIA` `CUDA`
- **一句话定位**：一个用 Rust 编写的开源无标准库 NVIDIA Linux 内核驱动，旨在完全替代官方闭源驱动，并解锁性能限制。
- **核心功能**：
  - 完全兼容官方未修改的用户态组件（如 CUDA、PyTorch、Vulkan、OpenGL 及 nvidia-smi）
  - 移除官方软件限制，支持无限制的 NVENC 会话、矿卡满血算力、免重启 ECC 开关以及无许可 vGPU
  - 支持 V100 等显卡的 HBM2 内存超频与动态 P0 性能提升，并提供原生的 hwmon 传感器硬件遥测
- **适用场景**：适用于追求极致性能、开源自由度以及深度学习优化的 Linux 运维人员、AI 开发者及高级硬件玩家。

### 2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

- **热度**：⭐ 5.5k（本期新增 🔺656）｜ **语言**：`Assembly` · 🔁 连续/近期上榜
- **标签**：`Assembly` `Machine Learning` `OS Development`
- **一句话定位**：一个完全由纯 x86-64 汇编编写的大模型推理、训练与裸机操作系统项目，实现了零 C 语言、零标准库和零依赖。
- **核心功能**：
  - 完全使用 NASM 汇编实现，无 C 语言运行时及第三方依赖，体积仅几十KB
  - 包含 Qwen3-0.6B 推理、裸机引导系统、Mini-GPT 训练器及终端盲文 TUI 界面
  - 针对 CPU 进行了极致的 AVX2/FMA 汇编指令优化，推理性能超越部分主流 C++ 实现
- **适用场景**：适合底层系统开发者、汇编语言爱好者以及探索 AI 模型极致极限性能的研究人员。

### 3. [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)

- **热度**：⭐ 11.4k（本期新增 🔺460）｜ **语言**：`C++` · 🔁 连续/近期上榜
- **标签**：`远程桌面` `跨平台` `WebRTC` `CLI工具`
- **主页**：https://www.crossdesk.cn
- **一句话定位**：CrossDesk是一款轻量级、跨平台的远程桌面软件，支持桌面、浏览器、移动端和终端访问，并能集中管理和控制多台设备。
- **核心功能**：
  - 全面跨平台支持：可在Windows、macOS、Linux、iOS、Android、HarmonyOS上运行，并提供桌面、Web、移动和CLI客户端。
  - DeskHub多设备集中管理：支持实时预览、群组控制、批量输入及文件分发，高效管理多台远程设备。
  - 灵活连接与部署：支持局域网IP直连、P2P连接、TURN中继、SRTP加密，并可自托管部署，保障数据隐私。
  - 高质量音视频与文件传输：提供H.264/AV1硬件编解码、远程音频、分辨率调节及双向文件/文件夹拖拽传输。
  - 强大的终端控制器：通过CLI远程控制桌面，支持ANSI/Kitty/Sixel渲染，适用于无GUI环境或高级用户。
- **适用场景**：适用于需要远程控制和管理多台设备的个人用户、IT管理员和技术支持人员，尤其适合远程办公、跨平台协作以及集中监控和操作多台服务器或客户端的场景。

### 4. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

- **热度**：⭐ 16.1k（本期新增 🔺431）｜ **语言**：`TypeScript` · 🔁 连续/近期上榜
- **标签**：`AI开发` `代理技能` `开发工具` `Google Stitch`
- **主页**：https://stitch.withgoogle.com/docs/mcp/setup
- **一句话定位**：这是一个Google Stitch的代理技能库，遵循开放标准，为AI编码代理提供设计、构建和实用工具能力。
- **核心功能**：
  - 遵循Agent Skills开放标准，确保与多种编码代理兼容
  - 为Google Stitch MCP服务器提供设计、构建及通用工具等核心代理技能
  - 支持Codex、Claude Code、Cursor等主流AI编码工具的插件式安装
- **适用场景**：适用于希望通过Google Stitch MCP服务器，为AI编码代理（如Codex、Claude Code）扩展设计、开发和实用功能能力的开发者。

### 5. [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux)

- **热度**：⭐ 5.4k（本期新增 🔺388）｜ **语言**：`C` · 🔁 连续/近期上榜
- **标签**：`操作系统` `内核开发` `macOS` `Linux`
- **一句话定位**：在arm64 Linux上将macOS的XNU内核作为可加载模块运行，实现macOS用户空间应用与Linux应用并存的原生体验。
- **核心功能**：
  - 将macOS的XNU内核作为可加载模块嵌入arm64 Linux，实现原生运行。
  - 允许macOS用户空间应用与Linux应用在同一系统、同一CPU上并存运行。
  - 完整支持macOS桌面环境启动，包括图形界面、网络、文件系统等核心功能。
  - 提供GPU桥接（通过Vulkan和DRM），支持macOS Metal应用加速。
- **适用场景**：适用于希望在arm64 Linux系统上原生运行macOS应用、进行跨系统开发或探索内核融合的开发者和技术爱好者。

### 6. [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything)

- **热度**：⭐ 13.4k（本期新增 🔺381）｜ **语言**：`Rust` · 🔁 连续/近期上榜
- **标签**：`Rust` `代码迁移` `性能优化` `AI辅助开发`
- **主页**：rust-anything.com
- **一句话定位**：一个Rust重写工具，支持将现有应用（如TypeScript、Python、Java等）逐步迁移到Rust，通过行为录制与验证确保重写后的功能与原版一致，提升性能和安全性。
- **核心功能**：
  - 逐步重写与行为验证：通过录制原应用行为，逐步将代码迁移至Rust，并实时验证新旧行为一致性。
  - 广泛的语言支持：兼容TypeScript、Python、C、Go、Ruby、Java等多种主流语言的应用重写。
  - 显著的性能提升：能将CLI工具、HTTP服务和库等重写为Rust，实现数倍甚至数十倍的性能优化和资源消耗降低。
  - 灵活的迁移策略：支持整体应用重写，也可仅针对性能瓶颈或关键模块进行局部迁移。
- **适用场景**：适用于希望将现有应用（如Node.js、Python、Java等）迁移到Rust以提升性能、降低资源消耗或增强安全性的开发者和团队。可用于整体应用现代化，或仅优化关键性能瓶颈。

### 7. [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)

- **热度**：⭐ 10.9k（本期新增 🔺340）｜ **语言**：`JavaScript` · 🔁 连续/近期上榜
- **标签**：`像素艺术` `游戏开发` `视觉特效` `AI工具`
- **主页**：https://patch-gg.github.io/pixelfx/
- **一句话定位**：提供244种像素艺术特效代码库，涵盖多种游戏元素，并支持导出为精灵图或用于浏览器游戏，还附带AI生成工具。
- **核心功能**：
  - 包含244种高质量像素艺术特效，覆盖火焰、爆炸、魔法、UI等20多个类别。
  - 提供Claude Code技能，支持AI辅助生成和迭代新的像素特效。
  - 可直接用于浏览器游戏（如Canvas, Phaser, PixiJS），并支持导出为精灵图供任何游戏引擎使用。
  - 特效高度可定制，支持实时预览、重新着色、镜像翻转，部分特效包含角色动作链。
- **适用场景**：适用于游戏开发者、像素艺术家以及希望通过AI工具快速生成和定制游戏特效的用户，可用于制作各种风格的2D游戏或交互式应用。

### 8. [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)

- **热度**：⭐ 4.3k（本期新增 🔺316）｜ **语言**：`Python`
- **标签**：`数据隐私` `Python脚本`
- **主页**：https://agent.garrettstimpson.ca/remove
- **一句话定位**：一个开源的 Python 脚本工具，自动向各大个人数据经纪商发送合法的拒绝授权与数据删除请求。
- **核心功能**：
  - 自动生成符合当地法律法规（如 CCPA、GDPR 等）的正式删除与退订信件
  - 支持通过个人免费邮箱直接向数百家数据经纪商批量发送请求
  - 能够解析并追踪经纪商的回复邮件，提供后续跟进与投诉建议
- **适用场景**：适用于关注个人隐私保护、希望清理互联网上公开个人信息及数字足迹的普通网民。

### 9. [nexu-io/opengame](https://github.com/nexu-io/opengame)

- **热度**：⭐ 5.2k（本期新增 🔺301）｜ **语言**：`TypeScript` · 🔁 连续/近期上榜
- **标签**：`AI 游戏生成器` `AI 智能体` `游戏开发` `TypeScript`
- **一句话定位**：开源的超级游戏智能体，赋能 Claude Code、DeepSeek 等 AI 智能体一键开发、测试并发布 3D 与小游戏。
- **核心功能**：
  - 支持 22+ 本地主流编码智能体（Claude Code、DeepSeek、Codex 等），通过单一提示词驱动全栈游戏开发
  - 内置 25 款可直接运行和一键重构的 3D、Voxel 及 H5 游戏模板，开箱即用
  - 打通从游戏创作、逻辑校验、自动化测试到多平台（TapTap、微信小游戏、Telegram、各大广告网络）的一站式发布与变现流水线
- **适用场景**：适合独立游戏开发者、AI 编程爱好者以及希望快速构建、重构并发布跨平台游戏与可玩广告的创作者。

### 10. [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

- **热度**：⭐ 5.7k（本期新增 🔺214）｜ **语言**：`Rust` · 🔁 连续/近期上榜
- **标签**：`性能优化` `AI编程助手` `多语言互操作` `Rust`
- **主页**：https://www.npmjs.com/package/@el4cteo/fast-anything
- **一句话定位**：fast-anything 是一款性能优化工具，它能识别应用中的慢函数，利用AI代理将其精准重写为Rust代码，并验证效果，实现跨语言的局部性能飞跃。
- **核心功能**：
  - 精准识别应用中耗时函数，定位性能瓶颈。
  - AI代理（如Claude, Codex）自动将慢函数重写为高性能Rust代码。
  - 严格验证移植代码与原代码行为一致性及性能提升。
  - 支持Python、JS/TS、Java、Go等多种主流语言的局部优化。
  - 提供可切换、可回滚的Rust代码集成方案，并生成详细性能报告。
- **适用场景**：适用于希望提升现有应用性能的开发者、团队和架构师。当现有应用（如Python、Node.js等）遇到性能瓶颈，但又不想或不能完全重写时，可使用fast-anything快速定位并优化关键慢函数，实现显著加速。
