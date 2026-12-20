# Userscripts

个人维护的知乎用户脚本，fork 自 X.I.U 的 [XIU2/UserScript](https://github.com/XIU2/UserScript/tree/8ef9d3eb59974a9341ebf1b76a5f655ad266ec23)，沿用 [GPL-3.0](./LICENSE) 许可证。

| 脚本 | 安装与更新 | 上游版本 |
| --- | --- | --- |
| [知乎美化](./Zhihu-Beautification.user.js) | [安装知乎美化](https://raw.githubusercontent.com/NewSunH/userscripts/main/Zhihu-Beautification.user.js) | 1.5.24 |
| [知乎增强](./Zhihu-Enhanced.user.js) | [安装知乎增强](https://raw.githubusercontent.com/NewSunH/userscripts/main/Zhihu-Enhanced.user.js) | 2.3.32 |

知乎美化的正文栏默认占浏览器窗口宽度的 **60%**。可在脚本菜单的「宽屏显示」中调整比例，窗口变窄时正文会为导航和页边距留出空间。首次从像素版升级时，旧的固定宽度不会覆盖新比例。

知乎美化默认隐藏右下角的看山（Hi）浮窗和左侧导航栏。在 Violentmonkey 的「知乎美化」菜单里，点击「显示右下角看山（Hi）浮窗」或「显示左侧导航栏」可分别开关，当前页面立即生效。隐藏左侧导航栏后，主栏会居中。

知乎增强支持点击正文两侧的空白区域。左键收起当前回答及其评论，右键回到顶部。多条回答同时展开时，优先收起与点击位置同一高度的回答。两个快捷操作可以在「知乎增强」菜单中分别关闭。

## 从原版切换

两个脚本沿用原版的 `@name` 和 `@namespace`。在安装了 Violentmonkey 的浏览器中，分别打开上面的安装链接，确认更新后刷新知乎。无需先卸载原版，已有脚本设置会保留。如果管理器提示新建脚本，请先核对旧版的名称和命名空间，避免同时运行两份。

安装后，脚本管理器会根据自动更新设置从本仓库的 `main` 分支检查新版本。手动更新也可以使用上面的链接。
