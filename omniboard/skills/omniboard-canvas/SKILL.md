---
name: omniboard-canvas
description: 通过 OmniBoard 的 MCP 工具生成图片和视频，并读写 OmniBoard 画布。当用户要出图、出视频、继续某个 OmniBoard 项目、往画布加文案/素材，或要把生成结果放回 OmniBoard 画布时使用。
---

# OmniBoard 画布创作

OmniBoard 的 MCP 服务器 `omniboard` 随本插件自动启用。第一次调用时浏览器会打开 OmniBoard
授权页，用户登录并点「允许」一次即可；授权会为这个 Agent 创建一把 AccessKey，用户可随时在
OmniBoard「CLI 与 AccessKey」页设置额度或撤销。不要向用户索要或自行保存任何密钥。

## 开始

1. 先调用 `omniboard_status` 确认连接可用，并告诉用户当前账号与剩余额度。
2. 用户给了 `project_id` 就继续那个项目，先 `read_canvas` 看画布上已有什么；
   没给就 `list_projects` 列出最近项目让用户选，或 `create_project` 新建。
   不传 `project_id` 时内容会落进用户的「Agent 创作」项目。

## 生成

- 出图：`generate_image`。可用 `find_assets` 找已有角色/商品图，或 `import_media`
  导入公网 HTTPS 链接，作为参考图。
- 出视频：`generate_video`。视频很贵，**必须先 `estimate_cost`，把数字告诉用户并得到同意后再生成**。
  大批量出图同样先估价。
- 不确定模型或尺寸时先 `list_models`；不传 `model` 用默认模型。
- 生成会立即返回 job id，同时带回 `project_id`、`canvas_id`、`canvas_url`。用 `get_generation_result`
  （带回这两个 id）轮询：图片约 15–60 秒，视频要几分钟。状态没到 `succeeded` 之前，不要说成品已经好了；
  `failed` 不会自己恢复，告诉用户并询问是否重试。
- 成功后把 `canvas_url` 给用户，让用户回到画布继续编辑。
- 在 WorkBuddy 的图形界面里，`generate_image`、`generate_video`、`get_generation_result` 的结果会显示成一张卡片
  （进度、图片预览、「打开画布」）。卡片已经显示的链接不用逐条重复，用一两句话说明结果即可；
  终端里没有卡片，照常给出 `canvas_url`。

## 画布与素材

- `add_text_to_canvas`：把脚本、分镜表、提示词笔记放到画布上。
- `save_to_library`：把满意的成品存进素材库，方便以后复用（免费）。

## 规则

- 图片和视频按用户的 Omnis 计费；任何超出用户明确要求的批量生成都先问。
- 工具报错时原样转述错误原因（如会员、额度不足），不要重复盲目重试。
- 当前连接器只能访问用户的个人空间，看不到组织项目。
