# cc-connect 安装与配置记录

## 环境

- Windows 11 Home China
- Node.js v24.15.0, npm 11.12.1
- Claude Code v2.1.131
- cc-connect v1.3.3-beta.1
- 平台：微信个人号 (Weixin ilink)
- 项目目录：C:\Users\Asus\Desktop\claude code整理

## 安装步骤

### 1. 安装 cc-connect

```cmd
npm install -g cc-connect
```

### 2. 创建配置

配置目录：`C:\Users\Asus\.cc-connect\`

```cmd
mkdir -p %USERPROFILE%\.cc-connect
```

### 3. 微信扫码连接

```cmd
cc-connect weixin setup --project my-project
```

用微信扫描终端显示的二维码，扫码后配置自动写入。

### 4. 后台运行（计划任务）

nssm 不可用（SERVICE_PAUSED），改用 Windows 计划任务：

```cmd
schtasks /create /tn "cc-connect" /tr "C:\Users\Asus\AppData\Roaming\npm\cc-connect.cmd" /sc onlogon /rl HIGHEST /f
schtasks /run /tn cc-connect
```

常用命令：

```cmd
schtasks /run /tn cc-connect     # 启动
schtasks /end /tn cc-connect     # 停止
schtasks /query /tn cc-connect   # 查看状态
```

## 踩坑记录

### 坑 1：PowerShell 执行策略禁止运行脚本

**错误**：`cc-connect.ps1 cannot be loaded because running scripts is disabled`

**解决**：用 CMD 代替 PowerShell。

### 坑 2：工作目录路径格式错误

**错误**：`chdir /c/Users/Asus/Desktop/claude code整理: The system cannot find the path specified`

**原因**：`/c/Users/...` 是 Unix 风格路径，Windows 原生程序不认识。

**解决**：config.toml 中 work_dir 必须用 Windows 路径格式：

```toml
work_dir = "C:\\Users\\Asus\\Desktop\\claude code整理"
```

### 坑 3：allow_from 和 admin_from 格式

**错误**：用 TOML 数组格式导致解析失败或设置不生效。

```
Error: parse config: incompatible types: TOML value has type []any; destination has type string
```

**解决**：

- `allow_from` 放在平台级别 `[projects.platforms.options]`，值为字符串
- `admin_from` 放在项目级别 `[[projects]]` 下，值为字符串

正确写法：

```toml
[[projects]]
name = "my-project"
admin_from = "o9cq809Mip9hTlIPlZvJM0wBt0OQ@im.wechat"

[projects.platforms.options]
allow_from = "o9cq809Mip9hTlIPlZvJM0wBt0OQ@im.wechat"
```

用户 ID 从 cc-connect 的运行日志中获取（发条微信消息即可看到）。

### 坑 4：回复中显示工作目录和上下文百分比

**错误**：微信回复中出现 `*~/Desktop/claude code整理*` 和 `[ctx: ~14%]`。

**原因**：

- `*~/Desktop/...*` 是 Claude Code 状态行，由 `~/.claude/settings.json` 的 `statusLine` 控制
- `[ctx: ~X%]` 是 cc-connect 的上下文指示器，由 `show_context_indicator` 控制
- v1.3.2 中 `mode = "quiet"` 的静默路径存在已知 bug，无法完全隐藏这些信息

**解决**：

1. 升级到 beta 版本：

```cmd
npm install -g cc-connect@1.3.3-beta.1
```

2. 在 `~/.claude/settings.json` 中禁用状态行：

```json
"statusLine": {
  "type": "command",
  "command": "echo -n ''"
}
```

3. 在 config.toml 中配置 display 并关闭上下文指示器：

```toml
[display]
thinking_messages = false
thinking_max_len = 0
tool_messages = false
tool_max_len = 0

[[projects]]
name = "my-project"
show_context_indicator = false

[projects.display]
thinking_messages = false
thinking_max_len = 0
tool_messages = false
tool_max_len = 0
```

### 坑 5：nssm 注册 Windows 服务失败

**错误**：`Unexpected status SERVICE_PAUSED in response to START control`

**原因**：cc-connect 不适合以 nssm Windows 服务方式运行。

**解决**：改用 `schtasks` 计划任务（见上方第 4 步）。

## 最终配置文件

### C:\Users\Asus\.cc-connect\config.toml

```toml
language = "zh"

[display]
thinking_messages = false
thinking_max_len = 0
tool_messages = false
tool_max_len = 0

[log]
level = "info"

[[projects]]
name = "my-project"
admin_from = "o9cq809Mip9hTlIPlZvJM0wBt0OQ@im.wechat"
show_context_indicator = false

[projects.display]
thinking_messages = false
thinking_max_len = 0
tool_messages = false
tool_max_len = 0

[projects.agent]
type = "claudecode"

[projects.agent.options]
work_dir = "C:\\Users\\Asus\\Desktop\\claude code整理"
mode = "default"

[[projects.platforms]]
type = "weixin"

[projects.platforms.options]
token = "xxxxxxxxxxxxxxxxxxxxxxxx"
base_url = "https://ilinkai.weixin.qq.com"
account_id = "xxxxxxxxxxxxxxxx"
allow_from = "o9cq809Mip9hTlIPlZvJM0wBt0OQ@im.wechat"
```

### C:\Users\Asus\.claude\settings.json（关键新增项）

```json
"statusLine": {
  "type": "command",
  "command": "echo -n ''"
}
```

## 微信聊天常用命令

| 命令 | 作用 |
|------|------|
| `/new [名字]` | 新建会话 |
| `/list` | 查看会话列表 |
| `/switch <id>` | 切换会话 |
| `/current` | 当前会话信息 |
| `/history [n]` | 查看历史消息 |
| `/quiet` | 切换思考过程显示 |
| `/mode [name]` | 切换权限模式 |
| `/dir [path]` | 切换工作目录 |
| `/stop` | 停止当前执行 |
| `/help` | 显示所有命令 |
| 回复 `允许` | 批准工具请求 |
| 回复 `允许所有` | 自动批准后续工具请求 |
