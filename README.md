# Overlord

后端 / WebRTC / Godot / 网络协议小项目。

这里的仓库都是**个人练习与原型**，不是生产系统。每个项目尽量写清楚：能运行什么、验证过什么、还有哪些没做。

## 项目

- **[ppp-anomaly-lab](https://github.com/frankandocean/ppp-anomaly-lab)** — Python 标准库实现 PPP 类 HDLC 帧封装、转义、CRC-16/X-25 与规则异常检测，附命令行、Web 演示和自动报告。34 个单元测试通过；当前评测中的另一分析器是**离线模拟器，不是 LLM**，真实 LLM 评测尚未开展。
- **[env-monitoring-system](https://github.com/frankandocean/env-monitoring-system)** — Spring Boot 3 + Vue 3 环境监测平台原型：JWT 登录、BCrypt 密码哈希、管理员 / 网格员 / 公众端。暂无自动化测试。
- **[voice-chat-app](https://github.com/frankandocean/voice-chat-app)** — Flask-SocketIO 信令 + WebRTC 语音聊天原型；服务端校验房间与中继目标。公网使用需要自行配置 TURN。
- **[core-echo](https://github.com/frankandocean/core-echo)** — Godot 4 俯视角 Roguelike 战斗原型，带命令行冒烟验证脚本；美术资产为占位或生成内容，许可待确认。
- **[qr-login-tool](https://github.com/frankandocean/qr-login-tool)** — Selenium 截图 + OpenCV / pyzbar 的网页二维码抓取与识别工具（只做识别，不包含自动登录）。

## 技术栈

Python · Java 17 · JavaScript · GDScript · SQL

Spring Boot · MyBatis-Plus · Vue 3 · Vite · Flask · Socket.IO · WebRTC · Godot 4 · Git · Maven

以上仅列项目里实际用过的技术，不代表精通程度。

## 联系

[GitHub](https://github.com/frankandocean) · [lhw221800@gmail.com](mailto:lhw221800@gmail.com)
