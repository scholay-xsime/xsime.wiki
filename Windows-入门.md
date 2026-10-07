# Windows 入门

**当前公开版：1.1.1。** 面向 Windows 11 x64，使用原生 TSF 输入组件，包含 x64 Broker 和 x64/x86 TSF；不需要先安装小狼毫。

## 安装或升级

1. 从 [Windows 发布页](https://github.com/scholay/rimes/releases/tag/windows-v1.1.1) 下载 `RIMES-Windows-1.1.1-Setup.exe` 和 `SHA256SUMS`，核对文件哈希。
2. 升级前保存 Buffer 内容，从托盘退出 RIMES。
3. 使用安装时的同一 Windows 用户运行 EXE，并按系统提示授予管理员权限。常规升级无需先卸载，词库和设置保留。
4. 安装器若提示注销或重启，保存工作后按提示执行，让宿主卸载已加载的旧输入法 DLL。
5. 用 `Win+Space` 选择 RIMES，在开始菜单搜索 **RIMES Settings** 打开设置。托盘右键也可进入设置。

当前 EXE 未签名，Windows 可能提示未知发布者或 SmartScreen。请以项目发布页和哈希核对文件来源；安装器不会修改系统安全设置。

## 输入和 Buffer

普通输入通过 TSF 完成：空格确认候选，`1–9` 按标签选择，PageUp/PageDown 翻页，Esc 取消组字。候选字体、每页数量与竖排可在设置的外观页面调整。

公开 1.1.1 的旧默认 Buffer 入口为 **`Ctrl+Alt+B`**，也可通过托盘进入。当前主线源码将新用户默认值改为 `Ctrl+Shift+B` 并保留旧绑定；这是后续源码行为，不要据此判断已安装 1.1.1 的快捷键失效。

先在目标应用聚焦输入框，再打开 Buffer。切换目标或进入设置后，返回宿主需要明确重新绑定。不要把工作台显示出来等同于已经绑定到正确输入框。

## 当前问题与支持范围

Windows 应用兼容性、候选位置、多显示器/DPI、登录恢复和长期使用仍在持续验收。1.1.1 的发布说明分别记录自动测试、实际安装与尚未完成的宿主检查。

截至本次核对，1.1.2 尚未公开。候选闪烁、Shift 切换、QQ 宿主问题等请查看[常见问题](https://github.com/scholay/rimes/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)及对应 Issue，不把主线修复等同于公开包已解决。

## 数据与卸载

- 用户数据：`%APPDATA%\RIMES`
- 日志：`%LOCALAPPDATA%\RIMES\logs`
- 卸载入口：Windows“设置 → 应用 → 安装的应用”，或“程序和功能”。

1.1.1 提供系统卸载入口，默认保留词库、设置和凭据。遇到安装状态损坏时优先阅读发布说明和现有 Issue，不手工删除系统输入法注册项。

## 依据与延伸阅读

- [Windows 架构、源码快捷键与数据路径](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/windows/native/README.md)
- [公开 1.1.1 说明](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/windows/native/RELEASE-1.1.1.md)
