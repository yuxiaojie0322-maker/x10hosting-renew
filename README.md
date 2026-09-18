# X10hosting 保活工作流

公开运行 GitHub Actions 工作流，核心脚本存放于统一私有仓库 `my-private-scripts/x10hosting` 中。

## 配置说明

需要在本仓库的 **Settings -> Secrets and variables -> Actions** 中配置以下 Secrets：

| Secret 名称 | 说明 | 是否必填 |
| :--- | :--- | :--- |
| `CORE_SCRIPT_TOKEN` 或 `REPO_TOKEN` | 具备读取私有仓库 `my-private-scripts` 权限的 GitHub Personal Access Token (PAT) | 必填 |
| `X10HOSTING_0` | X10hosting 账号密码，格式：`邮箱-----密码` | 必填 |
| `NODE_LINK` | 代理节点链接（支持 vmess / vless / ss / trojan 等），留空为直连 | 选填 |
| `TG_BOT_TOKEN` | Telegram Bot Token，用于发送保活通知与截图 | 选填 |
| `TG_CHAT_ID` | Telegram Chat ID | 选填 |
| `NOPECHA_KEY` | NopeCHA 打码服务 Key，不填则使用当前 IP 免费试用资格 | 选填 |
