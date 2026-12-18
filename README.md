# Peanuts Native Companion - Tears of the Kingdom CN

《塞尔达传说 王国之泪》下屏 companion 汉化适配版，基于官方 companion 1.0.1 包。

- 兼容游戏版本：1.4.3
- 下屏适配：Lite+ 1280×960
- 汉化：名词全部对照游戏官方简中文本；中文美术包（物品名/图标）已并入同一个 zip，下载一个包即完整汉化
- 最终版：去除屏幕边缘白色线框，Gabrie 实机验证 OK

## 下载与还原

GitHub 连接器传不了二进制 zip，包以 base64 分片存放（`.00.b64` ~ `.08.b64` 共 9 片）。克隆仓库后在仓库目录执行：

```sh
cat TearsOfTheKingdom-1.0.1-official-lite-cn3.dsmod.zip.*.b64 | base64 -d > TearsOfTheKingdom-1.0.1-official-lite-cn3.dsmod.zip
sha256sum TearsOfTheKingdom-1.0.1-official-lite-cn3.dsmod.zip
```

还原出的 zip 应为 31,469,907 字节，sha256：

```
fdbe14baacefc1c5e63448f0e53ccff8c9e55ed589f42c0f0e697937987140c0
```

## 安装

把还原出的 `.dsmod.zip` 放到设备 Download，游戏长按 → Add-ons → Install → Dual screen mods，选这个包。
