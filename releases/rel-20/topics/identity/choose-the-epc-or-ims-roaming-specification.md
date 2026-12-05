# MC 漫游该查哪份规范：EPC 层还是 IMS 层？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§9.4 讨论漫游的架构模型。要查的是网络在哪一层提供漫游，不是哪个 MC 系统已获准向用户提供业务。

## EPC 层查 TS 23.401；IMS 层查 TS 23.228

要为 MC 漫游找到所选层次的规范依据。

§9.4 列出两种方式：采用演进分组核心网（EPC）层漫游，依据 TS 23.401；或采用 IP 多媒体子系统（IMS）层漫游，依据 TS 23.228。原文将两者列为备选方式，不是先做 EPC 漫游、再做 IMS 漫游的两步流程。（§9.4；漫游方式二选项：EPC-level roaming 指向 TS 23.401 [17]；IMS-level roaming 指向 TS 23.228 [9]）

## 适用边界

§9.4 不规定如何选择漫游方式，也不说明用户是否已获伙伴 MC 系统的迁移授权。后一个问题要查迁移条款，而不是根据“漫游”二字判断。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [要查终端接入运营商网络的方式，以及 EPC 漫游时首选网络清单的作用：见 §5.2.2](architecture-boundaries-for-plmn-selection-and-group-relay.md)
- [要判断是否迁入伙伴 MC 系统、迁移时是否要换 PLMN 或 IMS：见 §5.2.9](migration-eligibility-plmn-and-ims-choice.md)
- [要区分运营商漫游协议和伙伴组的参加资格：见 §6](distinguish-service-agreements-group-authorization-and-plmn-roaming.md)
- [查看单 PLMN 的在网架构模型，不把漫游当成业务迁移](../calls/read-the-single-plmn-on-network-deployment-diagram.md)
