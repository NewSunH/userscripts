# Userscripts

个人维护的浏览器用户脚本。每个 `.user.js` 文件都是完整源码，无需构建。

## 知乎美化

[知乎美化](./Zhihu-Beautification.user.js) 支持宽屏显示、暗黑模式、图片高度限制和滚动时隐藏顶栏。

2026-12-20 从 [XIU2/UserScript 的 `8ef9d3e` 版本](https://github.com/XIU2/UserScript/blob/8ef9d3eb59974a9341ebf1b76a5f655ad266ec23/Zhihu-Beautification.user.js) 原样导入。原作者为 X.I.U，脚本版本为 `1.5.24`。[Greasy Fork 原版](https://greasyfork.org/zh-CN/scripts/412212) 另有两行自动更新地址。

### 在 Firefox 中试改

[Violentmonkey 用 `@name` 和 `@namespace` 共同识别脚本](https://violentmonkey.github.io/api/metadata-block/#name)。直接安装同名、同命名空间的文件会替换已装版本。单独安装自用版可以保留原版和它的设置。

1. 首次修改时，把仓库里脚本的 `@name` 改为 `知乎美化（自用）`，把 `@namespace` 改为 `local.userscripts`。保留原作者和许可，在脚本中注明修改内容和日期。
2. 运行 `node --check Zhihu-Beautification.user.js` 检查语法。在 Violentmonkey 里新建脚本，用文件全文替换默认模板并保存。
3. 停用原版，刷新知乎页面。后续修改时更新这份自用脚本即可。要切回原版，停用自用版、启用原版，再刷新页面。

## 许可证

本仓库采用 [GNU 通用公共许可证第 3 版（GPL-3.0）](./LICENSE)。原脚本保留原作者署名和许可声明。
