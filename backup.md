你现在这台 R6S 的 OpenClaw 环境其实已经比较完整，备份时要考虑两件事：

1️⃣ 配置和认证（最重要）
2️⃣ systemd 服务配置

如果只备份程序本身是没意义的，因为：

pnpm / npm reinstall 就能恢复

真正重要的是 这些文件。

⸻

一、最重要的备份目录

必须备份：

/home/openclaw/.openclaw

里面包含：

内容	作用
openclaw.json	主配置
agents/	agent 配置
auth-profiles.json	模型认证
workspace/	agent 工作目录
.env	API key

路径：

/home/openclaw/.openclaw


⸻

二、备份 systemd 服务

你的 gateway 服务文件：

/etc/systemd/system/openclaw-gateway.service

必须备份，否则重装系统后不会自动启动。

⸻

三、最简单的一条备份命令

在 R6S 执行：

sudo tar -czvf ~/openclaw-backup.tar.gz \
/home/openclaw/.openclaw \
/etc/systemd/system/openclaw-gateway.service

生成：

/home/pi/openclaw-backup.tar.gz


⸻

四、验证备份内容

查看压缩包：

tar -tvf ~/openclaw-backup.tar.gz

应该看到：

.home/openclaw/.openclaw/
.home/openclaw/.openclaw/openclaw.json
.home/openclaw/.openclaw/.env
.home/openclaw/.openclaw/agents/
etc/systemd/system/openclaw-gateway.service


⸻

五、推荐再备份一个文件（可选）

如果你用 Telegram Bot：

/home/openclaw/.openclaw/openclaw.json

里面包含：

telegram token
gateway token

所以 .openclaw 目录备份已经包含它。

⸻

六、恢复方法（未来重装系统）

假设你重新安装 Debian + Node + OpenClaw。

上传备份包：

scp openclaw-backup.tar.gz pi@R6S:~

恢复：

sudo tar -xzvf openclaw-backup.tar.gz -C /

然后：

sudo systemctl daemon-reload
sudo systemctl enable openclaw-gateway
sudo systemctl restart openclaw-gateway

基本就恢复完成。

⸻

七、验证恢复

openclaw gateway status

openclaw channels status --probe

如果看到：

Telegram running
Model OK

说明恢复成功。

⸻

八、建议再做一个远程备份

例如备份到你 Mac：

scp pi@192.168.1.105:~/openclaw-backup.tar.gz .

或者定期备份：

crontab

自动执行。

⸻

九、最推荐的备份方式（生产环境）

我一般用：

sudo tar -czvf ~/backup-openclaw-$(date +%F).tar.gz \
/home/openclaw/.openclaw \
/etc/systemd/system/openclaw-gateway.service

效果：

backup-openclaw-2026-03-08.tar.gz


⸻

十、最关键的其实只有两个东西

如果你只想 极简备份：

/home/openclaw/.openclaw
/etc/systemd/system/openclaw-gateway.service

这两样恢复后：

100% 恢复当前环境


⸻

如果你愿意，我可以再给你一个 OpenClaw R6S 一键备份脚本（30 行），可以做到：

每日自动备份
自动清理旧备份
scp 到 VPS

服务器环境会更安全。