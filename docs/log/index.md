# 📚 学习日志

> 按日期记录每天学到的内容，方便季度回顾与总结。
> 每篇开头都有「今日学习清单」，快速浏览当日要点。

---

## 2026 年 · 8 月

### 08-13 · 软件包与代理入门

> 从 Linux 软件包入门到代理配置的系统课程。

- [课程总览](../course/index.md)
- [第 1 课 · Linux 软件包入门](../course/01-package.md)
- [第 2 课 · 动手安装实战](../course/02-install-practice.md)
- [第 3 课 · 为什么要用代理](../course/03-proxy-basics.md)
- [第 4 课 · Clash Party 配置指南](../course/04-clash-party.md)
- [第 5 课 · DNS 覆写是什么](../course/05-dns-override.md)
- [第 6 课 · 常见问题排查手册](../course/06-troubleshooting.md)

### 08-14 · ChatGPT 解锁记

> 机场节点被 OpenAI 屏蔽 → 购买住宅 IP → 链式代理 → 四台设备全部打通。

- [2026-08-14 · ChatGPT 解锁记：住宅 IP 链式代理](2026-08-14.md)

### 08-15 · Codex CLI 工程学习

> 把 Codex CLI 从“会聊天的终端”用成“可验证的工程搭档”。

- [2026-08-15 · Codex CLI：从命令到工程闭环](2026-08-15.md)
- [打开 Codex CLI 交互式工作台](../codex-cli/)

### 08-18 · 工具链探索日

> 上午 dsh：Linux 工具链、GitHub 用法、故障排查、systemd、Obsidian、API 配置；下午 Docker：安装引擎、第一个容器、隔离原理。

- [2026-08-18 · 工具链探索：DeepSeek Harness 与 Docker 入门](2026-08-18.md)

### 08-19 · Docker 进阶

> Docker 主干一日通关：生命周期、数据、端口、网络、Dockerfile、Compose、Registry、云服务器 + 15 个坑的完整教训清单。

- [2026-08-19 · Docker 基础主干与工程入门](2026-08-19.md)

### 08-22 · Docker 全链路与补强

> 上午 Windows Docker Desktop 全链路实战（WSL 2 / 镜像源 / HTTP Registry / nginx 排错证据链）；下午 Docker 概念补强（history/inspect、ENV/ENTRYPOINT、两电脑模拟云部署、ROS/GPU 结合毕设）。

- [2026-08-22 · Docker 全链路实战与概念补强](2026-08-22.md)
- [Docker 主题知识库](../docker/index.md)

---

## 2026 年 · 9 月

### 09-10 · Chrome 无法登录 Google 账号排查记

> 一个登录问题拆出四个独立根因（深信服拦截 / Cookie / 扩展 / 数据中心 IP 风控）；把路由细化成「Google/AI 走住宅、其余走便宜节点」，落地到五台设备，并搞懂策略组与「梯子抽风先查节点」。

- [2026-09-10 · Chrome 无法登录 Google 账号排查记](2026-09-10.md)

### 09-14 · Clash Party 规则工程：换机场 + 全量分流

> 旧覆写残留导致新机场导入失败 → 重写 JS 覆写：动态匹配节点、29 个 mrs 规则集分六类、导入前用真实 mihomo 内核校验、合并重叠总开关、美区 Apple 走家宽；用临时内核 + 换出口 IP 的对照实验定位 ping0.cc 被目标站拉黑。同日把同一套分流落地到五台设备（Clash Party×3 / FlClash / Shadowrocket），踩过 FlClash「覆写≠自由 JS」与「proxy-providers 拉取失败」、Shadowrocket「换机场节点名失效」三个跨端坑。

- [2026-09-14 · Clash Party 规则工程：换机场 + 全量分流](2026-09-14.md)

## 2026 年 · 11 月

### 11-21 · Claude 防封环境 Day 1

> 网络防漏全链路（白名单分流 + TUN + 断网防火墙）→ 指纹浏览器 100% 真实度 → 本机痕迹清理 → 新号注册与养号纪律。

- [2026-11-21 · Claude 防封环境：从网络到账号的完整搭建](2026-11-21.md)

### 11-23 · AI 工具链实战与更新排错

> Antigravity 服务级封禁与买号隐藏雷；Clash Party 2.0.5 更新引入的 DNS 覆写守卫与覆写回退的源码级修复；「意外关闭」误报的泄漏排查证据链。

- [2026-11-23 · AI 工具链实战：Antigravity 风控、客户端更新与防封环境排错](2026-11-23.md)

### 11-30 · 新 VPS 迁移实战

> 旧 VPS 失效后的迁移过程与当时的排错记录。旧自检和部分恢复方法已由同日后续复核更正。

- [2026-11-30 · 新 VPS 迁移实战：从断线到全链路重建](2026-11-30.md)

### 11-30 · 安全加固与泄漏检查

> 保持原 VPS 与住宅出口，修复管理员脚本权限、控制接口、断网保护和维护工具；实测浏览器出口与 DNS / WebRTC，并说明国内直连仍会暴露国内公网 IP 的边界。

- [2026-11-30 · 代理环境复核：安全加固与泄漏检查](2026-11-30-review.md)

## 2026 年 · 12 月

### 12-02 · RustDesk 自建实战

> 用阿里云接入 Linux、Windows 和 iPhone。从手机上的「直接连接」和云端的 `got paired` 日志，看清设备什么时候直连、什么时候经过中继。

- [2026-12-02 · RustDesk 自建实战：三台设备怎样找到彼此](2026-12-02.md)

### 12-05 · Ubuntu 打印排障与 Wi-Fi Direct

> 用 iPhone 对照测试校园网，查清文件卡在哪个 CUPS 队列，最后在出纸托盘核对测试页编号。顺着连接方向回看 NoMachine 和 ROS 小车。

- [2026-12-05 · 在 Ubuntu 上追踪一张 A4 测试页](2026-12-05.md)
