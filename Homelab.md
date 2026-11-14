---
tags: [Homelab, Note]
created: 2026-10-30 17:30
---

# Homelab

> 自建服务、虚拟化、家庭服务器相关的概念与选型笔记。
> 已有落地实践见 [[UZ801 V3.0 Debian Installation Guide]]、[[Serv00 Alist Deploy]]。

## PVE All In One (AIO)

### 概念

- **Proxmox VE (PVE)**：开源虚拟机管理平台，Debian 基底，底层用 KVM（全虚拟化）+ LXC（容器）。
- **AIO (All In One)**：把软路由、NAS、Home Assistant、甚至 Windows 全部塞进这一台物理机里跑。

### 核心优势

- **资源榨干**：一台机器当多台用，省电、省空间。
- **快照保命**：折腾系统前打个快照，搞崩了一键回滚，非常适合喜欢折腾的人。

### 致命风险（劝退点）

- **All In Boom**：底层 PVE 一旦崩了，全家的网、智能家居、存储全部瘫痪。单点故障，没有退路。
- **门槛极高**：需要懂 CPU 虚拟化、网卡直通（PCIe Passthrough）、硬盘直通、内存分配策略。
- **硬件要求高**：对网卡（必须多网口）和内存（通常 16G 起步）要求很高。

### 我的硬件判断

- **NEC8 小主机**：极大概率带不动完整的 AIO —— 单网口、内存上限有限，不满足多网口 + 16G 起步的硬门槛。
- → 结论：若要做完整 AIO，需另购硬件；当前暂列观望，不投入。

### 出处

- 抖音视频：https://v.douyin.com/8k6RYztnQig/

---

## 待补充

- [ ] Docker 与 LXC 的取舍（什么服务放容器、什么放虚拟机）
- [ ] PCIe 网卡直通的具体配置步骤
- [ ] 硬盘直通（HDD/SSD Passthrough）的几种方案对比
- [ ] 内存分配策略：宿主机预留多少、各虚拟机怎么分
- [ ] 与现有设备的关系：UZ801（已刷 Debian 当服务器）、Serv00（云端 AList）
