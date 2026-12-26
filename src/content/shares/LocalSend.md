---
title: "LocalSend-跨设备传文件，简单到不需要说明书"
description: "还在为 iPhone 和 Windows 之间传张照片翻数据线，或者被微信压缩画质、网盘限速折腾到没脾气吗？只要两台设备在同一个 Wi-Fi 下，LocalSend 点几下就传完了。"
pubDate: "Dec 26 2026"
tags: ["tool", "file-transfer"]
---

## 1. 项目链接

> 官网：https://localsend.org/zh-CN  
> GitHub：https://github.com/localsend/localsend  
> 协议文档：https://github.com/localsend/protocol  
> LocalSend 完全免费开源（Apache 2.0），无广告、无追踪、无需注册账号，安装即用。建议从应用商店或包管理器下载，因为应用本身不带自动更新。


## 2. 功能推荐

### a. 跨设备：全平台互通，让文件不被系统所困

LocalSend 覆盖 **Windows、macOS、Linux、Android、iOS、Fire OS**，是少数真正把“跨平台”做到不留死角的传输工具。iPhone 给 Windows 传视频、安卓给 Mac 扔文件、Linux 和手机之间同步，不需要先确认对方“属于哪个生态”。

tips：**两台设备必须在同一个 Wi-Fi 或局域网下**，而且得在同一个网段。AP 隔离、访客网络、VPN 或跨子网都可能让设备互相不可见。它解决的是“近距离跨设备”的问题，不是“远程跨网络”的问题。

### b. 简单快捷：安装、打开、点击

LocalSend 的界面没有多余的东西。主界面只有三个选项：**发送、接收、设置**。没有注册，没有登录，没有加好友，没有扫码配对。

设备发现是自动的：打开软件后，同一局域网内的其他 LocalSend 设备会直接出现在列表中，不需要手动输入 IP 或搜索设备。

传输走**本地 HTTPS 加密**，数据不经过任何第三方服务器。文件只存在于局域网里，没有云端中转，也没有上传下载的中间环节。

![image](assets/LocalSend-6dsf38fs.png)

## 3. 总结

LocalSend 的定位非常清晰：**把你手上的文件，用最便捷安全的方式传递到另一台设备上**。

如果你受够了数据线、网盘限速和“仅限同品牌”的互传，又恰好需要频繁在手机、电脑、平板之间倒腾文件，LocalSend 值得放进每台设备的应用列表里。