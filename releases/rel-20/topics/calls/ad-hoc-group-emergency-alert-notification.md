# 在网 ad hoc 组紧急告警：通知谁，通知里带谁的功能别名？

**通知对象和别名所属的人要分开看。**服务须通知相关参与者和获授权用户；**接收侧参与者**的功能别名可用时，通知应包含这些别名，不能改写成全部通知对象各自的别名。

| 要查什么 | TS 22.280 V20.2.0 §6.15.6.4（印刷页 54） |
| --- | --- |
| 通知和确认机制，以及 ID 与别名的关系 | **R-6.15.6.4-001：**MCX 服务须提供 ad hoc 组紧急告警的通知和确认机制。涉及的每个 `MC ServiceID` 若有可用的对应功能别名，应包含该别名。没有别名不等于可以不提供通知或确认机制。 |
| 通知对象和随通知提供的别名 | **R-6.15.6.4-002：**MCX 服务须向相关参与者和获授权用户提供通知；功能别名可用时，带上原文所说的 `receiving participants`（接收侧参与者）的功能别名。此处未将通知对象限定为接收侧参与者，也未要求生成不存在的别名。 |

有通知和确认机制，不代表某条告警已送达或某位用户已经确认。两条没指定确认方、消息格式和发送顺序，不能把 `acknowledgement` 当成 SIP ACK，也不能推断每个独立确认报文都要带别名。

第 6 章限定在网（印刷页 31）。本版规范性表 A.1（MCPTT，印刷页 77）列出两条；B.1（MCVideo，页 88）和 C.1（MCData，页 98）都未列。未列不等于对应业务禁止通知或确认。

这两条没有把告警合并设为通知的前提。[告警合并](ad-hoc-group-emergency-alert-merge.md)、[按预设条件确定告警参与者名单](ad-hoc-group-emergency-alert-participant-list.md)和[用户档中接收参与者信息的许可](../identity/mcptt-mcvideo-user-profile-adhoc-group-emergency-alert-permissions.md)分别有自己的条件，不能用它们替代通知受众或别名规则。

若要查告警本身须带的七类信息及其功能别名，见[告警内容与临时组何时不再保留](ad-hoc-group-emergency-alert-initiation-and-termination.md)，不要把本页的可用条件套给告警本体。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) · [来源记录](../../sources.json) · [结构化记录](ad-hoc-group-emergency-alert-notification.json)
