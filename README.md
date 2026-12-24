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

## 遇到的问题与解决（2026-12-23 补记）

- **物品名显示为代码**：如武器显示 sword 077 一类编号。根因是物品/美术数据在单独的美术包里，中文美术包没随包。把中文美术包并入同一个 zip（`dualscreen/art/`），manifest/模块路径由 `user:art/` 改 `file:art/`（一处等长路径补丁），下载一个包即完整汉化。
- **屏幕边缘白色线框**：1 像素白边。背景图向边缘外扩、去掉宽画布声明后消除（cn3 定版，实机验证 OK）。
- **字体**：自带中文字体图集（totk_cn.mfnt/png）在 zip 内。
- **代码修改存档**：模块为官方原样未改；改动在 manifest、美术包与上述路径补丁。最终版 manifest 补传在 `source/manifest.json`（含 package.json）；当时的构建脚本已在清理中删除，未能保留，这是缺口。


## 完整源码重建（2026-12-24）

此前本地源码文件夹已删，仓库只有成品包和部分改动记录。现按官方源码
（igawa6/eden-duo-companions 基线 `14e09fb`，与交付版 1.0.1 cn3 的官方基线一致）
加本汉化/适配改动记录重建完整源码：`source/` 下含 `native/`、`tools/`、
`packages/TearsOfTheKingdom/`、`docs/`，只收源码、不收编译过程文件。
构建命令见 `source/BUILD.md`，克隆后按命令可直接编译出 `0100F2C0115B6000.so`（已实测）。
重建产物功能与交付版一致，逐字节不保证相同。
Ubuntu 本地源码文件夹与本仓库 main 一致。
