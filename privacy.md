# cuebo 隐私政策 / Privacy Policy

更新日期 / Updated: 2026-11-29

## 简体中文

cuebo 是可配置模型、能力、插件和 Skill 的个人 AI 助理。使用某项功能时，相关数据可能由设备发送给你选择的服务。请在启用能力和添加第三方内容前阅读以下说明。

### 保存的数据

对话、Agent 配置、记忆、插件和 Skill 等工作区内容保存在设备上。模型及其他服务的密钥保存在 iOS 钥匙串中。启用 iCloud 备份或同步后，所选工作区内容会进入你的 Apple iCloud 私有数据库；其存储和同步受 Apple 的条款及隐私政策约束。关闭同步不会自动删除 Apple 已保存的副本。

### 发送给模型和第三方服务的数据

发起对话时，应用会将当前对话所需的文字、你提供的附件，以及按配置启用的 Agent 指令、记忆和工具结果发送给你选择的模型服务商。模型服务商会收到调用所需的 API Key。模型服务商如何处理这些数据取决于其政策。你配置的 SSH、沙箱及其他外部服务也会收到执行相应操作所需的数据和凭据。

应用可从 GitHub 下载你选择的 Skill、插件和界面组件。你安装的插件在启用并获得相应能力后，可访问被授权的系统能力或网络域名；插件及目标网站如何处理数据取决于其代码和政策。请只安装可信来源的内容。

### Gmail 插件

连接可选的 Gmail 插件时，Cuebo 向 Google 请求读取、撰写、发送和整理邮件及管理标签的权限。只有在你要求 Agent 执行 Gmail 任务时，应用才使用这些权限。搜索先返回邮件标识，任务需要时才读取内容。发送邮件、修改或删除草稿、改变标签和移入废纸篓均需你在应用内批准；Cuebo 不永久删除 Gmail 邮件。

Gmail API 请求由设备直接发送给 Google。位于 oauth.myservers.plus 的 OAuth 中转服务只接收授权码并向 Google 换取或刷新令牌，不持久保存邮件或令牌。令牌返回 Cuebo 后保存在 iOS 钥匙串，直到你断开插件连接。

当你让 Agent 处理 Gmail 时，所需工具结果可能包含邮件标题、正文或小型文本附件，并可能发送给你配置的模型服务商。请在连接前了解该服务商的数据政策。Cuebo 自身不将 Gmail 数据用于广告、销售或训练通用 AI 模型，并遵守 [Google Workspace 用户数据和开发者政策](https://developers.google.com/workspace/workspace-api-user-data-developer-policy) 的 Limited Use 要求。在插件设置中断开 Gmail 可删除本机令牌，也可在 Google 账号的第三方连接中撤销授权。此前已发送给模型服务商的数据由其政策管理。

### 设备权限与浏览器

日历、家庭设备、健康、位置、照片、麦克风和语音识别等能力只在你启用或请求相应功能并授予系统权限后使用。相关结果在你要求 Agent 处理时可能进入发送给模型的对话内容。内置浏览器会在设备上保存网站数据（包括登录状态）；访问的网站可能按各自政策收集信息。你可以在 iOS 设置中撤销系统权限。

### 帮助改进与故障诊断

“帮助改进”默认开启，可随时在“设置 → 关于”中关闭。开启时，cuebo 使用 Google Firebase Analytics 统计引导进度、功能使用、模型服务商类别、Agent 运行结果与耗时、工具类别等信息；使用 Firebase Crashlytics 收集崩溃堆栈、设备和系统信息、有限的故障分类及相关操作记录，以改进稳定性。Google Analytics 会使用应用安装实例标识符，也可能根据经过处理的网络地址推断大致地区。我们不会主动把对话内容、附件、API Key、网址、文件名或原始错误文本写入分析事件或故障报告。

关闭“帮助改进”后，应用停止后续使用统计和故障上报，并删除设备上尚未发送的 Crashlytics 报告；崩溃收集设置在下次启动后完全生效。已发送给 Google 的信息受其数据保留设置和政策约束。如需请求协助处理这些数据，请通过下方邮箱联系我们。更多信息见 [Firebase 隐私与安全说明](https://firebase.google.com/support/privacy)。

### 保留和控制

你可以在应用中删除会话、Agent、插件等内容，或关闭相关能力及 iCloud 同步。第三方模型、网站、服务及 Apple 已接收的数据应按其各自政策管理。若需询问数据处理或请求协助，请联系 [codeloverql@gmail.com](mailto:codeloverql@gmail.com)。

## English

cuebo is a personal AI assistant with configurable models, capabilities, plugins, and Skills. Data relevant to a feature may be sent from your device to the service you choose when you use that feature.

### Stored data

Conversations, Agent settings, memory, plugins, Skills, and other workspace content are stored on your device. API keys and other service credentials are stored in the iOS Keychain. If you enable iCloud backup or sync, selected workspace content is stored in your private Apple iCloud database, subject to Apple's terms and privacy policy. Turning sync off does not automatically erase copies already stored by Apple.

### Model and external services

When you start a conversation, the app sends the text needed for that conversation, attachments you provide, and enabled Agent instructions, memory, and tool results to the model provider you select. The provider receives the API key needed for the request. Its handling of that information is governed by its own policy. SSH, sandbox, and other external services you configure receive the data and credentials needed to carry out the requested action.

The app can download Skills, plugins, and UI components you select from GitHub. An enabled plugin may use authorized device capabilities or network domains. Data handling by plugins and destination sites depends on their code and policies; install content only from sources you trust.

### Gmail plugin

If you choose to connect the optional Gmail plugin, Cuebo asks Google for permission to read, compose, send and organize mail and manage labels. The app uses these permissions only for Gmail tasks you request. Searches return message identifiers first; content is read when the requested task needs it. Sending mail, changing or deleting drafts, changing labels and moving mail to Trash require your approval in the app. Cuebo does not permanently delete Gmail messages.

Gmail API calls go directly from your device to Google. The OAuth relay at oauth.myservers.plus receives the authorization code and exchanges or refreshes tokens with Google. It does not persist your mail or tokens. Tokens are returned to Cuebo and stored in the iOS Keychain until you disconnect the plugin.

When you ask an Agent to use Gmail, relevant tool results may include message headers, body text or small text attachments and may be sent to the model provider you configured. Review that provider's data practices before connecting. Cuebo itself does not use Gmail data for advertising, sell it, or use it to train or improve a general AI model. Cuebo's use of information received from Google Workspace APIs adheres to the [Google Workspace User Data and Developer Policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy), including its Limited Use requirements. Disconnect Gmail in the plugin settings to delete the device's tokens, or revoke Cuebo's access in your Google Account. Data previously sent to your selected model provider is handled under its policy.

### Device permissions and browser

Calendar, Home, health, location, photo, microphone, and speech recognition features are used only after you enable or request them and grant the relevant system permission. Results may become part of a model request when you ask the Agent to use them. The built-in browser stores website data, including sign-in state, on your device. Websites may collect information under their own policies. You can revoke device permissions in iOS Settings.

### Product analytics and diagnostics

“Help Improve” is on by default and can be turned off at any time in Settings → About. While enabled, cuebo uses Google Firebase Analytics to measure onboarding progress, feature use, model provider category, Agent run outcomes and duration, and tool categories. Firebase Crashlytics collects crash stacks, device and OS information, limited issue categories, and related action breadcrumbs to improve reliability. Google Analytics uses an app instance identifier and may derive an approximate region from processed network information. We do not deliberately include conversation content, attachments, API keys, URLs, file names, or raw error messages in analytics events or crash reports.

Turning off “Help Improve” stops subsequent usage statistics and error reporting and deletes unsent Crashlytics reports on the device. The crash collection setting takes full effect after the next app launch. Information already sent to Google is subject to its data retention settings and policies. Contact us using the address below for help with data requests. See [Firebase Privacy and Security](https://firebase.google.com/support/privacy) for more information.

### Retention and choices

You can delete conversations, Agents, plugins, and other content in the app, or disable capabilities and iCloud sync. Manage information already received by Apple, model providers, websites, or other services under their respective policies. For privacy questions or assistance, contact [codeloverql@gmail.com](mailto:codeloverql@gmail.com).
