# LANPad 知识产权与依赖

- 基于 The-Fried-Fish / VoidLink（原 Moonlight iOS；保留上游版权），完整主项目许可证见仓库根目录 LICENSE.txt（GPL-3.0）。
- 新增的 13 键适配器、局域网规则、测试、脚本及 LANPad 图标按 GPL-3.0-only 随源码补丁提供。
- 未下载、解包或复制网易 UU 的 IPA、可执行文件、私有框架、图标、商标和原始资源。13 键的坐标/行为参考来自用户提供的中立 JSON，仅依其动作和位置配置 VoidLink 原生控件。未修改任何授权机制。
- 上游 Git 子模块分别保留原许可证：X1Kit、VoidLink C / ENet / NanoRS / SIMDe、ImGui、Moonlight Audio Haptics（具体许可证文件见依赖目录及 pins 日志）。
- SwiftPM 精确来源和版本记录在 VoidLink.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved。依赖是 SVGKit、OpenSSL-Package 及锁文件所列传递依赖；保留各自许可证。
- 上游版本自带 FFmpeg、SDL2、Opus 静态库；来源见 libs/Build.txt 和各子目录。未重建这些库。LANPad iPad 构建不再嵌入 EasyTier 动态载荷。若未来分发编译产物，仍需核对所有随包依赖的最新许可及对应源码供应要求。本交付不含任何 IPA 或已编译程序。
