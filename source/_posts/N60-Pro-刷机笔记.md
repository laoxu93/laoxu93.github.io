---
title: N60 Pro 刷机笔记
date: 2026-12-04 08:00:00
tags:
  - N60 Pro
  - ImmortalWrt
  - 刷机
categories:
  - 路由器
---

> 本文是准备篇：固件已经编好并发布了，但还没刷机。保留配置还是全新安装还没定，等定了再补实测步骤。

## 手里的东西

- 路由器：Netcore N60 Pro，局域网地址 `192.168.6.1`
- 固件：ImmortalWrt，版本 `n60pro-immortalwrt-20261122`
- 升级文件：`immortalwrt-mediatek-filogic-netcore_n60-pro-squashfs-sysupgrade.itb`（约 39.9 MB）
- 同版本还有 recovery 镜像、preloader、uboot 和 `sha256sums`
- 仓库：[laoxu93/n60pro-firmware](https://github.com/laoxu93/n60pro-firmware)

## 刷之前要定的事

- [ ] 保留现有配置，还是全新安装
- [ ] 刷前备份现有配置和 OpenClash 配置
- [ ] 核对 `sha256sums`，确认升级文件没下坏

## 刷机步骤（待实测后补）

1. 浏览器打开 `192.168.6.1`，进 LuCI
2. 系统 → 备份 / 升级，上传 sysupgrade 文件
3. 等路由器重启，重新打开 `192.168.6.1` 验证版本

## 现在路由器上在跑的东西

| 项目 | 状态 |
| --- | --- |
| Cloudflare 优选 IP 测速 | 每天 07:00 和 16:00，路由器先测 |
| OpenClash | GEO 库已更新，每周一 00:00 自动更新 |
| Cloudflare Tunnel | 2026-11-25 下午起断开，未恢复 |
