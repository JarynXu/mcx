# 非 3GPP 设备经网关接入，是否要求主系统和伙伴系统共享管理配置？

Rel‑20 TS 23.280 V20.5.1（Stage 2）。§5.2.13 约束面向非 3GPP 设备的 MC 网关 UE；§5.2.14 约束互联系统。终端接入能力和系统间共享配置不是同一项要求。

## 接入能力由网关 UE 提供，不取决于设备是否运行客户端

MC 业务用户使用非 3GPP 设备；设备可以运行 MC 客户端，也可以不运行。

MC 网关 UE 必须提供能力，让这样的用户访问一项或多项 MC 业务。义务落在网关 UE，不是要求设备自己运行客户端，也不是保证用户已获每项业务授权。（§5.2.13；唯一正文段：shall provide the capabilities；设备是否承载客户端；一项或多项业务）

## 共享管理类配置是系统可选能力，不是网关 UE 的接入义务

对象是互联的主 MC 系统和伙伴 MC 系统之间的管理类配置。

MC 系统可以支持双方共享管理类配置（may support）。本条不要求每个互联系统都支持共享，也没有说双方一互联就会自动同步配置。（§5.2.14；唯一正文段：主系统与伙伴系统、administrative configurations、may support）

## 适用边界

这两条没有把跨系统共享配置列为网关接入的前提，也没有指定设备到网关的本地协议、由哪一方发起配置交换，或配置何时生效。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [查客户端实际运行在哪里，以及两种部署下网关 UE 各做什么](mc-gateway-ue-access-and-client-placement.md)
- [查跨系统共享管理类配置时，如何通知用户并取回待处理请求](acm-pending-request-notification-and-retrieval.md)
- [查管理类配置管理（ACM）的客户端、服务器和 MC 网关服务器分别接在哪个参考点；不要把网关服务器当成网关 UE](acm-interconnection-reference-points.md)
