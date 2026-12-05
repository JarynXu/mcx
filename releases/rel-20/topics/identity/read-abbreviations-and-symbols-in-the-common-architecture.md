# 同一个缩略语有两种释义时信哪一个？MC ID、MCPTT ID 和 MCRec ID 又分别指谁？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§3.2 和 §3.3 说明在这份架构规范里如何读符号和缩略语。

## 与 TR 21.905 同名：按 TS 23.280 在此处的定义读

在 TS 23.280 中遇到一个缩略语，而 TR 21.905 [1] 也定义了它。

§3.3 同时采用 TR 21.905 和本条所列的缩略语；两者定义同一缩略语时，以本规范的定义为准。本条末尾还引用 TS 22.280 [3] 的缩略语，并列出 MCData、MCPTT、MCVideo 三个短名，未在这三行展开。前述优先规则点名的是 TR 21.905，不能据此给所有引用规范排序。（§3.3；开头同名缩略语的优先规则；末尾对 TS 22.280 [3] 的引用及其后的三个短名）

## MC ID、MCPTT ID、MCRec ID 都指用户，不是组或服务器

要辨认架构文字里的身份标识。

MC ID 是 MC 用户身份（Mission Critical user identity）；MCPTT ID 是 MCPTT 用户身份（MCPTT user identity）；MCRec ID 指录制管理与回放用户身份（Recording admin and replay user identity）。仅凭全称不能断定三个 ID 的值一定不同。（§3.3；MC ID、MCPTT ID、MCRec ID 三条本地释义）

## IdMS、KMS、LMC、LMS：先辨职责名称，再分客户端和服务器

要判断缩略语指哪一类管理实体。

IdMS 是身份管理服务器（Identity Management Server），KMS 是密钥管理服务器（Key Management Server）。在位置管理中，LMC 是客户端（Location Management Client），LMS 是服务器（Location Management Server）。（§3.3；IdMS、KMS、LMC、LMS 四条本地释义）

## 符号引用 TS 22.280；本条没有给 Nc6 下定义

读到 §3.2 标题 Symbols 下的 Nc6。

§3.2 说 TS 22.280 [3] 给出的符号适用，随后单列 Nc6。该行没有释义，不能由此认定 Nc6 代表某个接口或参考点。（§3.2；Symbols 正文的 TS 22.280 [3] 引用；随后独立一行的 Nc6）

## 适用边界

这些全称说明名称所指，不规定身份取值、服务器接口或交互流程。下文对 TS 22.280 的描述仅限本规范的引用。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [要判断哪些身份可以同值、在什么条件下使用：见 §8.1.1、§8.1.2](distinguish-mc-id-for-authentication-from-mc-service-id.md)
- [要从全称查到职责：见 §7.4.2.2.5 至 §7.4.2.2.10 的身份、密钥和位置管理实体](choose-identity-key-location-and-functional-alias-entities.md)
- [查主系统、服务系统与网关职责等关键术语](distinguish-serving-system-and-gateway-roles.md)
