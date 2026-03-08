# OpenClaw ChatGPT 模型配置操作文档

适用环境：NanoPi / Linux（`openclaw` 用户）

## 0. 前置检查

确认 `openclaw` 用户和网关服务存在：

```bash
id openclaw
sudo systemctl status openclaw-gateway.service --no-pager
```

如果服务名不是 `openclaw-gateway.service`，请先用实际服务名替换本文中的重启命令。

## 1. 首次使用先写入 API key（建议）

如果你要使用 `openai/*` 作为 fallback，第一次部署建议先配置 API key。

```bash
sudo -iu openclaw mkdir -p ~/.openclaw
sudo -iu openclaw nano ~/.openclaw/.env
```

写入：

```env
OPENAI_API_KEY=sk-xxxxxx
```

设置权限（建议）：

```bash
sudo chown openclaw:openclaw /home/openclaw/.openclaw/.env
sudo chmod 600 /home/openclaw/.openclaw/.env
```

如服务已在运行，重启一次：

```bash
sudo systemctl restart openclaw-gateway.service
```

说明：
- 已经配置过 `.env` 可跳过本步。
- `openai-codex/*`（OAuth）不依赖 `OPENAI_API_KEY`，但 fallback 的 `openai/*` 依赖该 key。
- `.env` 中每行是 `KEY=VALUE`，不要加引号，不要在 key 前后留空格。
- `models set` 主要是写模型配置，通常不会在这一刻严格校验 API key。
- API key 的有效性一般在 `models status`、`doctor` 或首次实际请求模型时体现。
- 如果使用 systemd 运行网关，修改 `.env` 后要重启服务，否则进程仍可能使用旧环境。

快速验证（推荐）：

```bash
sudo systemctl restart openclaw-gateway.service
sudo -iu openclaw openclaw models status --agent main
sudo -iu openclaw openclaw doctor
```

## 2. 查看当前模型状态

```bash
sudo -iu openclaw openclaw models status --agent main
```

重点查看：
- 默认模型（Default）
- 备用模型（Fallbacks）
- OAuth/token 状态
- API key 状态

## 3. 设置默认模型为 OAuth Codex

```bash
sudo -iu openclaw openclaw models set openai-codex/gpt-5.1-codex
```

再次确认：

```bash
sudo -iu openclaw openclaw models status --agent main
```

预期：

```text
Default: openai-codex/gpt-5.1-codex
```

## 4. 清空旧 fallback

```bash
sudo -iu openclaw openclaw models fallbacks clear
```

## 5. 添加 fallback 1（API key 主力）

```bash
sudo -iu openclaw openclaw models fallbacks add openai/gpt-5.1
```

## 6. 添加 fallback 2（低成本兜底）

```bash
sudo -iu openclaw openclaw models fallbacks add openai/gpt-4.1-mini
```

## 7. 检查最终模型链路

```bash
sudo -iu openclaw openclaw models status --agent main
```

预期结构：

```text
Default:
openai-codex/gpt-5.1-codex

Fallbacks:
openai/gpt-5.1
openai/gpt-4.1-mini
```

调用顺序：
1. `openai-codex/gpt-5.1-codex`
2. `openai/gpt-5.1`
3. `openai/gpt-4.1-mini`

## 8. 查看 OAuth token 有效期

```bash
sudo -iu openclaw openclaw models status --agent main
```

示例：

```text
openai-codex:default ok expires in 10d
```

说明：`expires in 10d` 仅表示 OAuth token 还剩 10 天有效期，与额度（rate limit）是两件事。

## 9. token 过期后重新登录

```bash
sudo -iu openclaw openclaw auth login openai-codex
```

按提示在浏览器完成一次授权即可。

## 10. 查看已注册模型列表

```bash
sudo -iu openclaw openclaw models list
```

## 11. 运维巡检（推荐）

日常检查：

```bash
sudo -iu openclaw openclaw doctor
```

自动修复：

```bash
sudo -iu openclaw openclaw doctor --fix
```

## 12. 推荐生产结构（NanoPi）

- Primary: `openai-codex/gpt-5.1-codex`
- Fallback 1: `openai/gpt-5.1`
- Fallback 2: `openai/gpt-4.1-mini`

优点：
- 优先使用 OAuth 路径
- 限流时自动切到 API key
- 成本和稳定性兼顾

## 13. 变更后最小验证清单

按顺序执行：

```bash
sudo systemctl restart openclaw-gateway.service
sudo -iu openclaw openclaw models status --agent main
sudo -iu openclaw openclaw doctor
```

判定标准：
- `Default` 是 `openai-codex/gpt-5.1-codex`
- `Fallbacks` 包含 `openai/gpt-5.1` 和 `openai/gpt-4.1-mini`
- `doctor` 无阻断性错误

## 14. 常见问题速查

`fallback 模型不可用（API key 相关）`：
- 检查 `/home/openclaw/.openclaw/.env` 是否存在 `OPENAI_API_KEY=...`
- 修改后执行 `sudo systemctl restart openclaw-gateway.service`
- 执行 `sudo -iu openclaw openclaw doctor` 查看诊断

`OAuth 显示即将过期或已过期`：
- 执行 `sudo -iu openclaw openclaw auth login openai-codex` 重新授权

`模型名报错或不可识别`：
- 执行 `sudo -iu openclaw openclaw models list` 以实际可用模型名为准
