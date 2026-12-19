<div align="center">

<img src="icons/icon128.png" alt="OpenInfinity" width="96" />

# OpenInfinity

[简体中文](README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

</div>

OpenInfinity 是一款 Chrome 新标签页扩展，为习惯 Infinity New Tab Pro 的用户提供另一种选择。把常用网站拖进文件夹，用自定义搜索引擎查资料，随手记下待办和 Markdown 笔记。

## 从源码安装

准备好 `Node.js` 和 npm。

```bash
git clone https://github.com/Boulea7/OpenInfinity.git
cd OpenInfinity
npm ci
npm run build
```

1. 打开 `chrome://extensions`，开启**开发者模式**，点击**加载已解压的扩展程序**，选择构建生成的 `dist/`。
2. 新建标签页，点击 ∞ 打开面板。界面默认使用简体中文，可在**设置 → 通用设置 → 语言**切换到英文。
3. 打开普通 HTTP 或 HTTPS 网页，点击工具栏里的 OpenInfinity，按提示授予读取标签页的权限。确认标题，选择文字、网站图标或本地图片，添加后再开一个新标签页，检查图标能否打开原网页。

也可试用 `Ctrl+Shift+A`（macOS 上为 `Command+Shift+A`）。如有冲突，在 `chrome://extensions/shortcuts` 检查实际绑定。

<details>
<summary>布局示意</summary>

```text
┌────────────────────────────────────────────────────────┐
│                      ∞     搜索 …                      │
│                                                        │
│  [GitHub]    [Gmail]    [YouTube]    [Notion]    [+]   │
│                                                        │
│        待办    笔记    书签    历史记录    设置        │
└────────────────────────────────────────────────────────┘
```

</details>

## 布置新标签页

| 想做什么 | 从哪里开始 |
| --- | --- |
| 整理网站 | 从预设网站中添加图标，拖动排序，再调整网格列数和间距。 |
| 搜索与查阅 | 切换 Google、百度、Bing 或 DuckDuckGo，按需访问书签和历史记录。 |
| 个性化 | 切换明暗主题、时钟样式和本地壁纸。在线图片源包括 Unsplash、Pexels 和 Wallhaven。 |
| 查看天气 | 可选 Open-Meteo、和风天气或 OpenWeatherMap。 |

## 数据与权限

[Manifest V3 清单](manifest.json)要求 `storage` 和 `alarms`，标签页、书签、历史记录、扩展管理及列出的站点权限均为可选。搜索词会发送给所选搜索引擎，在线壁纸、网站图标和天气也可能向第三方发起请求。部分服务需按 [.env.example](.env.example) 配置。客户端打包的 `VITE_*` 值可以被读取，切勿放入私钥或发布含敏感配置的构建。

图标、笔记和设置等数据分布在 IndexedDB、localStorage 和 Chrome 扩展存储中。云同步仍在开发中。更换浏览器配置文件前，请到**设置 → 备份**导出 JSON 并妥善保管。**导入会覆盖现有数据**，请先另存当前备份。

## 参与项目

开发入口和验证步骤见[贡献指南](CONTRIBUTING.md)。欢迎[报告问题](https://github.com/Boulea7/OpenInfinity/issues)、[讨论建议](https://github.com/Boulea7/OpenInfinity/issues/new)或[给项目加星](https://github.com/Boulea7/OpenInfinity/stargazers)。

代码采用 [MIT 许可证](LICENSE)。文档采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。
