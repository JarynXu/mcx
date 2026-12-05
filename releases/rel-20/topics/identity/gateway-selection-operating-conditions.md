# 非 3GPP 设备该换一个 MC 网关，还是重连原网关？

Rel‑20 TS 23.280 V20.5.1（Stage 2）资料性附录 D。非 3GPP 设备可以改连另一台 MC 网关终端（MC gateway UE），也可以重连原网关。这是两个选择，不是先后步骤。

## 可以改连另一台，也可以重连同一台

非 3GPP 设备选择或使用 MC 网关时。

设备可以综合多项运行条件决定连哪台网关。例如，另一台网关对所请求业务的运行条件更好，可以改连它；也可以隔一段时间再连原网关。两者都是例子，不要求每次遇到问题都换网关。（§D.1；General 中 operating conditions 段与紧随其后的两个连接例子）

## 容量：看已连接的 MC 客户端数

已连接到网关的 MC 客户端数达到上限时。

网关可能无法再允许非 3GPP 设备连接。条文说的是已连客户端数，不是已连设备数；达到上限后的措辞是“可能无法”，不是“必须拒绝”。（§D.2；MC gateway UE capacity limits 段：connected MC clients、might not be able）

## 接入拥塞：优先待遇不等于不受接入限制

3GPP 接入拥塞时，区分网关的优先待遇与服务接入网给出的接入限制。

网关可利用特殊接入类别或接入身份；优先接入取决于分配给网关的接入控制类别或接入身份，其签约允许所需通信获得优先待遇。服务接入网仍可向包括网关在内的 UE 指示适用接入类别限制（Access Class Barring）；网关可以把这项指示传给非 3GPP 设备。优先待遇不是豁免，转告限制也不是每次都必须做。（§D.2；3GPP access congestion 下分别说明优先待遇及 Access Class Barring 指示的两段）

## PLMN 重选：要看运营商、漫游和监管条件

考虑重新选择公众陆地移动网络（PLMN）时。

PLMN 重选取决于运营商策略、漫游协议，以及国家或地区的监管要求。这里谈的是选哪个移动网络，不是要求非 3GPP 设备换一台网关。（§D.2；PLMN reselection 段列出的三个依据）

## 网络状态：网关可转告已知能力，不承诺业务质量

网关已取得有关 EPS 或 5GS 能力的网络状态信息时。

网关可以把信息传给相应的非 3GPP 设备，由设备进一步处理。例如，可以据此判断能否为 MC 客户端提供所请求的业务服务质量（QoS）。传递能力信息不等于已提供该 QoS。（§D.2；Network status information 段：状态信息可用的前提、可转给的设备和 requested QoS 例子）

## 适用边界

附录 D 列举可参考的运行条件，没有规定选择算法、排序、切换阈值或重试间隔，也不保证换网关或重试就能接通。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [先分清非 3GPP 设备、MC 客户端和网关各在哪一侧](mc-gateway-ue-access-and-client-placement.md)
- [对照 Stage 1 对“用户可选网关”和“同一业务使用几个网关”的要求](../calls/gateway-mcx-ue-access-and-service-selection.md)
- [选到网关之后，查两种客户端托管模式的 IP 路径](gateway-ue-client-ip-association-and-framed-routing.md)
