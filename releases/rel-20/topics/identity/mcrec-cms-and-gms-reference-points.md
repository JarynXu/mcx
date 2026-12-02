# MCRec 的 REC-3 与 REC-5：配置、组事件和密钥材料

Rel-20 TS 23.280 V20.5.1。限录制服务器与 CMS、GMS 之间的 Stage 2 参考点。HTTP-1、HTTP-2、SIP-2、SIP-3 是 3GPP 参考点名称，不是协议版本。

## REC-3 连接 CMS 和录制服务器

录制服务器与配置管理服务器（CMS）之间使用 REC-3。 录制服务器通过 REC-3 获取回放服务用户的用户档及其更新。CMS 也通过 REC-3 向录制服务器发送录制目标用户的配置管理相关事件。（§7.5.2.32；first paragraph）

## REC-3 按信令用途分流

REC-3 传送并路由配置相关信令。 与订阅／通知无关的信令须用 HTTP-1 和 HTTP-2。与订阅／通知有关的信令须用 SIP-2 和 SIP-3，其中 SIP-3 用于录制服务器与 CMS 由不同 SIP 核心网服务的情形。（§7.5.2.32；transport and routing paragraph）

## REC-5 连接 GMS 和录制服务器

录制服务器经组管理服务器（GMS）获取或接收录制所需信息。 REC-5 用于取得可解密端到端加密组通信录制的密钥材料，也用于 GMS 向录制服务器发送与录制目标用户和组相关的组管理用户事件。（§7.5.2.37；first paragraph）

## REC-5 使用 HTTP-1 和 HTTP-2

通过 REC-5 交换信息。 须使用 HTTP-1 和 HTTP-2。编辑注指明由 SA3 在 TS 33.180 中规定 REC-5。（§7.5.2.37；transport paragraph、Editor's note）

## 适用边界

两个参考点的注释均将消息的显式发送或转送与经 HTTP 代理提供副本的取舍留给实现，不由 3GPP 规定。编辑注不证明 TS 33.180 已完成 REC-5 的规范化。本页不定义报文、事件交付时序或密钥格式。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [REC-1 回放访问与 REC-2 KMS 安全信息](mcrec-replay-and-key-service-reference-points.md)
- [MCRec 用户档中的录制和回放权限](mcrec-recording-replay-profile-authorizations.md)
- [目标组呼的录制流程](../calls/mcrec-target-group-call-recording.md)
