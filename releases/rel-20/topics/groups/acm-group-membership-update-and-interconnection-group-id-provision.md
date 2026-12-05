# 跨系统 ACM：给组增删成员，还是把互联组的 ID 告诉伙伴？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§§10.17.2.4–10.17.2.8。主系统和伙伴系统通过 ACM 交换管理请求。成员更新传的是“一个组里要增删哪些人”；互联组标识提供传的是“哪些组 ID 可供伙伴配置”。以下 M 为必填，O 为可选。

## 两种请求都从主系统发给伙伴，响应从伙伴客户端返回

对照成员更新和互联组标识提供两对信息流。

请求经过主系统 ACM 客户端 → 主系统 ACM 服务器 → 伙伴 ACM 服务器 → 伙伴 ACM 客户端。两种对应的响应都从伙伴 ACM 客户端发出，经伙伴服务器、主系统服务器，送到主系统 ACM 客户端。（§10.17.2.4、§10.17.2.5、§10.17.2.7、§10.17.2.8；四张请求、响应表前分别列出的 ACM 客户端与服务器方向）

## 请求要分清发起人和收件人：伙伴侧 ID、别名不能同时省

填写成员更新请求，或互联组标识提供请求时。

主系统发起人的 MC 业务 ID 为 M，发起人的功能别名为 O。伙伴系统收件人的 MC 业务 ID 和功能别名单列均为 O，但两表的注都要求至少提供其中一项。这个条件只针对伙伴侧收件人的两项；它们不标识待增删的成员。（§10.17.2.4、§10.17.2.7；表 10.17.2.4-1（Group membership update request）、表 10.17.2.7-1 的两组 MC service ID / Functional alias 及各自 NOTE）

## 成员更新：一个组 ID、一份用户 ID 名单、一种增删操作

主系统希望伙伴处理一项组成员变更。

MC service group ID（M）标识要改哪个组；MC service ID list（M）列受影响的用户；Operation（M）说明是加进组还是从组中删除。Urgency（O）只说明请求的紧急程度，不代替操作类型。（§10.17.2.4；表 10.17.2.4-1（Group membership update request）：组 ID、用户 ID 列表、操作、紧急程度）

## 成员更新响应：回答是否接受执行，不证明成员已经变更

伙伴用户处理成员更新，响应要回给主系统的授权用户。

响应列伙伴处理人的 MC 业务 ID（M）和功能别名（O）、主系统获授权收件人的 MC 业务 ID（M），以及本次变更所属的组 ID（M）。Result（M）说明接受还是拒绝执行该操作。“接受执行”不是“该组的名单已改完”。（§10.17.2.5；表 10.17.2.5-1：伙伴处理人、主系统授权收件人、MC service group ID、Result）

## 过程指示：请求已收、已存、正在处理，不是结果

收到由伙伴 ACM 服务器发出的 Process indication。

它从伙伴 ACM 服务器到主系统 ACM 服务器，再到主系统 ACM 客户端，不从伙伴客户端起发。MC service ID（M）标识请求在伙伴系统进行这项 ACM 操作的用户；Acknowledgement（M）说明请求已收到并保存，正在处理。它不回答是否接受执行，也不报告配置是否成功。（§10.17.2.6；表 10.17.2.6-1 前的信息流方向及表内 MC service ID、Acknowledgement）

## 互联组标识提供：传一个或多个组 ID，可逐组说明用途

主系统要让伙伴取得互联组的标识，而不是要求给组增删用户。

MC service group ID list（M）列一个或多个互联组的 MC 业务组 ID。用途说明是可选项（O）；带上时，用文本说明清单中每个组 ID 的预期业务用途。这份清单列的是组，不是人。（§10.17.2.7；表 10.17.2.7-1：MC service group ID list、Group description per MC service group ID）

## 互联组标识提供响应：用 Provision status 回报配置结果

伙伴用户生成互联组标识提供响应，发回主系统。

伙伴侧响应发起人的 MC 业务 ID（M）、其功能别名（O）和主系统获授权收件人的 MC 业务 ID（M）标清双方。Provision status（M）报告本次标识提供的配置结果；这张响应表没有要求逐个回传组 ID。不要套用成员更新响应的 Result。（§10.17.2.8；表 10.17.2.8-1：两端的 MC service ID、响应发起人 Functional alias、Provision status）

## 适用边界

这里核对的是信息内容及传递方向，不给出线上报文编码，也不把处理中、接受执行和配置结果视为同一件事。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [若要追踪具体的成员增删与通知，而非两系统间的管理请求，读成员更新流程](authorized-user-group-membership-update.md)
- [若传的是某组的配置内容，而非互联组 ID 清单，读组配置下发](primary-to-partner-group-configuration-provision.md)
- [查收到待办通知后如何请求下载。](../identity/acm-pending-request-notification-and-retrieval.md)
