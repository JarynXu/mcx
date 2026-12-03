# CMS 配置接口：CSC-24 与 CSC-25

Rel-20 TS 23.280 V20.5.1（Stage 2）。限配置管理服务器（CMS）与位置管理服务器（LMS）或组管理服务器（GMS）之间的 CSC-24、CSC-25。

## CSC-24：LMS 获取位置业务所需的非组配置相关信息

CSC-24 连接 LMS 与 CMS，供 LMS 获取位置业务所需的非组配置相关信息，例如策略信息。（§7.5.2.25；正文第 1 句）

## CSC-25：GMS 获取非组配置相关信息

CSC-25 连接 GMS 与 CMS，供 GMS 获取非组配置相关信息。（§7.5.2.25a；正文第 1 句）

## CSC-25：CMS 核验离网组成员

CSC-25 也供 CMS 核验该用户是否是这个离网组的成员。条文没有把核验者写成 GMS。（§7.5.2.25a；正文第 1 句）

## 两者都区分订阅／通知与其他信令

订阅或通知相关信令须使用 SIP-2 传送和路由；非订阅／通知相关信令须使用 HTTP-1 和 HTTP-2。两个参考点的规定相同。（§7.5.2.25、§7.5.2.25a；各节正文第 2、3 句）

## 适用边界

核验某用户是否为离网组成员，不等于授权、加入该组或核验成功。两个条款规定参考点及信令类别，不给出 Stage 3 的消息、触发时点或鉴权流程。HTTP-1、HTTP-2 与 SIP-2 是参考点名，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [位置上报和位置查询使用的 CSC-14 与 CSC-15](../location/lms-location-csc-reference-points.md)
- [终端配置的离网参考点 CSC-11 与 CSC-12](offnetwork-csc-reference-points.md)
- [跨系统共享组配置或用户配置的参考点](cross-system-group-and-user-configuration-csc.md)
