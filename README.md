# Claude Code in Docker

Run Claude Code in Docker with WeChat integration and third-party API support.
在 Docker 中运行 Claude Code，支持微信接入和第三方 API。

## Usage / 使用方法

1. Copy `docker-compose.yml` and fill in your own values / 复制 `docker-compose.yml` 并填写你自己的配置：
   - `ANTHROPIC_API_KEY`
   - `ANTHROPIC_BASE_URL`
   - `ANTHROPIC_DEFAULT_*_MODEL`
   - `http_proxy` / `no_proxy`
   - SSH password in `echo 'root:xxxxxxxx'`

2. Run / 启动：
```bash
   docker compose up -d
```

3. First time: SSH in and scan WeChat QR code / 首次运行：SSH 进入容器扫码绑定微信：
```bash
   ssh root@YOUR_NAS_IP -p 6122
   wechat-acp --agent claude --cwd /workspace
```

扫码后微信登录状态会持久化，重启容器无需重新扫码。  
WeChat login persists across container restarts after first scan.
