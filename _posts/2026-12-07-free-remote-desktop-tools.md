---
layout: post
title: 远程操控软件推荐
date: 2026-12-07
categories: featured
---

6 款 GitHub 上的开源远程操控工具，免费、开源，覆盖日常办公、游戏串流和 AI 操作电脑这几种用法。先说明一句：除了 CrossDesk 外，其余 5 个都是近期刚起来的新项目，Star 数还不高。

### CrossDesk

**项目地址：[https://github.com/kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)**

12.1k Star。轻量跨平台远控，Windows、macOS、Linux 全覆盖，还有 Android、iOS 和 Web 端，浏览器打开网页就能控，不用装客户端。文件互传、H.264/H.265 硬件编码、多显示器切换、DeskHub 多机统一管理，还支持 MCP 接入 AI Agent。局域网 IP 可直连，也能自建信令与 TURN 服务。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/crossdesk.png)

### NexaDesk

**项目地址：[https://github.com/dollarkillerx/NexaDesk](https://github.com/dollarkillerx/NexaDesk)**

100 Star，AGPL-3.0。为 AI Agent 操作电脑优化的新一代远控，Windows 和 macOS 被控，浏览器或另一台电脑控制。HEVC/H.264 硬件编码，低延迟；最多 4 人同时接入同一台 Mac；内置 MCP，可对接 Claude Code、Codex。支持双向 TLS、设备配对加密，AI 操作前需被控端许可。注意：Linux 暂无被控端。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/nexadesk.png)

### Remote Control

**项目地址：[https://github.com/Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control)**

149 Star，AGPL-3.0。Windows 被控，单文件 EXE 免安装免注册，复制连接码就能秒连。最高 4K/144FPS，4:4:4 无损文字显示、24-bit 无损音频；隐私黑屏、虚拟显示器，没接显示器也能远程办公；支持 Xbox 手柄、安卓触控；内置 CLI 与 AI Skill，可接 Claude Code 跨设备操作。注意：被控只支持 Windows 10/11，没有官方公共中继。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/remote-control.png)

### PiuLink

**项目地址：[https://github.com/ATIpiu/PiuLink-Community](https://github.com/ATIpiu/PiuLink-Community)**

268 Star。主打桌面串流和游戏串流，兼容 Moonlight 客户端，手机、平板、电视或另一台电脑都能接 Windows 主机玩 3A。客户端覆盖 Windows、Android、iOS、iPadOS、macOS、Linux、鸿蒙；支持手柄、触控、键鼠，文件互传、麦克风回传，安卓端还有 SSH 终端。注意：没有官方音视频中转，邀请连接还在测试，恶劣网络下可能打洞失败。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/piulink.jpg)

### 轻舟远程

**项目地址：[https://github.com/sqdcz/qingzhou-remote](https://github.com/sqdcz/qingzhou-remote)**

36 Star，AGPL-3.0。Rust + egui 做的轻量远控，Windows/Linux 桌面端 + Android 控制端 + 独立服务端，P2P 优先直连，失败自动切中继。信令、中继、管理后台全部开源可自建，服务端支持 systemd 一键部署，百元小鸡也能搭。还有无线副屏、远程 Shell、端口转发、网页投屏。作者承诺短期内不考虑商业化。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/qingzhou-remote.png)

### DD远程

**项目地址：[https://github.com/ybblab/DD-Remote](https://github.com/ybblab/DD-Remote)**

111 Star，Apache-2.0。反向远控：从电脑、平板或另一部手机远程操控安卓手机上的应用。靠虚拟显示器技术，App 在独立虚拟屏里运行，手机物理屏幕保持锁屏；免 Root，可用无线调试或 Shizuku 授权；应用白名单；局域网直连、WebRTC 点对点，内置 Tailscale。注意：被控要 Android 13 以上，初次使用要做系统调试授权，不是即装即用。

![](https://cdn.jsdelivr.net/gh/kirie229/picgo-images-hosting@main/dd-remote.png)

怎么选：日常办公、传文件，优先 CrossDesk 和轻舟远程；要画质、高刷、游戏串流，试 Remote Control 和 PiuLink；想让 AI 帮你操作电脑，NexaDesk 和 Remote Control 都内置了 MCP。
