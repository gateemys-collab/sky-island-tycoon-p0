# 第三方工具、依赖、Skills 与美术素材许可证清单

本项目（《天空岛主》Sky Island Tycoon P0）严格选用可商用的免费开源技术栈，未接入任何付费 API。

## 1. 运行时与构建依赖（NPM）

| 包名 | 版本范围 | 许可证 | 用途 | 商用兼容性 |
|---|---|---|---|---|
| [pixi.js](https://github.com/pixijs/pixijs) | ^8.10.2 | **MIT** | 高性能 2D WebGL / WebGPU / Canvas 渲染引擎（天空场景、云海、浮岛、粒子与能量流） | 允许商用，需保留版权声明 |
| [typescript](https://github.com/microsoft/TypeScript) | ^5.8.2 | **Apache-2.0** | 强类型工程开发（经济引擎、事件系统与 UI 解耦） | 允许商用（仅开发构建期） |
| [vite](https://github.com/vitejs/vite) | ^6.2.3 | **MIT** | 本地开发与 H5 独立静态产物打包 | 允许商用（仅开发构建期） |
| [tsx](https://github.com/privatenumber/tsx) | ^4.19.3 | **MIT** | 运行无头经济模型模拟验证脚本（`npm run sim`） | 允许商用（仅开发测试期） |

## 2. 开发期审计并引入的 Agent Skills

全部外部 Skill 已按固定 Commit SHA 审核安全性与许可证后纳入仓库 `.agents/skills/`，并保留原仓库许可证文件及 `.agents/skills/skills-lock.json` 溯源记录（不打入游戏运行包）：

| Skill 名称 | 上游仓库 | 锁定 Commit | 许可证 | 用途 |
|---|---|---|---|---|
| `pixijs-rendering` | `gamedev-skills/awesome-gamedev-agent-skills` | `c6ca6c41c839b68319ffc08430b99ab768debc32` | **Apache-2.0** | PixiJS v8 异步初始化、资源加载、场景层与交互规范 |
| `game-ui-ux` | `gamedev-skills/awesome-gamedev-agent-skills` | `c6ca6c41c839b68319ffc08430b99ab768debc32` | **Apache-2.0** | 手机端安全区、事件驱动 HUD 与无障碍对比度规范 |
| `game-feel` | `gamedev-skills/awesome-gamedev-agent-skills` | `c6ca6c41c839b68319ffc08430b99ab768debc32` | **Apache-2.0** | 克制高效的召唤弹跳、粒子反馈与动效节奏 |

复用仓库原有 Skills：`frontend-design`（Anthropic, Apache-2.0）、`webapp-testing`（Anthropic, Apache-2.0）。

## 3. 美术与音频资产说明

| 资产 | 来源与状态 | 许可证 / 权属 | 说明 |
|---|---|---|---|
| `public/assets/islands/observatory-ref.png` | 用户本轮提供的参考浮岛原图 `IMG_9795.jpeg`（经本地 Pillow 程序去背与去紫边处理） | 项目方自有参考素材 | 作为「星光观测台」视觉基准单图实装 |
| 其余 5 种产业及「天空之冠」占位图 | 本项目 `src/assets/islandAssets.ts` 运行时 Canvas 程序化绘制 | 项目自有代码 | 明确标注「临时占位 / 远景占位」，待正式单图按 `manifest.json` 替换 |
| 晶体音效 | `src/engine/audio.ts` Web Audio API 实时合成 | 项目自有代码（零外部音频素材） | 无第三方版权依赖 |
