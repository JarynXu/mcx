# MCPTT 首次公告 5G MBS 会话时，参与功能要告诉客户端什么？

参与 MCPTT 功能（PF）用 **SIP MESSAGE** 公告预激活的 MBS 会话。它仍按 §14.2.2.2 构造请求，术语按 §L.3.4 映射；换掉的是**第 6 步的公告正文**。新正文的 MIME 类型为 `application/vnd.3gpp.mcptt-mbs-usage-info+xml`，`version` 为 1。§14B.2.2.2 的流程文字要求一个或多个 `announcement` 项，对应预激活的 MBS 会话。

## 5G 公告项怎么填写

当服务器能经 5G MBS 会话向这个客户端提供 MC 业务时，**每个公告项**都要给出 MBS 会话 ID（`mbs-session-id`）、模式（`mbs-session-mode`）和 MC 业务组 ID（`mc-service-group-id`）。模式填 `broadcast` 或 `multicast`。广播和组播会话均可用 TMGI 标识；源特定 IP 组播地址是组播会话的另一种标识。它们都不是业务组 ID。（第 6(a)(i–iii) 步及注 1）

| 条件 | 字段及含义 |
| --- | --- |
| 会话承载通用 MBS 子信道 | 必须带一个 `GPMS`，值为随消息发送的 SDP 中供该子信道使用的 `m=application` 媒体行号。 |
| 给出服务区 | 可在 `mbs-service-areas` 下列出一个或多个 `mbs-service-area-id`。 |
| 组播会话 | 可带 `report-ue-session-join-notification`（`true` 或 `false`）。 |
| 提供加入组播的辅助信息 | 第 6(a)(vii) 步允许带 `multicast-mbs-session-related-info`。这一项说明信息的用途，没有写成“仅限组播会话”。例如使用源特定 IP 组播地址时默认 PLMN 服务提供方的 PLMN ID、相关 PDU 会话的 DNN 和 SNSSAI。注 2 说明这些信息也可预配置或通过其他实现方式提供。 |
| 广播会话 | 必须带 `mbs-fsa-id`，即 MBS 频率选择区域标识。 |
| 支持多载波 | 必须带 `frequency`。注 3 说明本版若带这个字段，值与单播使用的频率相同。 |
| 指明撤公告确认 | 可带 `mbs-session-de-announcement-acknowledgement`（`true` 或 `false`）。这不是已经收到的确认。 |

表中规则来自第 6(a)(iv–x) 步。看公告无法判断终端已经加入或监听；接收端何时报告，另见[组播接收意愿和监听的区别](mbs-multicast-reception-intention.md)。

## 与 LTE eMBMS 共存时加哪一块

LTE eMBMS 与 5G MBS 共存时，每个公告项还须给出 **4G eMBMS 承载信息**。其中 `Alternative-TMGI` 可列出供漫游使用的额外备用 TMGI；剩余的 4G 元素按 §14.2.2.2 第 6 步生成。这里回用的是 4G 信息的生成规则，不能拿旧的 4G 正文替代整个 5G MBS 公告。（第 6(b) 步；[4G MBMS 公告](mbms-announcement-listening-feedback.md)）

## 流程文字不能直接照抄为 XML

第 6 步把两块信息称为 `mbs-session-infoType` 和 `eMBMS-bearer-infoType`。在 §F.2A.2 的 XSD 里，带 `Type` 后缀的是**类型名**；实际声明的元素名是 `mbs-session-info` 和 `eMBMS-bearer-info`。

本版还有几处数量约束不一致。流程写一个或多个公告项，XSD 根类型给 `announcement` 标了 `minOccurs="0"`，未指定 `maxOccurs`（默认为 1）。流程在上述 5G 条件下必填业务组 ID，XSD 却允许省略；相反，流程将组播加入辅助信息列为可选，XSD 在该类型内没有把这个元素声明为可省略。按 XSD 验证结构时，仍须另核首次公告流程的发送条件；不能把其中一处当作另一处的修正。

已发公告需要改动时，另查[更新与撤销](mbs-session-announcement-update-and-cancellation.md)。

依据：[TS 24.379 V19.4.0 §14B.2.2.2，印刷页 597–598](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=598)；[§F.2A.2，印刷页 736–737](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=737)。[结构化记录](mbs-initial-session-announcement.json)
