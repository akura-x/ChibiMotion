# 🪢 ChibiMotion v0.8.2 Beta

**Windows 10 / 11 (64-bit) · 免费测试版 · 闭源发行**

从 v0.6.0 到 v0.8.2，这次更新带来了全新的绳索物理、角色表情和自主返回玩法。

## ✨ 新增功能

- **自由绳索模式**：角色随鼠标牵引摆荡，绳索支持松弛、拉紧、弹性和惯性。
- **三种绳索布局**：单绳单人、独立双绳双人、单绳双人串联。原有普通鼠标跟随及双人自由摆放仍然保留。
- **单绳串联**：两个角色沿同一条绳索依次连接，不与独立双绳同时启用。西涅克斯在串联中仅可位于下方，并保留特殊尾巴。
- **自主走回**：开启后，连续绕圈达到脱离条件即可甩出角色；双人同时脱离，随后通过轻微摇摆及弹跳追赶鼠标并重新挂接。
- **烟雾瞬移**：追赶超时或距离过远时，使用六帧像素烟雾特效重置角色。
- **动态表情**：持续剧烈甩动可触发预设表情及对应的汗滴、泪珠等情绪挂件，整组同步出现和消失（视内置角色配置而定）。
- **物理参数可调**：绳长、重力、弹性、阻尼、返回速度及脱离条件等。
- **渲染优化**：改善绳索模式频繁调整透明窗口所引起的闪烁问题。

## 🔒 公开版权限

仅支持选择内置角色、切换模式、调整整体布局及开放的运动参数。**不支持**添加、删除或导入角色、替换素材、修改头身或绳索锚点、编辑表情与挂件。私人开发工具与自有源码不包含在公开发行包中。

## 📥 下载与使用

1. 在 [Releases](https://github.com/akura-x/ChibiMotion/releases) 下载已发布的 `ChibiMotion_v0.8.2_Windows.zip`。
2. 完整解压，退出正在运行的旧版本。
3. 双击 `ChibiMotion.exe`，阅读并确认启动前使用声明。
4. 通过托盘或设置窗口切换玩法、调整运动参数。

无需另行安装 Python。当前版本为 Beta，可能存在性能或兼容性问题。请通过本仓库下载，不要关闭 Windows 安全防护。

## 📄 使用与版权声明

免费提供的非官方独立作品。第三方角色权利归各自权利人；作者对自有代码的权利声明不替代第三方许可证和素材分发授权。公开分发须满足适用的 Qt/PySide6 等组件许可义务。软件按现状提供，免责范围受适用法律限制。

## 💬 联系与反馈

- 制作者：リベール
- X：[ @arendellex1](https://x.com/arendellex1)
- Bilibili：锦瑟君
- [GitHub Issues](https://github.com/akura-x/ChibiMotion/issues)

---

## English summary

**ChibiMotion v0.8.2 Beta — Rope Physics & Walk-back Update**

- Free-rope physics with slack, tension, elasticity and inertia.
- Single-character rope, independent dual ropes, and two-character chained rope modes.
- Optional synchronized detachment after continuous spinning, followed by wobbling walk-back and reattachment.
- Six-frame pixel smoke teleport when pursuit fails.
- Preset expressions and animated emotion accessories triggered by sustained vigorous motion.
- Adjustable rope and movement settings, plus rendering improvements to reduce flickering.
- Closed-source binary distribution: no custom character imports, image replacement, anchor editing, or expression/accessory editing.

Download the published Windows ZIP from Releases, extract it, and run ChibiMotion.exe. Windows 10/11 x64; Python installation is not required. Free unofficial beta; third-party rights and license obligations apply.
