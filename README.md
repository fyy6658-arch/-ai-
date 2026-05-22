# 服务器部署 AI 经验

cc-connect + Claude Code 服务器部署经验记录，包含本地 Windows 配置和腾讯云 Ubuntu 部署的完整踩坑笔记。

## 文档列表

| 文档 | 内容 |
|------|------|
| [cc-connect安装配置记录.md](./cc-connect安装配置记录.md) | Windows 本地安装 cc-connect + 微信机器人配置，含 5 个踩坑记录 |
| [腾讯云部署cc-connect记录.md](./腾讯云部署cc-connect记录.md) | 腾讯云 Ubuntu 服务器完整部署流程，含 6 个踩坑记录 |

## 技术栈

- **Claude Code** — AI 编程助手
- **cc-connect** — 微信/钉钉等 IM 桥接工具
- **微信 ilink** — 微信个人号接入平台
- **腾讯云轻量应用服务器** — Ubuntu 22.04 LTS

## 快速参考

### 本地 Windows 常用命令

```cmd
schtasks /run /tn cc-connect     # 启动
schtasks /end /tn cc-connect     # 停止
schtasks /query /tn cc-connect   # 查看状态
```

### 云服务器常用命令

```bash
sudo systemctl status cc-connect    # 查看状态
sudo systemctl restart cc-connect   # 重启
sudo journalctl -u cc-connect -f    # 实时日志
crontab -l                          # 查看定时任务
```

### 微信聊天命令

| 命令 | 作用 |
|------|------|
| `/new [名字]` | 新建会话 |
| `/list` | 查看会话列表 |
| `/switch <id>` | 切换会话 |
| `/quiet` | 切换思考过程显示 |
| `/mode [name]` | 切换权限模式 |
| `/stop` | 停止当前执行 |
| 回复 `允许` | 批准工具请求 |
| 回复 `允许所有` | 自动批准后续工具请求 |

## 踩坑速查

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| PowerShell 禁止运行脚本 | 执行策略限制 | 用 CMD 代替 |
| 工作目录路径格式错误 | Unix 路径在 Windows 不识别 | 用 `C:\Users\...` 格式 |
| SSH 连接超时 | 安全组未开放 22 端口 | 腾讯云控制台添加入站规则 |
| Node.js 版本过旧 | apt 源版本太老 | 从 nodejs.org 下载二进制包 |
| heredoc 写配置卡死 | 特殊字符转义问题 | 用 Python 写文件 |
| 微信 token 过期 | cc-connect 重启后失效 | 在微信里发一条消息激活 |
