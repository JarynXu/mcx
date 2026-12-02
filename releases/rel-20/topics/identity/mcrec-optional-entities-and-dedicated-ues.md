# MCRec 部署：录制实体可选，管理与回放可独立于业务客户端

Rel-20 TS 23.280 V20.5.1。限 MC 系统功能模型中的录制实体可选性，以及录制管理和回放 UE 的部署方式。

## 录制与回放实体不是启用 MC 服务的前提

判断 MC 系统是否需要部署录制。 录制服务器、录制管理客户端、回放客户端、离网录制客户端和大容量存储均为可选实体，不是启用 MC 服务所必需。（§7.3.1.2；NOTE 2）

## 没有 MC 业务客户端的设备也可承担管理或回放

录制管理或回放功能放在不含 MCPTT、MCData、MCVideo 客户端的设备。 §7.3.1.2 注 2 允许这类设备用 EPS 以外的通信网络连接通用服务核心（CSC）及录制服务器。§7.3.1.3 说明这类 UE 仍需要一组最小的 MC 公共功能。（§7.3.1.2、§7.3.1.3；NOTE 2、opening paragraphs）

## 管理客户端与回放客户端可放在同一 UE

选择录制管理和回放客户端的部署位置。 两个 UE 模型只是示例；注释说明也可在同一 UE 实现录制管理客户端和回放客户端。（§7.3.1.3；example introduction and NOTE）

## 适用边界

可部署在非 MC 服务 UE 不代表没有 MC 公共功能、没有认证要求或与服务器断开。两个 UE 模型是示例；本页不列图中的完整接口，也不把部署许可当成用户已获得录制或回放权限。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [各录制与回放实体的职责](mcrec-recording-and-replay-functional-entities.md)
- [录制管理和回放 UE 的初始配置](mcrec-replay-ue-bootstrap-data.md)
- [录制与回放权限配置](mcrec-recording-replay-profile-authorizations.md)
