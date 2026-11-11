# Clavier GitHub Pages / 讯输入法隐私政策

用于 `xy464193/xy464193.github.io` 仓库根目录的纯静态页面，**不包含 Clavier App 源码**。

## 上传方法

将压缩包**内部文件**直接上传到 `xy464193.github.io` 仓库根目录（不要连同外层目录上传），包括：

- `index.html`
- `assets/site.css`
- `privacy/zh-CN/index.html`
- `privacy/en-US/index.html`
- `.nojekyll`

在 GitHub 仓库 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**，`main`、`/(root)`，保存。已使用其他部署流程的仓库沿用原配置。

预计公开地址（发布成功后才能确认）：

- 首页：`https://xy464193.github.io/`
- 中文：`https://xy464193.github.io/privacy/zh-CN/`
- 英文：`https://xy464193.github.io/privacy/en-US/`

## 发布前必须确认

1. **隐私联系渠道**：目前页面只指向维护者 GitHub 主页；这不保证用户能够实际提交隐私请求。请在正式上架前提供有效支持邮箱或明确可访问的工单入口，并同步修改中英文第 9 节。
2. **CloudKit 公共写入权限**：文案按照“仅维护者发布，普通用户不能投稿”的既定产品策略编写；应验证 Release 中入口、服务端权限与数据流实际符合该策略。
3. **局域网文件服务安全**：代码存在本地 HTTP 上传、下载、删除接口。请验证局域网访问限制及文件操作边界；页面不作安全性已通过审计的承诺。
4. **App Privacy**：网页不能代替 App Store Connect 的数据收集问卷。确认实际 Release 与第三方 SDK 数据行为后再填报。
5. **iCloud 与语音模式**：复核 Release 中功能开关、文案及真实网络行为。飞行模式测试已由用户在 Internal 版本完成，Release 尚待验证。
6. **隐私政策文本**：本包是基于脱敏源码和已确认需求的待审阅版本，而非法律合规意见。正式发布前应由应用运营者确认描述准确。

## App Store Connect

在 App Privacy 中设置中文和英文隐私政策 URL；并在 Clavier App 的“关于”页面添加“隐私政策”入口（后者需要另行改动 App 源码、构建和提审，不包含在本包）。

## 技术细节

不包含 JS、Cookie、外部字体或分析代码。完全使用静态 HTML 与 CSS。仓库根目录包含 `.nojekyll` 以避免默认 Jekyll 处理。
