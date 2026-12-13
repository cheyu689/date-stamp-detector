# 发布到 GitHub Pages

以下步骤供以后将本工具发布到 GitHub Pages 时使用。请在 GitHub 上创建一个专用仓库，并将本目录中的 `index.html`、`README.md`、`LICENSE` 和 `PUBLISH.md` 放入该仓库；本目录不需要放进站点仓库。

1. 在 GitHub 创建新仓库，例如 `date-stamp-detector`。
2. 将本目录的文件复制到新仓库的根目录。确认 `index.html` 位于仓库根目录。
3. 在仓库页面打开 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. 选择发布分支（通常为 `main`）和目录 `/ (root)`，然后保存。
6. 等待 GitHub Pages 完成部署，再从 Pages 设置页打开显示的站点地址检查页面。
   发布完成后网址形如 https://cheyu689.github.io/date-stamp-detector/。
7. 以后更新工具时，修改仓库中的 `index.html`，提交并推送到所选发布分支；部署完成后验证线上页面。

Pages 的菜单名称和部署等待时间可能随 GitHub 界面调整。独立仓库根目录发布时，`PUBLISH.md` 可保留在仓库中作为说明。
