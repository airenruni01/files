# ITProxy 1.5.0 第三方组件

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
