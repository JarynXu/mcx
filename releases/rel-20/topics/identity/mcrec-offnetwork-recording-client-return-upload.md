# MCRec：离网录制与回到在网后的上传

Rel-20 TS 23.280 V20.5.1。限 MC 服务 UE 的离网录制客户端功能实体。

## 客户端在两种模式下承担不同任务

描述离网录制客户端的职责。 MC 服务 UE 处于离网模式时，该客户端管理通信的本地日志与录制。该功能实体在在网和离网模式都处于活动状态，任务因模式而异。（§7.4.2.4.5；first paragraph）

## 回到在网时检查并上传离网录制

MC 服务 UE 从离网模式切换到在网模式。 离网录制客户端检查是否有离网期间创建的本地录制；有则通过 REC-8 上传到录制服务器。（§7.4.2.4.5；mode transition and upload paragraph）

## 成功上传后可删除本地录制

本地录制已成功上传。 离网录制客户端可从 MC 服务 UE 删除本地录制。该条未要求成功后必须删除。（§7.4.2.4.5；mode transition and upload paragraph）

## 适用边界

本条将本地存储排除在 3GPP 规范范围外。该功能可放在 UE 的其他功能实体中。本条给出 REC-8 的使用位置，不定义传输协议、重试、确认格式或服务器端留存。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [录制服务器、回放和存储职责](mcrec-recording-and-replay-functional-entities.md)
- [录制配置中的目标与离网条件](mcrec-recording-target-configuration.md)
- [MC 服务服务器向录制服务器传送数据的 REC-4](mcrec-service-recording-reference-point.md)
