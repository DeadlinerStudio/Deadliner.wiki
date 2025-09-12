## 1. 功能简介

Deadliner 提供 AI 智能辅助功能，帮助用户在日常任务管理中实现更高效的提醒、规划与优化。Deadliner AI 通过接入 AI 服务商，为用户提供从长段文本中提取任务信息的能力，帮助用户快速创建任务并提升效率。

## 2. 配置 Deadliner AI

### 2.1 从 AI 提供商获得 API Key

Deadliner 预设支持以下 AI 提供商：

- [DeepSeek](https://platform.deepseek.com)
- [OpenAI (ChatGPT)](https://platform.openai.com)
- [通义千问](https://help.aliyun.com/zh/model-studio/get-api-key)

同时，Deadliner AI 支持自定义添加任何支持 OpenAI HTTP服务格式的 AI 提供商。我们强烈推荐普通用户使用预设的 AI 提供商以获得最佳体验。

请登录 AI 提供商的账号并充值获得 API Key。下面以 DeepSeek 为例：

- 使用浏览器前往[DeepSeek开放平台](https://platform.deepseek.com)

- 注册或登录DeepSeek账号
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/156c4342-d46e-4aa9-a9b5-ad81b2608651" />

- 点击“去充值”充入一定量的额度(推荐普通用户充值10元最低额度，可以使用较长时间)
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/b0222cdb-9b65-4baf-a761-af4c0f272575" />

- 点击“API keys”页面，并点击“创建API key”
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/31197a52-c257-4dd9-b89b-0cc7b458ce62" />

- 输入API key名称(名称任意)，并点击创建。复制屏幕上显示的 **sk-** 开头的文字(即API key)，并将其妥善保存。

### 2.2 配置 Deadliner AI API key

进入 Deadliner 设置，点击 Deadliner AI。进入后点击“启用Deadliner AI”从而开启Deadliner AI功能。

<img src="https://github.com/user-attachments/assets/ff27efe4-7eee-4d10-a8b7-2867b8750cc3" alt="Deadliner AI" width="25%">

点击模型接入点设置，并选择 API key 所对应的模型接入点。随后返回上一级，在“API Key”设置框中输入刚刚复制的API key，点击保存即可。

<img src="https://github.com/user-attachments/assets/26558a66-3bb5-476d-8bbc-a0a27973db2d" alt="Deadliner AI configure" width="25%">

<img src="https://github.com/user-attachments/assets/b1dac0b3-5bfa-4de7-b806-7ff41417bab0" alt="Deadliner AI API key" width="25%">

### 2.3 (可选)添加或管理 Deadliner AI 模型接入点

进入“模型接入点设置”，点击右上角的三个点图标，在弹出框中选择“添加模型”即可**添加任意模型接入点**：使用这个功能需要配置“显示名称”、“模型名称”(例如`deepseek-chat`)与接入点的 HTTP 请求 URL

进入“模型接入点设置”，点击右上角的三个点图标，在弹出框中选择“管理预设”即可**管理模型接入点**：在这里你可以编辑或删除预设预设

## 3. 使用 Deadliner AI

按上述内容配置好模型后，重启 Deadliner(需要清除 Deadliner 后台再打开)就可以看到 Deadliner AI 的图标出现在底部导航栏的最左侧了。点击图标，在输入框中输入需要提炼成任务的文本，Deadliner AI 就会自动帮你提炼成对应的 Deadliner 任务项。点击“添加任务”并按照正常操作流程保存即可。

<img src="https://github.com/user-attachments/assets/d0c62652-7d2c-4674-8e07-1516501cdc8e" width="25%">

<img src="https://github.com/user-attachments/assets/a1383755-bea6-43d0-b826-1b3f385b2e4f" width="25%">
