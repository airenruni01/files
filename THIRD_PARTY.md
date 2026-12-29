# ITProxy 1.6.0 第三方组件与字体

## 网络组件

下表列出随安装包提供的三个预编译组件。链接分别指向对应版本的源代码、构建说明和许可证。安装包使用上游发布的原始 AAR 或解压后的 Android 可执行文件。

| 组件 | 对应版本与源码 | 发布文件 | 许可证 |
| --- | --- | --- | --- |
| AndroidLibXrayLite | [v26.12.22](https://github.com/2dust/AndroidLibXrayLite/tree/v26.12.22) | [libv2ray.aar](https://github.com/2dust/AndroidLibXrayLite/releases/tag/v26.12.22) | [LGPL-3.0](licenses/AndroidLibXrayLite.LICENSE) |
| hev-socks5-tunnel | [2.21.0](https://github.com/heiher/hev-socks5-tunnel/tree/2.21.0) | [Android AAR](https://github.com/heiher/hev-socks5-tunnel/releases/tag/2.21.0) | [MIT](licenses/hev-socks5-tunnel.LICENSE) |
| mihomo | [v1.19.36](https://github.com/MetaCubeX/mihomo/tree/v1.19.36) | [Android 构建](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.36) | [GPL-3.0](licenses/mihomo.LICENSE) |

mihomo 在 Android 上按设备架构选择独立可执行文件。上游归档名称中的 arm64-v8、armv7、amd64 和 386 分别对应 arm64-v8a、armeabi-v7a、x86_64 和 x86。

## 二维码识别

客户端使用 [ZXing Core 3.6.0](https://github.com/zxing/zxing/tree/zxing-3.6.0/core) 在本机识别二维码。依赖坐标为 `com.google.zxing:core:3.6.0`。随附 [Apache License 2.0 原文](licenses/ZXing.LICENSE) 和 [上游第三方声明](licenses/ZXing.NOTICE)。

## 界面字体

从 1.6.0 Precision Console 起，客户端内置以下两款开放字体用于界面排版。字体文件原样打包，未修改字形；许可证全文随附在 `licenses/`。

| 字体 | 版本/来源 | 用途 | 许可证 |
| --- | --- | --- | --- |
| Inter | [4.1](https://github.com/rsms/inter/releases/tag/v4.1)（Regular / Medium / SemiBold / Bold TTF） | 标题、正文、按钮与表单 | [SIL Open Font License 1.1](licenses/Inter.OFL.txt) |
| JetBrains Mono | [2.304](https://github.com/JetBrains/JetBrainsMono/releases/tag/v2.304)（Regular / Medium / SemiBold TTF） | 技术标签、协议、计时、IP、流量数值与诊断日志 | [SIL Open Font License 1.1](licenses/JetBrainsMono.OFL.txt) |

其余 AndroidX / Kotlin 依赖按其各自许可证随 APK 分发，详见源码仓库的 Gradle 依赖清单及 APK 内 META-INF 许可文件。
