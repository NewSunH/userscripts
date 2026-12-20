# Userscripts

知乎美化和知乎增强由 [NewSunH](https://github.com/NewSunH) 独立维护。两个脚本均 fork 自 X.I.U 的 [XIU2/UserScript](https://github.com/XIU2/UserScript/tree/8ef9d3eb59974a9341ebf1b76a5f655ad266ec23)，沿用 [GPL-3.0](./LICENSE) 许可证。后续版本由本仓库发布。

| 脚本 | 首次安装 | 源版本 |
| --- | --- | --- |
| [知乎美化](./Zhihu-Beautification.user.js) | [安装知乎美化](https://raw.githubusercontent.com/NewSunH/userscripts/main/Zhihu-Beautification.user.js) | 1.5.24 |
| [知乎增强](./Zhihu-Enhanced.user.js) | [安装知乎增强](https://raw.githubusercontent.com/NewSunH/userscripts/main/Zhihu-Enhanced.user.js) | 2.3.32 |

## 安装与更新

从知乎美化 1.5.28 和知乎增强 2.3.32.3 起，两个脚本的 `@author` 和 `@namespace` 均为 `NewSunH`，脚本名称和更新地址保持不变。

- 如果**已安装本仓库的旧版**，请在 Violentmonkey 管理面板对原有条目点「检查更新」，或等待自动更新。这样可以保留原有设置。命名空间变更后，直接打开安装链接可能会新建一份脚本。
- 如果**已安装 X.I.U 的原版**，请先停用原版，再通过上表安装本仓库的版本，避免两份脚本同时运行。

脚本管理器会根据自动更新设置从本仓库的 `main` 分支检查新版本。

## 使用

知乎美化的正文栏默认占浏览器窗口宽度的 **60%**。可在脚本菜单的「宽屏显示」中调整比例，窗口变窄时正文会为导航和页边距留出空间。首次从像素版升级时，旧的固定宽度不会覆盖新比例。

知乎美化默认隐藏右下角的看山（Hi）浮窗和左侧导航栏。在 Violentmonkey 的「知乎美化」菜单里，点击「显示右下角看山（Hi）浮窗」或「显示左侧导航栏」可分别开关，当前页面立即生效。隐藏左侧导航栏后，主栏会居中。

知乎增强支持点击正文两侧的空白区域。左键收起当前回答及其评论，右键回到顶部。多条回答同时展开时，优先收起与点击位置同一高度的回答。两个快捷操作可以在「知乎增强」菜单中分别关闭。
