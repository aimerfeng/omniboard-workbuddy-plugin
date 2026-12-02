# OmniBoard for WorkBuddy

留在 WorkBuddy 里，让它调用 [OmniBoard](https://omniboard.tv) 生成图片和视频，结果直接落到你的 OmniBoard 画布，再回到画布继续创作。

## 安装

在 WorkBuddy 里依次运行：

```text
/plugin marketplace add aimerfeng/omniboard-workbuddy-plugin
/plugin install omniboard@omniboard
/reload-plugins
```

第一次使用时浏览器会打开 OmniBoard 授权页，登录后点一次「允许」。之后直接说：

> 用 OmniBoard 生成一张雨夜街道的图，16:9

## 能做什么

- 生成图片、生成视频（文生、图生、首尾帧、参考图），出视频前先报价并等你确认。
- 在对话里显示结果卡片：生成进度、图片预览、「打开画布」。卡片在 WorkBuddy 的图形界面里显示，终端里显示为文字。
- 读画布、往画布放文本、从链接导入素材、搜索素材、存进素材库。
- 列出和新建项目；不指定项目时内容放进「Agent 创作」项目。

## 账号与计费

- 需要有效的 OmniBoard 会员；生成按你的 Omnis 计费。
- 插件不保存任何密钥。授权会创建一把名为 `MCP · <客户端名>` 的 AccessKey，
  可以在 <https://omniboard.tv/developer/access-keys> 设置额度或撤销。
- 目前只能访问个人空间的项目。

## 结构

```text
.codebuddy-plugin/marketplace.json     # 市场清单
omniboard/
├── .codebuddy-plugin/plugin.json      # 插件清单
├── mcp.json                           # 远程 MCP：https://omniboard.tv/api/mcp（OAuth）
└── skills/omniboard-canvas/SKILL.md   # 教 Agent 怎么用这些工具
```

本地调试：`codebuddy --plugin-dir ./omniboard`，校验：`codebuddy plugin validate`。

本仓库由 OmniBoard 主仓库的 `workbuddy-plugin/` 目录同步而来；改动后记得提升 `plugin.json` 里的 `version`，否则已安装的用户收不到更新。
