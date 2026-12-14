# BrandKit · 品牌视觉工作台

配色、色值转换、对比度检测与品牌色卡导出。

Palette generation, color conversion, contrast checks and swatch export.

**v0.1.0 · MIT · Local-first**

## 快速开始 / Quick start

下载源码后双击 `index.html`，使用现代浏览器打开。无需安装依赖、注册或联网。可点击 English / 中文切换界面。

Download the repository and open `index.html` in a modern browser. No installation, account or network connection required. Toggle English / 中文 in the header.

## 功能 / Features

- 四种配色方案：同色系、邻近色、互补色、三角色 / Four palette harmonies.
- HEX、RGB、近似 CMYK / HEX, RGB and approximate CMYK.
- WCAG 文字对比度检查 / WCAG text contrast check.
- JSON 导入导出、SVG 色卡、CSS 变量、本机保存 / JSON import/export, SVG swatches, CSS variables and local storage.

限制 / Limits: CMYK is not ICC-managed; local storage may be unavailable under some file:// browser policies. JSON is the portable fallback. / CMYK 为近似值，本地存储取决于浏览器策略，可用 JSON 备份。

## 隐私 / Privacy

所有输入均在浏览器内处理，不发送到服务器。 / Inputs are processed in the browser; no data is sent to a server.

## 贡献 / Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). MIT license, see [LICENSE](LICENSE).
