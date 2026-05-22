# cc-connect 腾讯云服务器部署记录

## 环境

- 腾讯云轻量应用服务器
- Ubuntu 22.04 LTS
- 普通用户 + sudo 权限，SSH 端口 22
- 本地：Windows 11，CMD 终端连接

## 部署目标

将本机 Windows 上的 cc-connect + Claude Code + 微信机器人 + 定时提醒，全部迁移到云服务器，实现 24 小时在线。

## 部署步骤

### 1. SSH 连接服务器

```bash
ssh ubuntu@<服务器IP>
```

首次连接会提示 `The authenticity of host can't be established`，输入 `yes` 回车。密码输入时不显示字符，直接盲打回车。

### 2. 更新系统

```bash
sudo apt update && sudo apt upgrade -y
```

过程中可能弹出内核升级提示，按 Tab 选中 `<Ok>` 回车。后续还有服务重启选择弹窗，默认勾选即可，直接回车。

### 3. 安装 Node.js

不要用 `apt install nodejs`（Ubuntu 22.04 自带 v12 太旧），用二进制包直接装：

```bash
wget https://nodejs.org/dist/v22.14.0/node-v22.14.0-linux-x64.tar.xz
sudo apt remove -y nodejs
sudo tar -xf node-v22.14.0-linux-x64.tar.xz -C /usr/local --strip-components=1
```

验证：

```bash
/usr/local/bin/node --version  # v22.14.0
/usr/local/bin/npm --version   # 10.9.2
```

### 4. 安装 Claude Code 和 cc-connect

```bash
sudo npm install -g @anthropic-ai/claude-code cc-connect
sudo npm install -g cc-connect@1.3.3-beta.1  # 升级 beta 修复显示 bug
```

验证：

```bash
claude --version    # 2.1.138 (Claude Code)
cc-connect --version # v1.3.3-beta.1
```

### 5. 创建 Claude Code 配置

```bash
mkdir -p ~/.claude ~/.cc-connect ~/project
```

`~/.claude/settings.json`：API 密钥、权限模式、状态行关闭。用 Python 写文件避免 heredoc 卡死：

```python
import json, os
config = {
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.deepseek.com/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "sk-xxx",
    "ANTHROPIC_MODEL": "deepseek-v4-pro[1m]",
    ...
  },
  "permissions": {
    "defaultMode": "bypassPermissions",
    "allow": ["Bash(*)","Read(*)","Write(*)","Edit(*)","Grep(*)","Glob(*)","WebFetch(*)","WebSearch(*)"]
  },
  "skipDangerousModePermissionPrompt": True,
  "effortLevel": "max",
  "statusLine": {"type": "command", "command": "echo -n ''"}
}
with open(os.path.expanduser("~/.claude/settings.json"), "w") as f:
    json.dump(config, f, indent=2)
```

### 6. 创建 cc-connect 配置

`~/.cc-connect/config.toml`：显示静默、上下文指示器关闭、代理指向 Claude Code、工作目录为 `/home/ubuntu/project`。同样用 Python 写入避免 heredoc 编码问题。

### 7. 微信扫码绑定

```bash
cc-connect weixin setup --project my-project
```

终端显示二维码，微信扫码确认。扫码后平台配置（token 等）自动写入 config.toml。

### 8. 补充配置权限

扫码会重置部分配置，需要补回 `admin_from` 和 `allow_from`。

### 9. 设置 systemd 常驻服务

`cc-connect &` 在 SSH 断开后会退出，必须用 systemd：

```bash
sudo tee /etc/systemd/system/cc-connect.service << 'EOF'
[Unit]
Description=cc-connect bridge service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu
Environment="HOME=/home/ubuntu"
ExecStart=/usr/local/bin/cc-connect
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable cc-connect
sudo systemctl start cc-connect
```

验证：`sudo systemctl status cc-connect --no-pager` 应显示 `active (running)`。

### 10. 部署提醒脚本

创建三个 Python 脚本到 `~/.cc-connect/`：

- `water-reminder.py` — 喝水计数 + 发送
- `study-reminder.py` — 检查标记文件 + 发送
- `go-home-reminder.py` — 检查标记文件 + 发送 + 删除标记

脚本用 `subprocess.run(["cc-connect", "send", "-m", msg, "-p", "my-project"])` 直接发消息，不消耗 AI 额度。

### 11. 设置 crontab 定时任务

```bash
(crontab -l 2>/dev/null; echo "*/25 8-21 * * * /usr/bin/python3 /home/ubuntu/.cc-connect/water-reminder.py") | crontab -
(crontab -l 2>/dev/null; echo "*/40 * * * * /usr/bin/python3 /home/ubuntu/.cc-connect/study-reminder.py") | crontab -
(crontab -l 2>/dev/null; echo "30 16 * * * /usr/bin/python3 /home/ubuntu/.cc-connect/go-home-reminder.py") | crontab -
```

### 12. 添加 CLAUDE.md 触发指令

在 `~/project/CLAUDE.md` 中定义触发词，让 AI 听到"我要开始学习了"时创建标记文件，而非展开讨论。

## 踩坑记录

### 坑 1：SSH 连接 "Connection timed out during banner exchange"

**现象**：TCP 端口 22 可达，但 SSH 握手超时。

**原因**：腾讯云安全组未开放 22 端口入站规则。

**解决**：腾讯云控制台 → 云服务器 → 安全组 → 入站规则 → 添加 `SSH(22) 0.0.0.0/0`。

### 坑 2：apt 安装 Node.js 版本过旧

**现象**：`apt install nodejs` 装的是 v12.22.9，npm 报错 `command not found`。

**原因**：Ubuntu 22.04 官方源的 Node.js 版本太旧。

**解决**：从 nodejs.org 下载二进制包，手动解压到 `/usr/local`。

### 坑 3：heredoc 方式写配置文件卡住

**现象**：用 `cat > file << 'EOF' ... EOF` 创建 JSON/TOML 文件时 SSH 终端卡死或乱码。

**原因**：特殊字符（引号、反斜杠）在 heredoc 中需要转义，容易出错。

**解决**：用 Python 写文件，`open().write()` 配合字符串，避免 shell 转义问题。

### 坑 4：Python 路径不匹配

**现象**：crontab 里写 `/usr/local/bin/python3` 找不到。

**原因**：误以为手动安装的软件都在 `/usr/local/bin`，实际 `apt install python3` 在 `/usr/bin/python3`。

**解决**：先用 `which python3` 确认实际路径再写入 crontab。

### 坑 5：微信会话 token 过期

**现象**：`cc-connect send -m "测试"` 返回 `Error: no active session found`。

**原因**：cc-connect 重启后，微信 ilink 的 `context_token` 失效，需要重新握手。

**解决**：在微信里给机器人发一条消息即可激活。

### 坑 6：AI 不理解触发指令

**现象**：发"我要开始学习了"，AI 反问"你想学什么？"而非执行操作。

**原因**：Claude Code 默认把它当作普通对话，需要明确指示。

**解决**：在 `~/project/CLAUDE.md` 中写触发规则，明确要求：遇到特定短语时直接执行 Bash 命令，不要反问、不要展开。

## 常用运维命令

```bash
sudo systemctl status cc-connect    # 查看 cc-connect 状态
sudo systemctl restart cc-connect   # 重启
sudo journalctl -u cc-connect -f    # 实时日志
crontab -l                          # 查看定时任务
crontab -e                          # 编辑定时任务
```

## 与本地 Windows 方案的对比

| 维度 | 本地 Windows | 云服务器 Ubuntu |
|------|-------------|----------------|
| 在线时间 | 电脑开机才在线 | 24 小时 |
| 后台方式 | schtasks 计划任务 | systemd + crontab |
| SSH 连接 | 不需要 | 需要 |
| 编码问题 | PowerShell/CMD 中文乱码 | 无编码问题 |
| 成本 | 电费 | 云服务器月费 |
