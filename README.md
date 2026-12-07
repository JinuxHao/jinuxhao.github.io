# Jinux Hao 个人主页

网站地址为 <https://jinuxhao.github.io/>，使用 GitHub Pages 的 Cayman 主题。

## 修改主页外观

编辑 [_config.yml](_config.yml) 调整外观，每项设置旁都有中文注释。编辑 [index.md](index.md) 更新主页正文。

| 想修改的内容 | 怎么改 |
| --- | --- |
| 横幅图片 | 把图片放到 `assets/`，例如 `assets/banner.jpg`，再把 `banner_image` 改为 `/assets/banner.jpg`。留空可恢复 Cayman 的默认渐变。 |
| 横幅取景与亮度 | 修改 `banner_position` 选择裁切位置。修改 `banner_overlay` 调整遮罩，数值越大，背景越暗。 |
| 头像 | 把照片放到 `assets/`，启用 `avatar_image` 并填写图片路径。建议用方形照片，页面会裁成圆形。 |
| 正文字体和大小 | 修改 `body_font_family` 和 `body_font_size`。例如 `1.125rem` 在浏览器默认设置下约为 18 px。用 `body_line_height` 调整行距。 |
| 正文、标题和链接颜色 | 分别修改 `body_text_color`、`body_heading_color` 和 `body_link_color`。十六进制颜色要加引号。 |

也可以在 GitHub 仓库中打开 `assets/`，选 **Add file → Upload files** 上传图片。文件名的大小写要和配置中一致。

## 发布

在仓库的 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**，将发布源设为 **`main` / `/(root)`** 后保存。之后推送到 `main`，GitHub Pages 会自动构建和发布。

[GitHub Pages 发布源配置说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-from-a-branch)
