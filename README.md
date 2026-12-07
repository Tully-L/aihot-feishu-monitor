# AI HOT（数字卡兹克）飞书实时提醒

这个 Python 脚本为想在飞书群里跟进 AI 动态的团队制作新闻卡片，正文包含标题、来源和摘要，单条新闻有原文地址时还会提供「打开原文」按钮。

**当前可用的是本地卡片预览。** 2026 年 12 月 8 日实测，默认数据源 `/api/public/fingerprint` 返回 HTTP 404。AI HOT 在响应中说明旧接口已于 10 月 31 日退役，建议改用 `https://aihot.news/api/v1/items`，按完整请求 URL 保存 ETag。当前版本仍使用旧协议，因此配置好飞书机器人也无法恢复实时新闻抓取。迁移需要同时调整请求和去重流程。[AI HOT 官方迁移说明](https://aihot.news/agent?tab=api#legacy-api-migration)

## 先在终端预览一张卡片

只需 Git 和 Python 3（已在 macOS 自带的 Python 3.9.6 验证），使用 Python 标准库，无需安装依赖或准备飞书机器人。

```bash
git clone https://github.com/Tully-L/aihot-feishu-monitor.git
cd aihot-feishu-monitor
python3 aihot_feishu_monitor.py --test-send --dry-run
```

![终端中生成的飞书测试卡片 JSON，含标题、摘要和「进入网站」按钮](assets/dry-run.png)

这是脚本用内置测试条目生成的卡片 JSON。最后一行 `test message rendered` 表示本地预览完成。预览和 `--test-send` 都独立于新闻接口；移除 `--dry-run` 后，`--test-send` 会向已配置的飞书群实际发送测试消息。

## 旧接口的监控流程

- 数据源：优先轮询 `https://aihot.virxact.com/api/public/fingerprint`。
- 拉取：只有 fingerprint 变化时才请求 `/api/public/items`。
- 去重：本地 `state.json` 记录已处理 item id，避免重复提醒。
- 频率：默认 60 秒一次。AI HOT OpenAPI 明确建议轮询间隔 >= 60 秒。
- 飞书：使用群自定义机器人 webhook，可选加签 secret。不需要飞书账号密码。

## 需要你提供

必须提供：

- `FEISHU_WEBHOOK_URL`：目标飞书群的自定义机器人 webhook。

仅当机器人开启“签名校验”时提供：

- `FEISHU_WEBHOOK_SECRET`：该机器人的加签密钥。

不需要提供：

- 飞书账号密码
- AI HOT 账号密码
- GitHub 或其他账号

如果你希望发个人私聊而不是群机器人，再改成飞书开放平台应用发送消息，那时才需要 `app_id`、`app_secret`、目标 `open_id/chat_id` 和对应 IM 权限。

## 本地运行

在上面克隆的仓库目录中创建本地配置：

```bash
cp .env.example .env
```

编辑 `.env`，填入飞书 webhook 和可选 secret。`AIHOT_MODE=selected` 跟踪精选，改为 `all` 可跟踪全部。若只想接收某一类，可设置 `AIHOT_CATEGORY`，支持 `ai-models`（模型）、`ai-products`（产品）、`industry`（行业）、`paper`（论文）和 `tip`（技巧）。
如果本机已有 `~/.claude/.feishu-webhook`，可以不填 `FEISHU_WEBHOOK_URL`；脚本会自动读取这个文件作为兜底。

先测试飞书通道：

```bash
python3 aihot_feishu_monitor.py --env-file .env --test-send
```

以下轮询命令记录旧版部署方式。使用兼容旧协议的数据源时，首次运行记录基线，避免把历史条目全部发到群里。默认数据源目前在这一步返回 HTTP 404。

```bash
python3 aihot_feishu_monitor.py --env-file .env --once
```

持续运行：

```bash
python3 aihot_feishu_monitor.py --env-file .env --loop
```

要试跑一次真实轮询，可用 `--dry-run`。此模式仍会访问 AI HOT 并更新去重状态；试跑时指定单独的状态文件，以免影响正式监控：

```bash
python3 aihot_feishu_monitor.py --env-file .env --once --dry-run --state-file "$(mktemp -d)/state.json"
```

## 原部署方式：用 launchd 常驻

模板在 `launchd/com.tully.aihot-feishu-monitor.plist.example`。
模板里当前 Python 路径是 `/usr/bin/python3`，使用系统证书链访问 HTTPS，并通过 `-u` 让日志实时写入。

使用前先把 plist 里的项目路径改成你自己的 clone 路径：

- `/Users/tully/01work/aihot-feishu-monitor/aihot_feishu_monitor.py`
- `/Users/tully/01work/aihot-feishu-monitor/.env`
- `/Users/tully/01work/aihot-feishu-monitor`

```bash
mkdir -p ~/Library/LaunchAgents ~/.aihot-feishu-monitor
cp launchd/com.tully.aihot-feishu-monitor.plist.example ~/Library/LaunchAgents/com.tully.aihot-feishu-monitor.plist
# 先编辑 ~/Library/LaunchAgents/com.tully.aihot-feishu-monitor.plist 里的路径
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.tully.aihot-feishu-monitor.plist
launchctl kickstart -k gui/$(id -u)/com.tully.aihot-feishu-monitor
```

查看日志：

```bash
tail -f ~/.aihot-feishu-monitor/monitor.log ~/.aihot-feishu-monitor/monitor.err.log
```

停止：

```bash
launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.tully.aihot-feishu-monitor.plist
```

## 测试

```bash
python3 -m unittest discover -s tests -v
python3 -m py_compile aihot_feishu_monitor.py tests/test_monitor.py
```

## 安全说明

- 不要提交 `.env`、webhook、secret、运行日志或 state 文件。
- 项目默认 `.gitignore` 已排除这些本地运行文件。
- AI HOT 公开 API 要求脚本使用可识别的非浏览器 User-Agent，生产环境请把 `.env` 里的 `AIHOT_USER_AGENT` 改成自己的标识。
