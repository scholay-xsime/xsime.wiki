# Android 入门

**公开版：1.1.1 / code 15。** Android 8.0+，支持 arm64-v8a 和 x86_64。

## 安装和启用

1. 从 [Android 发布页](https://github.com/scholay/rimes/releases/tag/android-v1.1.1) 下载 APK，并核对 `SHA256SUMS`。
2. 按手机系统提示安装。正式版使用长期签名，可覆盖已有正式版并保留词库、设置。
3. 打开 RIMES 主 App，按引导到系统输入法设置中启用并选择它。各厂商设置名称可能不同。
4. 在普通文本框中用拼音输入 `nihao`，选择“你好”，再尝试 Buffer。

AAB 不是直接安装文件。开发包 `RIMES Dev` 使用不同应用身份，不等同正式版的覆盖升级。

## 常用输入

支持离线拼音、自然码双拼、五笔 86，以及英文和数字输入。候选栏左侧设置图标可调整方案、布局和配色，右侧按钮开关 Buffer。

九键布局使用拼音；切到自然码或五笔时回到 QWERTY。并击提供正交、分体布局和内置映射，尚不支持外部 Rime/并击方案导入。

## Buffer 与剪贴板

关闭 Buffer 时，候选确认后插入宿主。打开后，确认文字先进入 Buffer；“插入”发送下一块，“全部插入”发送剩余内容。关闭 Buffer 不会自动发送存留文字。切换输入框、隐藏或切换键盘时，临时状态会清理。

1.1.1 包含本地剪贴板：只有主动收录才保存，点击记录先放入 Buffer，再由你确认上屏。密码和私密输入框禁用相关功能。它不会因为打开历史列表而持续监听系统剪贴板。

## 翻译和在线 AI

默认本地翻译使用 CC-CEDICT 做中英文词语、短语查询，**不是上下文整句翻译**；未命中的片段会保留原文并提示覆盖情况。

需要在线 AI 时，在“AI 服务 → 连接设置”填写 HTTPS 接口地址、模型和自己的 API Key，启用在线 AI；如需 AI 翻译，再启用对应选项。基础地址和完整 `/chat/completions` 地址均可按界面配置。

选择工具，输入文本后主动运行。运行时可以取消；完整结果出现后再确认插入。请求失败保留原文，不会悄悄改成 Mock。Mock 是明确标示的本地演示，不是真实模型回答。

“字符画”当前在线输出为文本内容或提示词，不应当作图片生成能力。完整插件入口见[插件管理](https://github.com/scholay/rimes/wiki/%E6%8F%92%E4%BB%B6%E7%AE%A1%E7%90%86)。

## 已验证范围

1.1.1 已在小米 Android 16 真机验证保留数据升级、候选上屏、Buffer、密码字段隔离和剪贴板流程。其他厂商、最低系统版本与长期使用仍需继续覆盖；这不影响它已公开发布的事实。

## 依据与延伸阅读

- [Android 1.1.1 发布记录](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/android/RELEASE.md)
- [Android 输入、翻译与 AI 行为](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/android/README.md)
- [正式包验收范围](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/validation/release-refresh-20261007.md)
