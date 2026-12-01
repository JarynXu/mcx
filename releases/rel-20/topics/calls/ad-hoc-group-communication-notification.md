# 在网 ad hoc 组通信：通知和确认何时带功能别名？

通知和确认所涉的每个 `MCService ID` 有可用对应功能别名时，要包含该别名。发给获授权用户的名单相关通知另查，看的是**已确定或已更新的参与者名单**里对应的功能别名。

| 要查什么 | TS 22.280 V20.2.0 §6.15.5.4（印刷页 52） |
| --- | --- |
| 通知和确认机制来自哪里？ | **R-6.15.5.4-001：**MCX 服务须提供通知和确认机制，原文明确引用 [§6.2.1 的组通信通知和确认](on-network-group-communication-notification-and-acknowledgement.md)。本页保留引用，不把其条目重新列为 §6.15.5.4 的附加要求。 |
| 通知和确认里带什么？ | **R-6.15.5.4-001a：**对所涉的每个 `MCService ID`，在对应功能别名可用时，通知和确认须包含它。原文拼写为 `MCService ID`。别名不可用不意味着可以省掉整个通知或确认机制，也未规定要填什么占位值。 |
| 名单相关通知发给谁，别名取自哪里？ | **R-6.15.5.4-002：**服务须向获授权用户提供通知。有可用的对应功能别名时，带上已确定或已更新的参与者名单中相应的别名。作为通知对象的获授权用户，不因此等同于名单中别名所属的人。条文没规定每次名单更新的通知时点、频率、重试或必须携带整份名单。 |

同小节的注只在**建立通信期间**将参与者视作该组的归属成员。不由此认定用户此前已归属、组持续存在或建立后永久归属。

本节不把确认机制对应到 SIP ACK，也不证明任何通知到达或确认发生。[接收侧参与者回应时能带功能别名](ad-hoc-group-communication-participant-identities.md)是 §6.15.5.2 的能力要求，不是本节确认消息的义务。[ad hoc 组紧急告警的通知与确认](ad-hoc-group-emergency-alert-notification.md)另按 §6.15.6.4 判断，不把告警的相关参与者或接收侧别名规则换到这里。

第 6 章限定**在网**（印刷页 31）。本版规范性表 A.1（MCPTT，印刷页 76）、B.1（MCVideo，页 87）、C.1（MCData，页 98）均列这三项。

如果问发起者可指定哪些用户必须确认建呼请求、媒体才继续，另查[媒体前建呼确认](ad-hoc-group-communication-selected-setup-acknowledgement.md)；这是媒体的前置条件，不等同于本页的通知和确认机制。

如果问谁能修改名单、何时由系统定名单并确保名单应用，查[组通信参与者名单](ad-hoc-group-communication-participant-list.md)。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) · [来源记录](../../sources.json) · [结构化记录](ad-hoc-group-communication-notification.json)
