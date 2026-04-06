基于 Cloudflare Workers Cron 实现的 GLaDOS 自动签到

代码参考：https://github.com/integration-intelligent/checkin

### 文档说明

具体请参考[使用指南（超详细）](https://blog.caihongtu.top/post/2026/glados-checkin/)

### 部署步骤
#### 步骤 1：创建 Workers 服务
1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/)，进入「Workers & Pages」。
2. 点击「创建应用程序」→「创建 Worker」，输入服务名称后点击「部署」。
3. 部署后点击「快速编辑」，清空默认代码，粘贴上述完整代码。

#### 步骤 2：配置环境变量
1. 在 Worker 编辑页面，点击「设置」→「变量」→「添加变量」。
2. 添加以下环境变量（均支持多行配置）：
   | 变量名 | 说明 | 示例 |
   |--------|------|------|
   | `GLADOS` | Glados 账号 Cookie（多行表示多账号） | `koa:sess==xxx; koa:sess.sig==xxx` |
   | `NOTIFY` | 通知渠道配置（多行表示多渠道） | `qyweixin:xxx_robot_key` |
3. 点击「保存并部署」。

#### 步骤 3：触发签到（两种方式）
1. **手动触发**：访问 Worker 分配的默认 URL（如 `https://xxx.yourname.workers.dev`），即可执行签到，页面会返回 JSON 结果。
2. **定时触发（推荐）**：
   - 在 Worker 页面点击「触发器」→「添加 Cron 触发器」。
   - 设置定时规则（如每天签到：`0 0 * * *`），时区建议选 `UTC+8`（或对应时区）。
   - 保存后，Cloudflare 会自动按规则执行签到。

### 注意事项
1. Cookie 有效期：Glados Cookie 会过期，需定期更新环境变量中的 `GLADOS` 值。
2. 通知渠道兼容性：所有原通知方式（PushPlus、企业微信、WxPusher）均保留，配置格式与原代码一致。
3. 日志查看：可在 Workers 控制台「日志」标签页查看执行日志和错误信息。
4. 配额限制：Cloudflare Workers 免费版有每日请求配额（足够个人使用），超出后会临时限制。

