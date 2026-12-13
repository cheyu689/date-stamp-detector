# 日期戳识别小工具

一个纯前端、零依赖的扫描照片日期戳定位工具。它按像素颜色筛选橙色或红色区域，在原图上画出候选框，并列出候选区域的原图坐标和启发式置信度，供人确认。

> A tiny, dependency-free browser tool that finds orange/red printed date stamps
> on scanned photos by pixel color and draws candidate boxes. No upload, no model, no request.

## 本地打开

1. 下载或复制本目录中的 `index.html`。
2. 用现代浏览器直接双击打开，或将文件拖进浏览器。
3. 拖入扫描照片，或点“选择图片”。原图和候选框会显示在页面上。
4. 查看候选框及其坐标、置信度；如需重新运行，点“重新识别”。

页面不上传图片、不调用模型、不发送网络请求。处理在浏览器本地完成。

## 相关

- 想把日期戳真正修掉（不只是定位）→ https://dateerase.com/remove-time-stamp-from-photo
- 原理与操作说明 → https://dateerase.com/how-to-remove-date-stamp-from-photo

## 局限

- 只做日期戳区域识别定位，不修补图像，也不识别日期文字。
- 仅面向橙色或红色印刷日期戳；不处理手写日期、白色日期或 EXIF 日期信息。
- 颜色阈值和候选分组是启发式规则。光照、褪色、压缩、背景中相近颜色或很小的日期戳可能造成漏检或误报。
- 置信度用于候选排序参考，不是统计校准的准确率。
- 超过 4000 万像素的图片需先缩小，以避免浏览器占用过多内存。

## 文件

- `index.html`：独立运行的工具页面。
- `LICENSE`：MIT 许可证。
- `PUBLISH.md`：将页面发布到 GitHub Pages 的后续步骤。
