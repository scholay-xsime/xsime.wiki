# macOS 入门

适用公开版 **1.1.1**，macOS 13 及以上。安装包包含 librime 与词库，无需先安装鼠须管。

## 安装并输入第一句话

1. 打开 [macOS 发布页](https://github.com/scholay/rimes/releases/tag/v1.1.1)，下载 PKG 和校验文件。
2. 核对下载文件，双击 PKG，按系统安装器提示完成安装。当前正式包已通过 Developer ID 签名和 Apple 公证。
3. 到“系统设置 → 键盘 → 输入法”确认并启用 RIMES，再从输入法菜单切换到它。
4. 在普通文本编辑器中选择雾凇全拼，输入 `nihao`，用空格选择候选“你好”。
5. 如果输入菜单未刷新，先在系统键盘设置中确认；仍不出现时保存工作后注销再登录。

## 常用入口

以下是产品默认快捷键，已有自定义绑定以设置中显示为准。

| 功能 | 默认快捷键 | 用途 |
| --- | --- | --- |
| Buffer | `⌘⇧B` | 上屏前编辑和使用插件 |
| Capsule | `⌘⇧V` | 剪贴板和本机资料 |
| Mailbox | `⌘⇧M` | 对话、终端和收件 |
| 设置 | `⌘⇧S` | 输入、快捷键、插件和连接器 |

在其他输入法下调用这些入口时，RIMES 会先尝试切换为当前输入法。关闭窗口后不会恢复此前的输入法；你可以自行切回。

## 第一次使用 Buffer

在目标应用点入输入框，按 `⌘⇧B`，点击 Buffer 输入区开始捕获。输入一小段文字，确认它留在 Buffer，再使用投递按钮插入目标输入框。切换到其他输入框后，需要重新确认目标。详见 [Buffer 工作台](https://github.com/scholay/rimes/wiki/Buffer-%E5%B7%A5%E4%BD%9C%E5%8F%B0)。

## 权限按功能开启

普通 Rime 输入通过系统输入法接口完成。Capsule 可选自动粘贴需要辅助功能权限；截图、录屏等按系统提示授予对应权限。可以先使用普通输入，再按需要启用周边能力。

Apple 本地翻译要求 macOS 15+，并受语言模型可用性影响。AI 插件需要另外配置连接器；安装 RIMES 不会附带 AI 服务凭据。

## 升级和数据

常规升级直接安装新的正式 PKG，保留词库与设置。用户数据位于 `~/Library/RIMES`，与鼠须管的 `~/Library/Rime` 分离。

正式 PKG 安装在 `/Library/Input Methods/RIMES.app`；开发脚本使用 `~/Library/Input Methods/RIMES.app`。这两类安装不要自行复制成多个同身份 App。需要从正式包切回开发环境时，先阅读[开发与贡献](https://github.com/scholay/rimes/wiki/%E5%BC%80%E5%8F%91%E4%B8%8E%E8%B4%A1%E7%8C%AE)。

## 当前兼容问题

macOS 27 的 App Store 沙盒版微信、QQ 有切换输入法导致宿主闪退的报告，[#90](https://github.com/scholay/rimes/issues/90) 尚在跟踪。遇到时先切回其他输入法、保存文字，再按专门的恢复指引操作。该问题不能仅凭安装成功或重启应用判断已经解决。

## 依据与延伸阅读

- [微信 / QQ 按应用备份缓存的恢复指引](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/docs/macos/input-source-cache-recovery.md)
- [全局入口与输入源切换实现](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/Sources/RimeBuffer/GlobalHotKeyController.swift)
- [开发安装路径与数据保护](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/build_install.sh)
