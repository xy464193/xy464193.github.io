# xy464193.github.io · 应用主页与隐私政策站点

用于 `xy464193/xy464193.github.io` 仓库根目录的纯静态多应用站点（无 JS、无 Cookie、无外部字体或统计脚本），所有上架应用统一采用 `/<app>/` 二级目录结构。

## 目录结构

- `index.html`：应用总入口主页（汇总 Clavier、Margeon、Saisel、Livron 等已上架/待上架应用）
- `assets/site.css`：全站统一样式表
- `.nojekyll`：禁用默认 Jekyll 处理
- `clavier/`：Clavier（讯输入法）独立二级目录
  - `clavier/index.html`：产品简介与开源语料致谢
  - `clavier/privacy/zh-CN/index.html`：中文隐私政策
  - `clavier/privacy/en-US/index.html`：英文隐私政策
- `margeon/`：Margeon（页边）独立二级目录
  - `margeon/index.html`：产品简介与功能说明
  - `margeon/privacy/zh-CN/index.html`：中文隐私政策
  - `margeon/privacy/en-US/index.html`：英文隐私政策
  - `margeon/support/index.html`：技术支持与常见问题
- `saisel/`：Saisel（素期）独立二级目录
  - `saisel/index.html`：产品简介与功能说明
  - `saisel/privacy/zh-CN/index.html`：简体中文隐私政策
  - `saisel/privacy/zh-TW/index.html`：繁体中文隐私政策
  - `saisel/privacy/en-US/index.html`：英文隐私政策
  - `saisel/privacy/ja-JP/index.html`：日文隐私政策
  - `saisel/support/index.html`：技术支持与常见问题
- `livron/`：Livron（素簿）独立二级目录
  - `livron/index.html`：产品简介与功能说明
  - `livron/privacy/zh-CN/index.html`：简体中文隐私政策
  - `livron/privacy/zh-TW/index.html`：繁体中文隐私政策
  - `livron/privacy/en-US/index.html`：英文隐私政策
  - `livron/support/index.html`：技术支持与常见问题
- `privacy/`：历史旧路径兼容跳转页（自动跳转至 `/clavier/privacy/...`，避免旧版安装包访问 404）

## 公开地址约定

所有新上架应用均遵循 `https://xy464193.github.io/<app>/privacy/<lang>/`：

- 总主页：`https://xy464193.github.io/`
- Clavier 主页：`https://xy464193.github.io/clavier/`
- Clavier 隐私政策（中文）：`https://xy464193.github.io/clavier/privacy/zh-CN/`
- Clavier 隐私政策（英文）：`https://xy464193.github.io/clavier/privacy/en-US/`
- Margeon 主页：`https://xy464193.github.io/margeon/`
- Margeon 隐私政策（中文）：`https://xy464193.github.io/margeon/privacy/zh-CN/`
- Margeon 隐私政策（英文）：`https://xy464193.github.io/margeon/privacy/en-US/`
- Margeon 技术支持：`https://xy464193.github.io/margeon/support/`
- Saisel 主页：`https://xy464193.github.io/saisel/`
- Saisel 隐私政策（简体中文）：`https://xy464193.github.io/saisel/privacy/zh-CN/`
- Saisel 隐私政策（繁体中文）：`https://xy464193.github.io/saisel/privacy/zh-TW/`
- Saisel 隐私政策（英文）：`https://xy464193.github.io/saisel/privacy/en-US/`
- Saisel 隐私政策（日文）：`https://xy464193.github.io/saisel/privacy/ja-JP/`
- Saisel 技术支持：`https://xy464193.github.io/saisel/support/`
- Livron 主页：`https://xy464193.github.io/livron/`
- Livron 隐私政策（简体中文）：`https://xy464193.github.io/livron/privacy/zh-CN/`
- Livron 隐私政策（繁体中文）：`https://xy464193.github.io/livron/privacy/zh-TW/`
- Livron 隐私政策（英文）：`https://xy464193.github.io/livron/privacy/en-US/`
- Livron 技术支持：`https://xy464193.github.io/livron/support/`

## 部署方式

在 GitHub 仓库 **Settings → Pages → Build and deployment** 中保持 **Deploy from a branch**、`main`、`/(root)` 即可。
