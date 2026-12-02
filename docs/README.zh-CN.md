# Ace Data Cloud 的 ComfyUI Face Transform 节点

> **权限范围（2026-12-02）：** 线上 Ace 服务目录将 Face Transformation 标为 `private=true`。本指南仅维护已有权限的工作流，不承诺新账户开通或公开服务上线。Registry 包 Active 不代表应用有服务权限。

按动作填写图像字段，执行人脸分析或转换，查看返回结果，或加载已完成的图片URL。独立节点包调用云API，无需本地模型或显卡；收费前确认自己的权限、余额和当前价格。

[English guide](../README.md)


## 当前版本与安装来源

本源码版本为 **0.1.4**，包含 Face Transform 产品图。安装前请在 [GitHub Releases](https://github.com/AceDataCloud/FaceTransformComfyUI/releases) 核对对应作者 ZIP。2026-12-02 的 Registry 默认 **0.1.2** 仍为 Flagged，**0.1.0** 为 Active；作者 ZIP 不代表 Registry 已批准新版。不要用默认 nightly 代替已核 stable。

从 GitHub ZIP 安装：停止 ComfyUI，先备份已有同名节点目录，把 ZIP 内文件解压到 `ComfyUI/custom_nodes/face-transform/`（不要多嵌套一层目录），在该目录运行 `python -m pip install -r requirements.txt`，然后重启并刷新。API Token 仍只配在实际启动进程环境中。GitHub ZIP 安装与 Registry/Manager 正式稳定版安装是不同路径。

Registry ID 为 `face-transform`，发布者为 `acedatacloud`，包内使用 [Face Transform 产品图](../assets/logo-400.png)。

## 官方安装

打开官方 [Face Transform Registry页面](https://registry.comfy.org/nodes/face-transform)，或在 **Manager → Custom Nodes Manager** 搜索 **Face Transform**；核对下述Ace发布者/源码，找不到时再搜 **Ace Data Cloud**。选择 **Face Transform**，核对发布者 **acedatacloud** 和源码仓库 [`AceDataCloud/FaceTransformComfyUI`](https://github.com/AceDataCloud/FaceTransformComfyUI)，再点击 **Install**。在 **Select Version** 版本对话框明确选择已批准的 Registry 稳定版 **0.1.0**；普通对话框可能默认高亮 **nightly**，本教程不要直接接受该选项。保留依赖自动安装。出现 **Restart Required** 后重启 ComfyUI，并刷新浏览器。Registry ID 为 `face-transform`。

这条 Registry 稳定版安装路径已于 **2026-10-16 在原版 Linux CPU ComfyUI 0.41.0** 验证；该次安装验收没有提交生成或聊天请求。更新的宿主版本及每个收费动作仍需分别验证，模型可用性与价格以当前服务规则为准。

![真实Manager品牌搜索列表](images/manager-discovery.png)

![真实Manager重启后启用回读](images/manager-installed.png)

以上为 **2026-10-16 Linux ComfyUI0.41.0** 原图，不是新服务词实拍或收费请求；见[来源与限制](screenshot-sources.json)。

## 获取 API Key

### 复制或创建自己的 API Token

在**通用应用**卡片上，若尚无 Key，先选择**创建 API Key**；然后点击 **API KEY** 旁的复制按钮，或用**管理密钥 → 创建**单独命名为`ComfyUI`。先核权限、有效期/允许API、Credits余额与当前价格。

![Ace应用页：复制Token或管理Key](images/get-api-key-en.png)

![Ace创建Key对话框](images/create-api-key-en.png)

以上是 **2026-10-08** SunoDify中的真实脱敏原图，第二图的示例名`Dify tutorial`在此改为`ComfyUI`，本次未创建Key。Token只配置在**实际启动ComfyUI的进程环境**`ACEDATACLOUD_API_KEY`中并重启；节点没有图示的Key输入框，不要填到prompt/JSON/工作流/截图。另一个终端的export不能配置已运行的Desktop进程。

1. 登录 [Ace Data Cloud → 应用](https://platform.acedata.cloud/console/applications?utm_source=comfyui&utm_medium=referral&utm_campaign=evergreen&utm_content=facetransformcomfyui_readme_zh_cn_api_key)。页面会自动准备好**通用应用**卡片。
2. 确认账号有权使用本节点的服务；单服务应用的 Key 只限该服务。若**通用应用**卡片尚无 Key，先选择**创建 API Key**，然后点击 **API KEY** 旁的复制按钮。需要独立 Key 时，选择**管理密钥 → 创建**，命名为 `ComfyUI`。
3. 只复制 Token 字符串，不加 `Bearer ` 或引号。平台管理 Token 不能代替节点调用 API 的 Key。若启用**允许的 API**限制，需同时包含工作流用到的提交和任务查询路径；付费操作前先核对当前价格。通用应用余额不足时，点击该卡片上的**充值**。



终端启动时在同一私有终端配置Token再启动：

```bash
export ACEDATACLOUD_API_KEY='在此粘贴自己的Token'
python main.py --cpu
```

在**实际 ComfyUI 进程环境**中设置 `ACEDATACLOUD_API_KEY`（也接受 `ACEDATACLOUD_API_TOKEN`），不要写进工作流或仓库。每个 Dify 工具对应一个节点；model/action 选择器覆盖 Dify YAML 的固定选项，其他字段有具名输入框，留空则省略。数组/对象字段在输入框填 JSON 字符串；高级参数也可放进 `parameters_json` JSON 对象，非空具名字段优先。选 `(from JSON/default)` 则使用 JSON 或 API 默认值。本服务按实际同步结果说明使用，不提供通用任务轮询。完整字段和 model 列表见[英文主文档](../README.md)。

## 首次使用与同步结果

导入[01-configure-and-run.json](../examples/01-configure-and-run.json)。关键点分析选择`keypoints`，填写`image_url`（或`parameters_json`填`{"image_url":"https://你的域名/有权使用的图片.png"}`），使用真实有权限的公开HTTPS图片，核对该动作现价后只运行一次。示例`{}`本身不完整。

本包**没有任务查询接口/节点**。分析、美颜、年龄/性别、卡通、活体动作查看同步`result_json`或已完成图片URL；需要时接Load Image。换脸`swap`接口可接受异步模式，但本包没有pending swap查询通路；拿到任务ID不等于图片已完成，也不要重发生成轮询，需查控制台/该服务任务界面。

详见[隐私说明](PRIVACY.md)。


## 排错

| 现象 | 处理 |
| --- | --- |
| 缺Key/401 | 配实际启动进程的API Token并重启；管理Token不能替代API Key |
| 403 | 读具体权限/有效期/允许路径或内容限制原因，不盲目重发 |
| 429 | 等限流恢复，保留已接受任务ID，不重复付费提交 |
| JSON/模型/字段无效 | 按工具字段修正，示例`{}`/URL只是占位 |
| 超时/5xx | 再付费提交前查控制台请求/Trace记录 |
| 结果或媒体异常 | 按本服务同步/异步说明检查；pending不冒充成品 |

运行收费聊天/搜索/转换前关闭自动队列，按当前价格与权限明确运行一次；请求超时先查记录，不自动重复提交。
