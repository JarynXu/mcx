# LMS 位置接口：CSC-14 与 CSC-15

Rel-20 TS 23.280 V20.5.1（Stage 2）。限 LMC、LMS 与 MC 服务服务器之间的 CSC-14、CSC-15 参考点。

## CSC-14：LMC 上报，LMS 接收

LMS 通过 CSC-14 接收该报告。CSC-14 使用 HTTP-1 和 HTTP-2。（§7.5.2.14；正文两段）

## CSC-15：MC 服务服务器向 LMS 索取位置

MC 服务服务器向 LMS 请求并从 LMS 接收位置信息。（§7.5.2.15；第 1 段第 1 句）

## CSC-15 也用于 LMS 反向查询业务状态

LMS 可取特定 MC Service Group ID 的组动态数据（归属状态），也可取特定功能别名的状态。（§7.5.2.15；第 1 段第 2 句）

## CSC-15：组动态数据订阅／通知走 SIP-2，其余走 HTTP

组动态数据的订阅和通知相关信令通过 SIP-2 传送与路由。CSC-15 的其余信令使用 HTTP-1 和 HTTP-2，向 LMS 查询位置不属于上述 SIP-2 例外。（§7.5.2.15；第 2 段）

## 适用边界

SIP-2 的例外针对组动态数据的订阅和通知，不是位置订阅。本节未给出 Stage 3 的报文、端点地址、部署拓扑或鉴权规则。HTTP-1 和 HTTP-2 是参考点名称，不是 HTTP 协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [Le：LMS 从 3GPP 核心网获取 MC 业务终端位置](core-network-location-service-le.md)
- [位置报告的在网与离网需求](on-off-network-location-reporting.md)
- [功能别名关联多用户时的位置报告需求](functional-alias-location-report-coverage.md)
- [录制系统取位置事件的独立参考点 REC-6](../identity/mcrec-location-and-identity-event-reference-points.md)
