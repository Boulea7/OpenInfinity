# 参与 OpenInfinity 开发

[简体中文](README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

欢迎通过 [Issues](https://github.com/Boulea7/OpenInfinity/issues) 提交复现步骤、Chrome 版本、预期与实际结果。提出功能建议时，请说明希望解决的具体问题。请隐去截图中的个人网址、笔记和账号信息，不要上传备份或环境文件。

## 从哪里改

| 功能 | 源码入口 | 验证重点 |
| --- | --- | --- |
| 新标签页 | [React 入口](src/newtab/App.tsx)、[组件](src/newtab/components)、[Zustand 状态](src/newtab/stores) | 调整网格与主题，重新打开新标签页检查布局 |
| 添加网站 | [弹窗](src/popup/components/AddIconForm.tsx)、[快捷键](src/background/commands.ts) | 从普通网页添加图标，检查目标网址，另测拒绝授权的情况 |
| 权限与后台 | [清单](manifest.json)、[权限分组](src/shared/permissions.ts)、[服务工作线程](src/background/index.ts) | 检查可选权限与站点范围，说明新增权限由哪个操作触发 |
| 数据迁移 | [Dexie 数据库](src/newtab/services/database.ts)、[备份工具](src/newtab/utils/backup.ts) | 用测试数据导出，在空白测试配置中导入，对照图标、文件夹和笔记 |
| 界面翻译 | [简中](src/newtab/i18n/locales/zh.json)、[英文](src/newtab/i18n/locales/en.json)、[i18next 初始化](src/newtab/i18n/index.ts) | 保持翻译键和插值变量一致，切换语言检查面板与弹窗 |

## 开发与验收

在自己的 Fork 中新建分支，按 [README](README.md) 安装依赖。`npm run dev` 启动 Vite 开发模式。扩展入口由 [Vite 配置](vite.config.ts) 中的 CRXJS 插件和清单共同定义。涉及 Chrome API 的改动需要在加载后的扩展中验证。

```bash
npm run type-check
npm run lint
npm run build
```

[项目脚本](package.json)没有独立的测试命令。构建后在 Chrome 测试配置中加载 `dist/`，若已加载则在 `chrome://extensions` 重新加载该扩展，再新建标签页。按上表复验涉及的功能。导入操作会清空已有数据，请勿在日常配置中试验。

提交 PR 时说明改动目的、验证步骤和结果，注明未测项。界面变更可附脱敏截图。修改 README 时请同步五种语言的安装步骤、限制与导航。
