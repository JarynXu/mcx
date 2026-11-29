# 在网 ad hoc 组紧急告警：怎样发起，使用的临时组何时不再保留？

发起告警会使该用户的 UE 发出告警，但发起用户**可能**进入紧急状态，不是必然进入。告警已取消、该组内进行中的呼叫已结束，这两个条件都成立时，临时组不得继续存在。取消告警和结束组内呼叫是两件事。

## 发起、激活和被拒

依据 TS 22.280 V20.2.0 §6.15.6.2，印刷页 53：

| 要判断什么 | 要求 |
| --- | --- |
| 发起告警会发生什么？ | **R-6.15.6.2-001：**MCX 服务须支持这项告警能力。MCX 用户发起时，使该用户的 MCX UE 发送告警；可能使该用户进入 MCX 业务紧急状态。 |
| 谁有激活入口？ | **R-6.15.6.2-002：**服务须提供机制，让获授权的用户可以激活这项告警能力。获得权限不等于已发告警。 |
| 用户没权限怎么办？ | **R-6.15.6.2-002a：**对未获授权激活此类告警的 MCX 用户，服务须提供拒绝原因。此条不指定 SIP 状态码，也不覆盖所有失败原因。 |

**R-6.15.6.2-003** 列告警须携带的信息。该条主语写的是 `MCX Service Emergency Alert`，这里按所在的 ad hoc 组紧急告警小节判读：

1. 位置信息（Location information）。
2. MCX 业务用户标识（MCX Service User ID）。
3. 功能别名（Functional Alias）。
4. 确定参与者名单的条件（Criteria for determining list of participants），不是已确定的名单。
5. 可用的 MCX 业务（available MCX Services）。
6. 与告警有关的附加信息（additional information related to the alert）。
7. 该用户所属任务关键组织的名称（the user's Mission Critical Organization name），不是组织标识。

R-003 本句没有给功能别名加“可用时”限定。§6.15.6.4 的[通知和确认要求](ad-hoc-group-emergency-alert-notification.md)有自己的别名可用条件，不能挪来限定这七类告警内容。这里不指定字段编码、SIP 头、别名缺失时的处置或实际发出内容。

## 取消、用组建呼、组不再保留

依据同节，印刷页 54：

| 要判断什么 | 要求 |
| --- | --- |
| 谁能取消告警？ | **R-6.15.6.2-006：**服务须支持获授权的 MCX 用户取消告警。此条没把人限定为告警发起者。 |
| 谁可以用这个临时组建呼？ | **R-6.15.6.2-007：**服务须提供机制，使获授权、并且是这笔仍在进行的告警参与者的用户能使用这个临时组建立组通信。这不是自动建呼，也不指定呼叫一定是紧急呼叫。 |
| 临时组何时不得继续存在？ | **R-6.15.6.2-008：**告警已取消，且组内正在进行的呼叫已结束时，此 ad hoc 组不得继续存在。条文未规定两件事谁先，也不单凭这一条裁决从未有组内呼叫的情形。 |

R-008 说的是两个条件都成立时的结果，不能反过来用“组不存在”证明两件事已发生，也不能从告警一取消推断呼叫立即结束、记录删除或个人紧急状态解除。

第 6 章限定**在网**（印刷页 31）。本版规范性适用表 A.1（MCPTT，印刷页 77）、B.1（MCVideo，页 87）、C.1（MCData，页 98）均列这七项。[参与者名单的确定与重试](ad-hoc-group-emergency-alert-participant-list.md)和[告警合并](ad-hoc-group-emergency-alert-merge.md)另有要求，不把本页七项当成完整流程。

若要查谁能发起或参与、人数上限和系统是否允许，见[组紧急告警的管理员配置](ad-hoc-group-emergency-alert-administration.md)；管理配置不等于本次告警已发出。

依据：[3GPP TS 22.280 V20.2.0（Release 20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) · [来源记录](../../sources.json) · [结构化记录](ad-hoc-group-emergency-alert-initiation-and-termination.json)
