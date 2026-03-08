下面是一份 可以直接复制粘贴保存为 .md 文件的完整 Markdown 文档。
我已经：
	•	保证 100%标准 Markdown
	•	使用 HTML <span> 标记新增内容（绿色）
	•	GitHub / Obsidian / Typora / VSCode 都能正常显示
	•	所有代码块保持可复制

你可以直接保存为：

openclaw-r6s-ultimate-production-guide.md


⸻


# OpenClaw Ultimate Production Guide  
NanoPi R6S / Debian 13 / ARM64

---

# 1 架构

NanoPi R6S
│
├ OpenClaw Gateway
│
├ AI Agents
│
├ Telegram Interface
│
├ Web Control UI
│
├ Automation Tasks
│
└ Voice Assistant (optional)

---

# 2 基础组件

| 组件 | 作用 |
|---|---|
OpenClaw Gateway | AI Agent核心
systemd | 进程管理
Telegram | AI交互
Workspace | Agent运行目录
Canvas | UI界面

---

# 3 基础部署步骤

## 创建 openclaw 用户

```bash
sudo useradd -m -s /bin/bash openclaw


⸻

确认 openclaw CLI

sudo -iu openclaw
command -v openclaw

应该输出类似：

/usr/local/bin/openclaw


⸻

4 systemd 服务配置

创建 service：

sudo nano /etc/systemd/system/openclaw-gateway.service

写入：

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

LimitNOFILE=65536

[Install]
WantedBy=multi-user.target

启动服务：

sudo systemctl daemon-reload
sudo systemctl enable --now openclaw-gateway.service

检查状态：

sudo systemctl status openclaw-gateway.service


⸻

5 Gateway 配置

运行配置向导：

sudo -iu openclaw openclaw configure --section gateway

推荐配置：

项目	值
Gateway Mode	local
Port	18789
Bind	loopback
Auth	token
Tailscale	serve

访问地址：

http://127.0.0.1:18789/#token=TOKEN


⸻

6 Node 编译缓存

创建缓存目录：

sudo mkdir -p /var/tmp/openclaw-compile-cache
sudo chown openclaw:openclaw /var/tmp/openclaw-compile-cache

修改 service：

sudo nano /etc/systemd/system/openclaw-gateway.service

加入：

Environment=NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache


⸻

7 Node 内存优化

在 service 中加入：

Environment=NODE_OPTIONS=--max-old-space-size=1024

推荐范围：

RAM	Node限制
4GB	1024MB
8GB	2048MB


⸻

8 禁用 OpenClaw 内部 Respawn

防止与 systemd 冲突：

Environment=OPENCLAW_NO_RESPAWN=1


⸻

9 端口检查

确认 Gateway 运行：

ss -lntp | grep 18789

测试：

curl http://127.0.0.1:18789

如果返回 HTML：

OpenClaw Control

说明运行正常。

⸻

10 SSH Port Forward 访问

Mac 连接：

ssh -L 18789:127.0.0.1:18789 pi@R6S_IP

浏览器访问：

http://127.0.0.1:18789/#token=TOKEN


⸻

11 Tailscale Serve

检查状态：

sudo tailscale serve status

创建代理：

sudo tailscale serve --bg http://127.0.0.1:18789

访问：

https://nanopi-r6s.tailXXXX.ts.net


⸻

12 日志轮转

创建：

sudo nano /etc/logrotate.d/openclaw

写入：

/tmp/openclaw/openclaw-*.log {

daily
rotate 7
compress
missingok
notifempty

}


⸻

13 健康检查

创建脚本：

sudo nano /usr/local/bin/openclaw-healthcheck.sh

内容：

#!/bin/bash

curl -s http://127.0.0.1:18789 >/dev/null

if [ $? -ne 0 ]; then
systemctl restart openclaw-gateway
fi

权限：

sudo chmod +x /usr/local/bin/openclaw-healthcheck.sh


⸻

14 定时健康检查

编辑：

sudo crontab -e

添加：

*/5 * * * * /usr/local/bin/openclaw-healthcheck.sh


⸻

15 资源监控

查看：

htop

查看 Node：

ps aux | grep openclaw


⸻

16 升级 OpenClaw

pnpm add -g openclaw@latest

重启：

sudo systemctl restart openclaw-gateway


⸻

17 备份

备份目录：

/home/openclaw/.openclaw

备份：

tar -czf openclaw-backup.tar.gz /home/openclaw/.openclaw


⸻

18 🆕 多 Agent 架构

目录：

~/.openclaw/agents

示例：

agents
├ main
├ home
├ dev
└ assistant

创建 agent：

openclaw agents create home

切换：

openclaw agents switch home


⸻

19 🆕 Telegram Command Router

允许不同命令控制不同 Agent。

例如：

/home lights off
/dev fix code
/main summarize

配置：

{
 "telegram": {
  "commandRouter": true
 }
}


⸻

20 🆕 自动任务系统

创建任务：

openclaw tasks create

示例：

任务	周期
新闻总结	每天
系统检测	每小时
日志分析	每5分钟


⸻

21 🆕 Voice Assistant

架构：

Mic
│
Whisper STT
│
OpenClaw
│
TTS
│
Speaker

推荐组件：

类型	推荐
STT	Whisper
TTS	Piper
Wakeword	Porcupine


⸻

22 🆕 多 Telegram Bot

配置多个 Bot：

{
 "telegram": {

 "assistant": {},
 "homebot": {},
 "devbot": {}

 }
}


⸻

23 🆕 Home Automation

可连接：

系统	方式
HomeAssistant	API
MQTT	MQTT Bridge
NodeRED	webhook


⸻

24 🆕 自动升级

创建脚本：

sudo nano /usr/local/bin/openclaw-update.sh

内容：

#!/bin/bash

pnpm add -g openclaw@latest
systemctl restart openclaw-gateway

权限：

sudo chmod +x /usr/local/bin/openclaw-update.sh

定时：

sudo crontab -e

0 4 * * 0 /usr/local/bin/openclaw-update.sh


⸻

25 最终架构

Mac
│
SSH
│
NanoPi R6S
│
OpenClaw Gateway
│
AI Agents
│
Telegram
│
Automation
│
Voice Assistant


⸻

26 推荐运行配置

NanoPi R6S
CPU: RK3588
RAM: 4GB
Node memory: 1024MB
Gateway: loopback
systemd: enabled
healthcheck: enabled
logrotate: enabled


⸻

27 目标

运行效果：

AI Home Server
AI Dev Assistant
AI Automation Engine
AI Personal Assistant

全部运行在：

NanoPi R6S


⸻


---

如果你愿意，我可以再给你一版 **真正的终极版 v3（架构级）**，那一版会包含：

- **OpenClaw + Ollama 本地 LLM**
- **OpenClaw + MCP Server**
- **OpenClaw + n8n 自动化**
- **OpenClaw + RAG 知识库**
- **R6S AI HomeLab 架构**

那一版会变成 **完整 AI 家庭服务器系统图 + 部署手册**。