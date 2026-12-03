# MCRec 录制配置：CSC-4 终端路径与 CSC-5 服务端路径

Rel-20 TS 23.280 V20.5.1。限 CSC-4 与 CSC-5 在录制配置中的用途和信令参考点。

## CSC-4 支持管理配置和按用户订阅

MC 服务 UE 在网，配置管理客户端（CMC）经 CSC-4 与配置管理服务器（CMS）交互。 CSC-4 提供录制所需的配置。获授权的录制管理员可订阅和更新 CMS 中的录制配置；MC 服务用户的 CMC 可订阅并接收与该用户 MC 服务 ID 和 MC 服务组 ID 有关的变更通知。CMC 只能订阅与该用户这些 ID 匹配的元素。（§7.5.2.5；opening, recording bullets and NOTE 3）

## 通知政策与离网录制取配置是两件事

核对 CSC-4 的录制相关注释。 是否告知 MC 服务用户本人或其组为录制目标，取决于运营方政策。为支持离网录制，CMC 和 MC 服务客户端须在 UE 在网时取得录制配置。（§7.5.2.5；NOTE 1–2）

## CSC-4 的信令分流

CSC-4 传送和路由信令。 与订阅／通知无关的信令须用 HTTP-1 和 HTTP-2；与订阅／通知有关的信令须用 SIP-1 和 SIP-2。（§7.5.2.5；transport paragraph）

## CSC-5 让 MC 服务服务器获取最新录制配置

MC 服务服务器经 CSC-5 与 CMS 交互。 CSC-5 提供获取 MC 服务 ID 和 MC 服务组 ID 的最新录制配置的途径。与订阅／通知无关的信令须用 HTTP-1 和 HTTP-2；与订阅／通知有关的信令须用 SIP-2 和 SIP-3，其中两端由不同 SIP 核心服务时使用 SIP-3。（§7.5.2.6；CSC-5 reference point paragraph）

## 适用边界

CSC-4 的在网取配置规则不定义录制上传，也不替代 A.12 的离线 CSC-11 路径。收到配置或订阅通知不表明录制已开始。HTTP-1 等为参考点名，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [录制配置订阅流程](mcrec-recording-config-subscription-procedure.md)
- [目标字段和 CSC-11 路径](mcrec-recording-target-configuration.md)
- [回到在网后的离网录制上传](mcrec-offnetwork-recording-client-return-upload.md)
- [服务端组织配置更新与 Stage 3 取文](mcs-server-service-config.md)
