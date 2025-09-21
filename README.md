# gcal-pages-starter （方案 1：纯前端，内部使用）

一个可以直接部署到 GitHub Pages 的示例：用 **Google Identity Services + Google Calendar API + FullCalendar** 做内部日历。你登录后即可在网页上**查看、创建、拖拽修改、删除**事件，并同步到你的 Google Calendar。

> 适合：内部自用（你或你的同事登录自己的 Google 账号操作）。如果要“任何访客都能提交写入你的日历”，请改用方案 2（需要后端）。

---

## 1. 准备 Google Cloud

1. 打开 [Google Cloud Console](https://console.cloud.google.com/) → 选择或创建项目。
2. **启用 Google Calendar API**：API 与服务 → 库 → 搜索 “Google Calendar API” → 启用。
3. **OAuth 同意屏幕**：添加应用名和邮箱；Scopes 至少加上 `https://www.googleapis.com/auth/calendar.events`；测试用户添加你的 Google 账号。
4. **创建 OAuth 客户端 ID（Web 应用）**：
   - Authorized JavaScript origins 填：
     - 开发本地例如 `http://localhost:5173`
     - 线上 `https://你的用户名.github.io`
   - 创建完成后复制 **Web Client ID**。

> 备注：这里只需要 **Web Client ID**，不需要 client_secret。

---

## 2. 本地运行（可选）

1. 把本项目中文件解压到本地，编辑 `index.html`，把 `REPLACE_WITH_YOUR_WEB_CLIENT_ID` 替换成你的 **Web Client ID**。
2. 随便开一个静态服务器（任选其一）：
   - `npx http-server . -p 5173`
   - `python -m http.server 5173`
3. 浏览器打开 `http://localhost:5173`，点击“使用 Google 登录”，授权后就能看到你的日历并进行增改删。

> 如果提示 `origin_mismatch`，请检查你在 Google Cloud “Authorized JavaScript origins” 是否包含 `http://localhost:5173`。

---

## 3. 部署到 GitHub Pages

1. 建一个新仓库，把 `index.html`（以及本 README）提交上去。
2. 仓库 Settings → **Pages** → 选择部署分支（如 `main`）和根目录。
3. 线上地址一般是 `https://你的用户名.github.io/仓库名/`。
4. 回到 Google Cloud，在 **Authorized JavaScript origins** 添加 `https://你的用户名.github.io`（注意不带路径）。

刷新页面后点击“使用 Google 登录”即可。

---

## 4. 使用技巧

- 默认读写主日历（`primary`）。想绑定某本共享日历，先在 Google Calendar **设置与共享** 为你的账号赋权（可更改事件），然后把页面顶部下拉框切到对应的日历即可。
- 创建事件时支持**整天**（在月视图拖选）或**带时间**（周/日视图拖选）。
- 拖拽事件/拉伸时长会触发更新；点击事件弹确认框删除。
- 需要更多字段（地点、描述、参与者、重复规则等）可扩展 `events.insert/update` 的 `resource`。

---

## 5. 常见问题

- **`origin_mismatch` / `idpiframe_initialization_failed`**：Origin 没配对；在 Google Cloud 的 OAuth 客户端把你的本地端口和 GitHub Pages 主域加上。
- **`403 insufficientPermissions`**：
  - Scope 不足：确认 `index.html` 的 `SCOPES` 与同意屏幕添加的 scope 一致；
  - 对该日历没有写权限：到 Google Calendar 设置里为你的账号授予“可更改事件”。
- **看不到事件或时间错位**：时区不一致。把 `TIMEZONE` 设置为你的 IANA 时区（如 `America/Toronto`）。

---

## 6. 免责声明

此示例用于内部系统/个人使用。生产化时请注意：
- 更细的权限控制（最小化 scope）；
- 错误处理与限流；
- 若需对外开放提交，请使用后端安全保存凭据（方案 2）。
