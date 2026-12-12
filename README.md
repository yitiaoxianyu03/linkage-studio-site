# Linkage Studio — GitHub Pages 站点

这是 App Store 审核所需的 **Privacy Policy URL** 与 **Support URL** 的静态站点源文件。

## 文件

- `index.html`：品牌首页
- `privacy.html`：8 语言隐私政策（由 `Docs/AppStore/PrivacyPolicy.md` 生成）
- `support.html`：英文 + 简体中文 FAQ，GitHub Issues 支持入口
- `styles.css`：响应式深色样式
- `app-icon.png`：App 图标
- `.nojekyll`：避免 GitHub Pages 的 Jekyll 处理

## 没有邮箱怎么办

当前站点用 **GitHub Issues** 作为支持入口，不需要邮箱。
`support.html` 中有两处：

```text
https://github.com/yitiaoxianyu03/linkage-studio-site/issues/new
```

把 `yitiaoxianyu` 替换成你的 GitHub 用户名即可。
如果你想用专门的支持邮箱，再替换这两处链接为 `mailto:`。

## 部署步骤

1. 在 GitHub 新建一个 **Public** 仓库，例如 `linkage-studio-site`。
2. 把本目录（`AppStoreSite/`）里的全部文件上传到仓库根目录。
3. 仓库 **Settings → Pages**：
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
4. 等 1–2 分钟，访问：

```text
https://yitiaoxianyu03.github.io/linkage-studio-site/
https://yitiaoxianyu03.github.io/linkage-studio-site/privacy.html
https://yitiaoxianyu03.github.io/linkage-studio-site/support.html
```

5. 把这两个 URL 填入 App Store Connect：
   - Privacy Policy URL → `.../privacy.html`
   - Support URL → `.../support.html`

> 如果仓库名是 `yitiaoxianyu03.github.io`，URL 会变成 `https://yitiaoxianyu03.github.io/privacy.html` 等。

## 本地预览

```bash
cd AppStoreSite
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 重新生成隐私页

修改 `Docs/AppStore/PrivacyPolicy.md` 后运行：

```bash
python3 Scripts/Integration/build_appstore_site.py
```

## 注意

- 隐私政策中的发布者暂写为 **Linkage Studio**；如果 App Store Connect 的销售主体是个人/公司法定名称，请同步替换。
- 没有邮箱时，GitHub Issues 是支持入口；请保持仓库公开，否则用户无法提交。
- 不要把签名证书、App Store Connect 密钥或个人隐私信息提交到这个公开仓库。
