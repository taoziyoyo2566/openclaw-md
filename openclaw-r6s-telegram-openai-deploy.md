下面是根据你整个部署过程（R6S + OpenClaw + Telegram + OpenAI API Key）整理的一份可复用部署文档。
内容只包含 你这次真实执行过并验证可用的步骤，避免之前讨论中一些扩展内容干扰。

我已经整理成 标准 Markdown 文档，可以直接保存为：

openclaw-r6s-telegram-openai-deploy.md


⸻

OpenClaw 部署指南（NanoPi R6S）

目标

在 R6S 上部署 OpenClaw，并实现：
	•	OpenClaw Gateway 服务运行
	•	Telegram Bot 接入
	•	OpenAI API Key 模型调用
	•	通过 Telegram 与 AI 对话

⸻

1 系统信息

服务器：

NanoPi R6S
Linux

OpenClaw 用户：

openclaw

配置目录：

/home/openclaw/.openclaw


⸻

2 OpenClaw Gateway Systemd 服务

创建 systemd 服务：

sudo tee /etc/systemd/system/openclaw-gateway.service >/dev/null <<'EOF'
[Unit]
Description=OpenClaw Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=openclaw
Group=openclaw
WorkingDirectory=/home/openclaw

Environment=HOME=/home/openclaw
Environment=OPENCLAW_HOME=/home/openclaw
Environment=OPENCLAW_STATE_DIR=/home/openclaw/.openclaw
Environment=OPENCLAW_CONFIG_PATH=/home/openclaw/.openclaw/openclaw.json

Environment=PATH=/usr/local/bin:/usr/bin:/bin
EnvironmentFile=-/home/openclaw/.openclaw/.env

ExecStart=/usr/local/bin/openclaw gateway --port 18789

Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

加载 systemd

sudo systemctl daemon-reload

启动服务

sudo systemctl enable --now openclaw-gateway.service

检查状态

sudo systemctl status openclaw-gateway.service

查看日志

sudo journalctl -u openclaw-gateway.service -n 100


⸻

3 Gateway 状态检查

执行：

sudo -iu openclaw openclaw gateway status

正常状态应显示：

Listening: 127.0.0.1:18789
RPC probe: ok

本地测试：

curl http://127.0.0.1:18789

应返回 HTML 页面。

⸻

4 Web UI

浏览器访问：

http://127.0.0.1:18789

如果远程访问：

可以使用 ssh 端口转发：

ssh -L 18789:127.0.0.1:18789 pi@R6S_IP

浏览器访问：

http://127.0.0.1:18789


⸻

5 配置 Gateway

运行配置向导：

sudo -iu openclaw openclaw configure --section gateway

选择：

Gateway run location : Local
Gateway port : 18789
Bind : loopback
Auth : Token
Tailscale : Serve

系统会生成：

gateway token


⸻

6 Telegram Bot 配置

6.1 创建 Telegram Bot

在 Telegram 搜索：

@BotFather

执行：

/newbot

得到：

BOT_TOKEN


⸻

6.2 配置 Token

编辑配置文件：

sudo nano /home/openclaw/.openclaw/openclaw.json

找到 telegram 配置：

channels.telegram

设置：

"telegram": {
  "default": {
    "enabled": true,
    "mode": "polling",
    "token": "YOUR_BOT_TOKEN"
  }
}

保存。

⸻

6.3 重启 Gateway

sudo systemctl restart openclaw-gateway.service


⸻

6.4 检查 Telegram 状态

执行：

sudo -iu openclaw openclaw channels status --probe

正确结果：

Telegram default: enabled, configured, running
mode: polling
bot: @your_bot
works


⸻

7 Telegram 配对 (Pairing)

第一次对机器人发送消息。

机器人返回：

Pairing code: XXXXXXXX

同时显示：

Your Telegram user id: XXXXX

在服务器执行：

sudo -iu openclaw openclaw pairing approve telegram CODE

例如：

sudo -iu openclaw openclaw pairing approve telegram RR7T7J6L

成功后机器人即可使用。

⸻

8 OpenAI API Key 配置

设置环境变量。

编辑：

sudo nano /home/openclaw/.openclaw/.env

写入：

OPENAI_API_KEY=sk-xxxxxx

保存。

⸻

重启服务：

sudo systemctl restart openclaw-gateway.service


⸻

9 设置模型

设置默认模型：

sudo -iu openclaw openclaw models set openai/gpt-5.1-codex

重启服务：

sudo systemctl restart openclaw-gateway.service


⸻

10 检查模型状态

执行：

sudo -iu openclaw openclaw models status --agent main

正常结果：

openai/gpt-5.1-codex
status: ok
profile: env(api_key)


⸻

11 Telegram 测试

在 Telegram 中发送：

hello

机器人应该回复 AI 内容。

⸻

12 常见问题

Gateway unreachable

Gateway timeout

解决：

sudo systemctl restart openclaw-gateway.service


⸻

Telegram works but cannot reply

通常是：

model 未配置

检查：

openclaw models status


⸻

access not configured

需要完成 pairing。

执行：

openclaw pairing approve


⸻

13 常用运维命令

查看 gateway

openclaw gateway status

查看 channel

openclaw channels status --probe

查看模型

openclaw models status

查看日志

openclaw logs --follow

systemd 日志

journalctl -u openclaw-gateway.service


⸻

14 配置文件位置

主要配置：

~/.openclaw/openclaw.json

Agent 配置：

~/.openclaw/agents/main

认证：

~/.openclaw/agents/main/agent/auth-profiles.json

环境变量：

~/.openclaw/.env


⸻

15 重要建议

建议：

bind=loopback

不要直接暴露 gateway。

推荐通过：

SSH
Tailscale
反向代理

访问。

⸻

16 部署完成

最终架构：

Telegram
   │
   ▼
Telegram Bot
   │
   ▼
OpenClaw Gateway
   │
   ▼
OpenAI API


⸻

如果需要，我还可以给你整理一个 R6S 专用 OpenClaw 完整生产指南（v2），包括：
	•	Telegram 群组权限控制
	•	多 Agent 配置
	•	成本控制策略
	•	Codex + API key 混合使用

基本会比现在这份文档 完整 3 倍左右。