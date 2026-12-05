# 主系统、当前服务系统和伙伴系统怎么区分？三个“网关”又各在哪里？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§3.1 选读：按“谁定义用户档、谁正提供业务、组定义在哪”判断系统角色；按“接入设备还是连接两个 MC 系统”区分网关。

## 主系统看用户档的定义位置，伙伴系统看它依据谁的用户档提供业务

要区分同一 MC 业务用户的主系统（Primary MC system）与伙伴系统（Partner MC system）。

定义这名用户的 MC 业务用户档的系统是主系统。伙伴系统是与之协作、依据该用户在主系统定义的用户档向其提供 MC 业务的系统。迁移（Migration）指用户直接从伙伴系统取得 MC 业务；这不改变“主系统”一词的判定依据。（§3.1；Primary MC system、Partner MC system、Migration 三个词条）

## 当前服务方看谁正在提供业务，不是又多了一套系统

要标明当前向 MC 用户提供业务的系统，或向其某个 MC 业务客户端提供业务的服务器。

Serving MC system 是正在向用户提供 MC 业务的系统。用户由主系统服务时，主系统就是当前服务系统；用户迁入伙伴系统并由其服务时，该伙伴就是当前服务系统。Serving MC service server 是向客户端提供该业务的服务器：每项 MC 业务有一个这样的服务方，可以是主系统的业务服务器，也可以是用户迁入的伙伴系统的业务服务器。（§3.1；Serving MC service server 及注 1（每项业务一个）；Serving MC system 及注 2（主系统或用户迁入的伙伴系统））

## 组的归属看组定义在哪，不看某一成员的用户档在哪

问题的对象是一项组业务，而不是某个用户。

MC service group home system 是定义该组的系统。MC service group host MC service server 是在某个 MC 系统中为该组的一项特定 MC 业务提供集中支持的服务器。前者指系统和组定义，后者指服务器和业务职责；用户的主系统则按用户档判断。（§3.1；MC service group home system、MC service group host MC service server、Primary MC system 三个词条）

## MC gateway UE 是让非 3GPP 设备接入 MC 业务的终端

设备要连接到 MC 网关终端（MC gateway UE）以使用 MC 业务。

MC gateway UE 是具备接入功能的 UE。设备面向该网关使用的接入方式不由 3GPP 规定；其中一部分设备可以自己运行 3GPP 定义的 MC 客户端。不能从“非 3GPP 设备”推出设备上必定有或必定没有 MC 客户端。（§3.1；MC gateway UE、Non-3GPP device 两个词条；后者限定为 a subset）

## GW Server 在网关终端上，GW Client 在非 3GPP 设备上

MC 客户端运行在非 3GPP 设备上，需要区分两端的网关功能。

GW Client 位于非 3GPP 终端；GW Server 位于 MC gateway UE。两者为设备上的 MC 客户端支持位置管理和 MBMS 传输。这里的 Server 是终端上的功能，不是两个 MC 系统之间的服务器。（§3.1；GW Client、GW Server 两个词条：residing on 的位置、location management 与 MBMS transmission）

## MC gateway server 做跨信任域的拓扑隐藏，不是前述 GW Server

MC 系统与位于不同信任域的伙伴系统进行 MC 业务互联。

MC gateway server 是为这种互联隐藏拓扑的服务器。互联（Interconnection）让各自从不同 MC 系统取得业务的用户能够通信；不同于迁移，能够与另一系统的用户通信，并不等于自己已直接从伙伴系统取得业务。（§3.1；MC gateway server、Interconnection、Migration 三个词条；不同信任域是网关服务器定义中的条件）

## 适用边界

这是少数易混术语的索引，不是完整词汇表。定义说明角色、相互关系和明确给出的位置；迁移如何授权、接口怎样交换消息以及服务器的物理部署，不能仅从这些名称推出。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [查迁移条件：用户迁入伙伴后，PLMN 和 IMS 是否也要换](migration-eligibility-plmn-and-ims-choice.md)
- [查设备能或不能运行 MC 客户端时，网关终端分别做什么](mc-gateway-ue-access-and-client-placement.md)
- [查 GW Client 与 GW Server 间的 GW-local，以及网关转发的参考点](gateway-ue-relayed-reference-points-and-gw-local.md)
- [查跨信任域互联：MC gateway server 为谁代理，转发什么](../calls/service-client-server-user-database-and-interconnection-gateway.md)
- [查同版缩略语的优先规则和常见名称](read-abbreviations-and-symbols-in-the-common-architecture.md)
