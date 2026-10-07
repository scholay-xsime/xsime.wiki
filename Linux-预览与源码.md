# Linux 预览与源码

Linux 目前有两条不同的使用路径，请先选择适合你的方式。

## 方案数据预览

[公开数据预览包](https://github.com/scholay/rimes/releases/tag/platform-preview-v0.1.0) 为已有 Fcitx5 Rime 或 IBus Rime 提供方案、词库及相关数据。先安装对应 Rime 前端，再阅读包内 README 和冲突检查说明。

该包不包含 RIMES 原生 Buffer、Capsule、Mailbox 或 AI 界面。不要把它作为完整原生 Linux 安装包使用。

## 实验性原生实现

主仓库 `platforms/linux/ime` 中提供 Fcitx5 addon，链接 librime、librime-lua 与 OpenCC。已有普通组字、候选、后台部署、基础 Buffer 和笔记型 Capsule。

尚未实现桌面的 Mailbox、AI/翻译/音乐工作台插件、完整剪贴板历史、iCloud、密码库、媒体资料库和跨批并击。当前也没有公开的原生稳定安装器。

## 从源码构建

以下操作供开发者在 Linux 测试环境中执行。从包含子模块的主仓库根目录开始；依赖包名按发行版变化，先查看依赖脚本输出。

```bash
platforms/linux/ime/scripts/deps.sh --print
# 按脚本说明安装发行版依赖后：
platforms/linux/ime/scripts/build.sh
platforms/linux/ime/scripts/install.sh
fcitx5 -r
```

默认安装前缀是 `~/.local`。随后在 Fcitx5 配置中添加 **RIMES**。如列表未刷新，按平台说明重启桌面会话。

## 数据与操作

原生实现的用户数据位于 `$XDG_DATA_HOME/rimes`，不要与现有 Fcitx5 Rime/IBus 的目录共用。基础 Buffer 使用 `Ctrl+Shift+B` / `Super+Shift+B`；笔记 Capsule 使用 `Ctrl+Shift+V` / `Super+Shift+V`，实际绑定受桌面环境影响。

首次词库部署在后台进行。部署过程中退出 Fcitx5 可能等待较长时间；不要同时启动另一个实例写同一词库。另有 X11 Firefox 中拖动工具栏后立即点击其他输入框的捕获问题，详见 [#43](https://github.com/scholay/rimes/issues/43)、[#44](https://github.com/scholay/rimes/issues/44)。

## 依据与延伸阅读

- [原生 Fcitx5 构建与限制](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/linux/ime/README.md)
- [方案数据预览说明](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/CROSS-PLATFORM-PREVIEW.md)
- [Linux Buffer 范围](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/linux/buffer/SPEC.md)
- [Linux Capsule 范围](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/linux/capsule/SPEC.md)
