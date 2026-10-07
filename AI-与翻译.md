# AI 与翻译

普通输入可以离线使用。翻译和 AI 的运行方式由平台与所选工具决定，先分清本地能力和外部服务。

## 翻译的三种实现

| 平台 / 工具 | 运行方式 | 使用前准备 |
| --- | --- | --- |
| macOS 实时翻译 | Apple 本地翻译，macOS 15+ | 准备支持的语言模型，选择语言方向 |
| iOS 本地翻译 | Apple 本地翻译，iOS 26+ | 先在主 App 下载语言模型 |
| Android 本地翻译 | CC-CEDICT 中英文词语、短语查询 | 随包数据，无需另行下载词典 |
| 显式选用的在线 AI | 请求你配置的外部服务 | 服务地址、模型、授权或 API Key |

Android 本地词语查询不等同于整句语境翻译。Apple 本地翻译不可用时，不会自动转发到外部 AI。

## macOS 的三个 AI 渠道插件

| 插件名称 | 稳定 ID | 使用方式 |
| --- | --- | --- |
| ChatGPT | `builtin.codex-cli` | 本机 Codex CLI 与相应账户授权 |
| Claude | `builtin.claude-code-cli` | 本机 Claude Code CLI 与相应账户授权 |
| AI API | `builtin.openai-compatible` | OpenAI 兼容 API 的服务配置 |

在“设置 → 插件”中按需安装并启用，再在连接器相关页面完成配置。ChatGPT 与 Claude 可通过插件设置或 Buffer 工具栏选择模型和推理深度，具体可选项以当前界面与服务权限为准。

这三个插件把 Buffer 原文作为请求交给对应渠道。想润色、回答或改写，就在原文中写清要求；Polisher、LaTeX 等专题插件另有自己的任务指令。旧文档中的单一“AI 生成”插件和通用格式下拉框属于早期设计。

CLI 运行在本机，不代表模型推理离线完成。相关服务仍使用其账户、网络与计费规则。

## 手机端配置

iOS 使用自己的 HTTPS Chat Completions 服务、模型 ID 和 Key，首次发送前还要确认接收方；在线 AI 需要完全访问。

Android 在“AI 服务 → 连接设置”中填写 HTTPS 地址、模型和 Key，显式开启在线 AI。密钥为空保存会在同一服务下保留已有密钥；更换服务接收方时按界面重新配置。

配置中不要照抄他人的模型名称或假定所有服务都支持同一协议。模型列表无法读取时，按界面允许的方式填写服务实际支持的模型 ID。

## 使用与排错

1. 输入少量不含敏感信息的测试文本，主动运行一次。
2. 等待完整结果，阅读后再插入。
3. 401/403 通常应检查授权或 Key；402 检查服务账户额度；429 表示需要按服务限制稍后重试。
4. 如果取消、修改原文或切换目标导致结果失效，重新运行，不反复按发送。

网络失败不是离线成功。Android 的 Mock 只是本地演示，真实请求失败不会以 Mock 伪装完成。第三方服务可能另收费用，数据保留与训练政策由服务方决定。

## 依据与延伸阅读

- [AI 渠道拆分与插件配置](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/PLUGIN-CONFIGURATION.md)
- [iOS 可选 AI 的接收方与数据边界](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/ios/PRIVACY.md)
- [Android 在线服务与错误处理](https://github.com/scholay/rimes/blob/f4811ad85edad979fe51363451376d6df0c97a35/platforms/android/README.md)
