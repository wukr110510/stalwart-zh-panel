# Stalwart 中文面板 + 汉化层

为开源邮件服务器 [Stalwart Mail Server](https://stalw.art/) 做的中文管理方案，包含两部分，可单独使用：

1. **核心版中文后台**（`panel/index.html`）：单文件前端，直接调用 Stalwart 的 JMAP 管理接口（`x:Account`、`x:Domain`、`x:Certificate` 等），液态玻璃 UI，深/浅色主题，手机优先。
2. **原后台汉化层**（`zh-overlay/admin-zh.js`）：不改 Stalwart 本体，通过反向代理注入脚本，用 MutationObserver 按词典（约 1000 条）实时替换原后台界面文本，右下角可切换中/EN。

## 功能

### 中文后台（/panel/）

- 登录：管理员邮箱 + 密码，仅管理员可进，凭据只存标签页会话（sessionStorage），关掉即失效
- 仪表盘：账号数、域名数、邮箱总占用、证书剩余天数与到期时间、IMAP/SMTP 参数
- 账号：列表、新建（选域名/密码/角色）、编辑描述/语言/角色、重置密码、别名增删、删除（不能删自己和最后一个管理员）
- 域名：列表、添加、查看并复制 DNS 记录（DKIM 等）、删除（主域名需输入域名二次确认）
- 证书：只读展示到期与自动续期状态
- 界面：液态玻璃（毛玻璃 + 镜面高光 + 彩色光晕背景）、深/浅色切换、骨架屏、Toast、弹窗动画
- 报错全部中文映射（无权限、密码错误、网络错误等）

未包含：配额上限编辑（只显示已用占用）、日志/队列/Sieve 等深层设置——这些用原后台（汉化层）。

### 汉化层（原 /admin/）

- 覆盖登录页、主导航（仪表盘/账号/域名/设置/日志/队列/报告/安全/目录/存储/网络）、账号/域名/证书/配额/别名、日历/通讯录/组/邮件列表/资源、Sieve 规则、投递追踪、Passkey/TOTP、表单校验等
- 带数字的句子用模式规则翻译（如 "12 items" → "12 项"）
- 邮箱地址、域名等数据不会被误译
- 切换：右下角「中/EN」按钮（记住选择），或 URL 加 `?lang=en`
- 深层设置项的长篇字段说明来自服务端 schema，可能仍为英文

## 部署

前提：Stalwart 已运行，管理界面和 JMAP 接口可通过 HTTPS 访问（同源部署，避免 CORS）。以下以 Apache httpd 反向代理为例，域名用 `mail.example.com` 占位，替换成你自己的。

### 1. 中文后台

```bash
mkdir -p /var/www/stalwart-panel
cp panel/index.html /var/www/stalwart-panel/
# 把文件里的 mail.example.com 替换成你的邮件域名（标题/登录提示/IMAP·SMTP 参数展示）
sed -i 's/mail\.example\.com/mail.your-domain.com/g' /var/www/stalwart-panel/index.html
```

在邮件域名 vhost 中加入 `deploy/httpd-panel.conf` 的内容（`/panel/` 静态目录 + CSP 安全头），确保 `/jmap/`、`/admin/` 仍反代到 Stalwart。

### 2. 汉化层

```bash
mkdir -p /var/www/stalwart-zh
cp zh-overlay/admin-zh.js /var/www/stalwart-zh/
```

在 vhost 中加入 `deploy/httpd-zh-overlay.conf` 的内容：静态提供 `/admin-zh.js`，并用 `mod_substitute` 在后台 HTML 响应中注入脚本标签。改词典后把注入 URL 的 `?v=` 版本号 +1 防缓存。

### 3. 重载并验证

```bash
apachectl configtest && systemctl reload httpd   # Debian/Ubuntu 为 apache2
curl -I https://mail.example.com/panel/
curl -I https://mail.example.com/admin/
```

## JMAP 接口说明

面板同源调用以下接口，Basic 认证（管理员账号）：

- `GET /jmap/session`：登录验证、获取 apiUrl 与账号信息
- `POST /jmap/`：`x:Account/query|get|set`、`x:Domain/query|get|set`、`x:Certificate/get` 等方法调用
- 账号密码通过 `credentials/0/secret` 字段设置；语言通过 `locale` 字段（如 `zh-CN`）

不同 Stalwart 版本的 `x:` 扩展 schema 可能变化，升级后如面板异常，先对照原后台请求核对字段名。

## 扩充汉化词典

编辑 `zh-overlay/admin-zh.js` 的 `DICT`，加一行 `"English": "中文"`，部署后把 vhost 注入 URL 的 `?v=` +1。提取新版后台字符串的方法：下载后台 JS 分包，提取引号内英文短语，与现有词典做差后人工筛选翻译。

## 安全说明

- 面板和原后台暴露公网都会被扫描，管理员密码务必强密码，建议开启 2FA，并给登录接口加 fail2ban 类限流
- 面板凭据只存 sessionStorage，不写 localStorage；代码无外部 CDN 资源，带 CSP 头
- 本仓库不含任何真实域名、IP 或凭据，示例均为占位符

## 许可

MIT，见 [LICENSE](LICENSE)。Stalwart 本身为 AGPLv3，本项目仅通过其公开接口交互，不包含 Stalwart 代码。
