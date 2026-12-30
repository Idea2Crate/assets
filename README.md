# Idea2Crate 资源

[English](README.en.md) · [浏览配图](https://idea2crate.github.io/assets/) · [下载识字模型](https://github.com/Idea2Crate/assets/releases)

## 文档配图

GitHub Pages 直接发布 `main` 的 `docs/` 目录。两个产品的 README、Wiki 和网页都使用同一个公开地址，例如 [贴图对照图](https://idea2crate.github.io/assets/snip2pin/v1/compare.webp)。

- 按项目和配图版本存放文件。配图版本与应用版本独立。更新同一场景时新增版本目录，只放改动的图片，保留旧文件和地址。
- 使用演示和虚构数据。静态图足以说明的场景不做动图。保留文字步骤、替代文字和原图链接。
- 推送后检查图片能否在无登录状态下打开，核对下载内容后再引用。配图部署无需产品构建权限。

## 离线识字

模型和字典仅作为本仓库的 [Release 附件](https://github.com/Idea2Crate/assets/releases)分发。一次发布包含检测模型、识别模型、字典和第三方许可。每次更新都创建新标签，保留旧附件。

Snip2Pin 的[模型清单](https://github.com/Idea2Crate/Snip2Pin/blob/main/assets/ocr-model.toml)固定来源、版本、大小和 SHA-256。核对新附件后再更新清单。应用和网页构建会把校验过的模型装入包内。

文档配图遵循[原项目的 MIT 许可](LICENSE)。模型许可和转换来源见对应的发布说明与附件。
