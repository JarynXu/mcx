# 向优先级仲裁方发请求时，哪两项必填，业务类型是否必填？

Rel‑20 TS 23.280 V20.5.1（Stage 2）§10.12.2.1 的 MC priority request 信息流。原文表号是 10.12.1.1-1，与所在小节编号不同。

## 发给承担仲裁角色的服务器，不是发给终端

一台 MC 业务服务器要请求优先级。

请求从这台 MC 业务服务器发往承担优先级仲裁角色的 MC 业务服务器。表中给的是申请信息，不是仲裁方授予优先级的答复。（§10.12.2.1；表前说明及表 10.12.1.1-1 的标题）

## 必填：申请的优先级和需要它的地理区域

查看表中标为 M 的两个信息元素。

Priority 是申请方请求的优先级，不是已经获准的优先级。Priority area 是需要这个优先级的地理区域，不是仲裁服务器所在的位置。两项都必须提供。（§10.12.2.1；表 10.12.1.1-1：Priority、Priority area 两行的 Status 和 Description）

## 可选：MC 业务类型；表中没有持续时间或容量行

查看 Type of service 一行，并区分本表字段与流程叙述。

Type of service 标为 O，说明是哪一种 MC 业务，例如 MCVideo、MCPTT 或 MCData。本表没有为持续时间或所需容量列行，不能从本表给这两项判定 M 或 O，也不能据此断定实际请求不得携带它们。（§10.12.2.1；表 10.12.1.1-1：Type of service 行及全表三行信息元素）

## 适用边界

以下 M（必填）和 O（可选）只说明这张信息流表列出的字段，不定义协议编码，也不是仲裁流程的完整消息清单。流程中的请求另见 §10.12.3 步骤 2。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [对照业务优先级属性：影响优先级的因素不等于仲裁请求中的字段](mcx-communication-transmission-priority-attributes.md)
- [对照承载优先级共享：给 PCRF 的资源请求不是本表的仲裁请求](shared-eps-bearer-priority.md)
- [多台 MC 业务服务器争用网络资源时，谁批准更高的优先级？](multi-server-priority-arbitration.md)
- [MC 用户的优先级由什么决定？应用层优先级和传输层优先级是什么关系？](situational-mc-priority-and-qos.md)
