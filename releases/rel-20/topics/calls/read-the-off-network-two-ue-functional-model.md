# 离网时，两台终端各有哪些客户端？两条连线表示什么？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§7.3.2 的功能模型画了 UE1 和 UE2。先看每台终端框里有哪些功能，再按图例读两台终端之间的线。

## 两端的应用面都画了业务、配置、组管理和离网录制客户端

要定位图 7.3.2-1 中任一台终端的应用面（Application plane）。

UE1 和 UE2 各自的应用面都包含 MC 业务客户端（图中标作 MC service client(s)）、配置管理客户端、组管理客户端，以及离网录制客户端。这四类框是终端里的功能，不是通信依次经过的四站。（§7.3.2；图 7.3.2-1：UE1、UE2 各自的 Application plane 边界及四类客户端标签）

## 信令用户代理在信令控制面；跨终端的两条线按媒体、信令区分

区分图中终端内部的平面与跨终端连接的图例。

每台终端的信令控制面（Signalling control plane）内都有信令用户代理客户端（Signalling user agent client）。两台终端的外框之间，绿线标为媒体（Media），红线标为信令（Signalling）。两条线都接在终端外框上，没有画到某一对客户端；不能把红线直接读成两个特定内部功能之间的接口。（§7.3.2；图 7.3.2-1：两个 Signalling control plane 框、终端外框之间的连线及 Media／Signalling 图例）

## 要查某项业务怎样离网运行，转到该业务的技术规范

问题从“模型有哪些功能”变为“某项 MC 业务离网时怎样工作”。

本节明确把各项 MC 业务的离网行为说明放在对应的业务技术规范中。例如，要判断离网 MCPTT 的话权申请未获准时怎样提示用户，应查 MCPTT 条款，而不是从图 7.3.2-1 的红线推算。（§7.3.2；图 7.3.2-1 后的末段：具体业务的离网说明位于对应 MC 业务 TS）

## 适用边界

图 7.3.2-1 不是消息时序图。它没有给两条线标参考点编号，也没有指定报文、方向或先后顺序；图中画出录制客户端，不表示每次离网通信都会被录制。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [转到架构视图：区分终端间通信与离线配置、组管理](../identity/off-network-ue-and-common-services.md)
- [查离网录制客户端的职责，以及回到在网后怎样处理本地录制](../identity/mcrec-offnetwork-recording-client-return-upload.md)
- [查业务要求实例：离网 MCPTT 话权未获准时，组呼与私呼应提示什么](off-network-floor-request-outcomes.md)
- [查应用面、信令控制面与承载的职责](../identity/separate-application-signalling-and-common-services.md)
