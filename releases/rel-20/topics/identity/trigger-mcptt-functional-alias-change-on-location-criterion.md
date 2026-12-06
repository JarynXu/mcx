# 功能别名的位置条件满足后，谁发起变更？

Rel‑20 TS 24.379 V20.1.0（Stage 3）§9A.2.1.4。这里的位置条件是功能别名的触发条件，不是位置上报请求。

## 激活和停用都转入同一条状态变更流程

功能别名的激活位置条件或停用位置条件已满足。

MCPTT 客户端必须发起 §9A.2.1.2 的功能别名状态变更流程。比如满足的是停用条件，能从本条确定的是客户端须发起停用流程，而不是终端已把别名改成停用状态。（§9A.2.1.4；本条唯一条件句：位置条件、MCPTT 客户端和所调用的 §9A.2.1.2）

## 适用边界

本条从位置条件已经满足说起，不规定怎样定位、怎样判定越过区域边界或多久检查一次。它也没有把条件满足当作别名激活或停用已成功的证据。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)。

## 相关主题

- [查配置：同一次进入或退出区域，怎样区分激活条件和停用条件？](functional-alias-user-profile-location-criteria.md)
- [对照 Stage 2 的服务器自动激活：为何不能把它当作这里的客户端触发？](automatic-functional-alias-activation.md)
- [查位置触发之后怎样构造 PUBLISH](publish-mcptt-functional-alias-status-change.md)
