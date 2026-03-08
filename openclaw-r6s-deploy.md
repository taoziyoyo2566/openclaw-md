下面是一份 整理后的最终部署手册版本（去掉聊天语气、补齐步骤、可直接保存为 README / deploy guide）。
你可以直接保存为：

openclaw-r6s-deploy.md

该文档目标：未来重新部署 NanoPi R6S 时可以完全复现。

⸻

OpenClaw on NanoPi R6S 部署手册

适用环境

项目	值
设备	NanoPi R6S
系统	Debian 13
架构	ARM64
部署方式	Host Mode（不使用 Docker）
进程管理	systemd system service
Gateway端口	18789
默认监听	127.0.0.1
访问方式	SSH 端口转发 / 本地访问


⸻

1 设计原则

本部署采用以下设计：

不使用 Docker

原因：
	•	ARM 小主机 Docker 运维复杂度更高
	•	OpenClaw CLI 可以直接运行
	•	host mode 更简单稳定

使用专用用户运行

创建 openclaw 用户：
	•	避免使用 root
	•	隔离 workspace
	•	方便 systemd 管理

使用 systemd system-level service

不使用：

systemctl --user

原因：

Debian Server 通常没有 user session bus，会出现：

systemctl --user unavailable
$DBUS_SESSION_BUS_ADDRESS not defined

因此采用：

/etc/systemd/system/openclaw-gateway.service


⸻

2 系统准备

更新系统

sudo apt update
sudo apt upgrade -y

安装基础工具

sudo apt install -y \
curl \
git \
build-essential \
ca-certificates \
jq

确认架构

uname -m

应为：

aarch64


⸻

3 安装 Node.js

推荐 Node 22+

curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

确认：

node -v
npm -v


⸻

4 安装 pnpm

sudo npm install -g pnpm

验证：

pnpm -v


⸻

5 安装 OpenClaw

pnpm add -g openclaw@latest

如果提示审核 build scripts：

pnpm approve-builds -g

确认安装

openclaw --version


⸻

6 创建运行用户

sudo useradd -m -s /bin/bash openclaw

确认：

ls /home/openclaw


⸻

7 配置 API Key

创建环境文件：

sudo -iu openclaw mkdir -p ~/.openclaw
sudo -iu openclaw nano ~/.openclaw/.env

写入：

OPENAI_API_KEY=your_openai_api_key

如果需要：

ANTHROPIC_API_KEY=
GOOGLE_API_KEY=


⸻

8 运行 OpenClaw Onboarding

进入用户：

sudo -iu openclaw

执行：

openclaw onboard --install-daemon


⸻

9 Onboarding 推荐配置

Gateway

Where will the Gateway run?
Local (this machine)

Gateway port
18789

Gateway bind mode
Loopback (Local only)

Gateway auth
Token

Model

推荐：

OpenAI API key

不要选择：

OpenAI Codex OAuth

因为服务器环境可能无法完成 OAuth。

⸻

10 Gateway 配置

修改 gateway 配置：

sudo -iu openclaw openclaw configure --section gateway

推荐配置：

项	值
gateway.mode	local
gateway.port	18789
gateway.bind	loopback
gateway.auth	token


⸻

11 创建 systemd 服务

创建：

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

Environment=NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache
Environment=OPENCLAW_NO_RESPAWN=1

EnvironmentFile=-/home/openclaw/.openclaw/.env

ExecStart=/usr/local/bin/openclaw gateway --port 18789

Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target


⸻

12 创建 Node 编译缓存

sudo mkdir -p /var/tmp/openclaw-compile-cache
sudo chown openclaw:openclaw /var/tmp/openclaw-compile-cache


⸻

13 启动服务

sudo systemctl daemon-reload
sudo systemctl enable --now openclaw-gateway.service

查看状态：

sudo systemctl status openclaw-gateway.service

查看日志：

sudo journalctl -u openclaw-gateway.service -n 100


⸻

14 验证 Gateway

查看端口：

ss -lntp | grep 18789

应看到：

127.0.0.1:18789

测试：

curl http://127.0.0.1:18789

返回 HTML 页面。

⸻

15 Control UI 访问

浏览器访问：

http://127.0.0.1:18789/

如果启用 token：

http://127.0.0.1:18789/#token=YOUR_GATEWAY_TOKEN


⸻

16 SSH 端口转发访问

从 Mac：

ssh -L 18789:127.0.0.1:18789 pi@R6S_IP

浏览器访问：

http://127.0.0.1:18789/#token=TOKEN


⸻

17 Telegram 配置

如果只使用私聊 Bot：

sudo -iu openclaw openclaw config set channels.telegram.groupPolicy "disabled"

检查状态：

sudo -iu openclaw openclaw channels status --probe


⸻

18 常见问题

gateway already running

说明端口已占用：

ss -lntp | grep 18789

重启：

sudo systemctl restart openclaw-gateway


⸻

token mismatch

原因：

修改 gateway token 后未重启服务。

解决：

sudo systemctl restart openclaw-gateway


⸻

token_missing

浏览器未带 token。

访问：

http://127.0.0.1:18789/#token=TOKEN


⸻

systemd user services unavailable

正常现象。

原因：

OpenClaw 默认检测：

systemctl --user

但服务器环境未启用 user session。

使用 system-level service 即可。

⸻

19 Tailscale 说明

如果使用 Tailscale Serve：

sudo tailscale serve --bg http://127.0.0.1:18789

访问：

https://hostname.tailnet.ts.net

注意：

.ts.net 只能在 tailnet 内访问。

⸻

20 升级 OpenClaw

pnpm add -g openclaw@latest
sudo systemctl restart openclaw-gateway


⸻

21 卸载

pnpm remove -g openclaw

删除数据：

rm -rf /home/openclaw/.openclaw


⸻

22 目录结构

/home/openclaw/.openclaw
 ├ openclaw.json
 ├ workspace
 ├ agents
 ├ canvas
 └ logs


⸻

23 推荐最终架构

NanoPi R6S
│
├ OpenClaw Gateway
├ systemd service
├ Telegram Bot
├ SSH port forward
└ (optional) Tailscale

优点：
	•	稳定
	•	低功耗
	•	无 Docker 复杂度
	•	易维护

⸻

如果你愿意，我可以再给你补一版 进阶运维版部署手册（非常适合 R6S 长期运行 OpenClaw），例如：
	•	OpenClaw watchdog
	•	systemd healthcheck
	•	自动崩溃恢复
	•	Telegram auto reconnect
	•	Node 内存优化
	•	日志轮转

那一版会更接近 生产级运行手册。
