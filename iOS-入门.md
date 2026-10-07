# iOS 入门

**公开版：1.1.0；iPhone、iOS 17+。** 从 [App Store](https://apps.apple.com/us/app/lingxi-ime/id6814620242) 安装 Lingxi IME。应用与系统键盘可能仍显示 RIMES。

## 启用键盘

1. 安装后先打开主 App，查看键盘设置说明。
2. 到“设置 → 通用 → 键盘 → 键盘 → 添加新键盘”中添加 RIMES。
3. 在普通输入框中通过地球键切换到 RIMES，先验证离线输入。
4. 需要在线 AI、读取剪贴板或从键盘导出图片时，再按功能说明开启“允许完全访问”。

普通输入与 Buffer 编辑无需完全访问。密码框以及不允许第三方键盘的应用会使用系统键盘。

## 输入与布局

内置拼音、自然码双拼、五笔 86 和英文，支持九键拼音、并击布局、繁简切换、候选展开和自定义键位。候选栏左侧设置入口可以调整方案与布局；组字期间部分设置入口会收起。

空格选择候选。组字时 Return 确认原始编码，同一次操作不会同时发送 Buffer。

## Buffer 的基本流程

1. 用候选栏右侧的 Buffer 按钮打开工作台。
2. 在输入行写作，也可主动导入当前输入框可读的文本，或使用粘贴入口。
3. 需要时选择翻译、润色等工具，先检查结果。
4. 点纸飞机逐块插入；长按一秒插入全部剩余块。

**插入文字不会替你发送聊天消息。** Buffer 草稿保存在键盘会话内存中，键盘会话结束时清除；重要文字请及时插入或另行保存。

## 本地翻译与 AI

Apple 本地翻译要求 **iOS 26+**。先在主 App 下载所需语言模型，再在 Buffer 选择语言方向。模型不可用时不会自动改用外部 AI。

在线 AI 使用你配置的 HTTPS Chat Completions 服务、模型和 API Key。只有在确认接收方并主动提交后，当前 Buffer 文本才会发给该服务。密钥保存在本设备 Keychain。

## 导入与版本差异

兼容 Rime 方案包可在主 App 的“Rime 方案包与导入”中选择 ZIP，查看检查结果，完成部署、试打和启用。普通键位 JSON 与 Rime 方案 ZIP 是不同类型，不能互相替代。

主线源码还包含主动收录的本地剪贴板等后续改动，不能仅凭源码 README 认为商店 1.1.0 已具备。想测试后续构建，可使用 [TestFlight 邀请](https://testflight.apple.com/join/Kdj9RB4q)，以实际提供的版本为准。

## 依据与延伸阅读

- [iOS 源码功能与构建说明（包含后续改动）](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/ios/README.md)
- [iOS 数据与权限说明](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/ios/PRIVACY.md)
- [商店版本与后续构建的区别](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/validation/release-refresh-20261007.md)
