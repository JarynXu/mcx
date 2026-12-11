# 将进行中的预安排组呼并入另一通话，NCF 在哪些情况下回 488 或 403？

Rel‑20，3GPP TS 24.379 V20.1.0（Stage 3）§10.1.1.5.2.3。预安排组呼已经在进行；MCPTT 组的非控制功能（NCF）收到发给该组非控制功能的 SIP INVITE。

这里合并的是已经在进行的组呼，不是单个客户端重新加入。来件 Contact 带有 `isfocus`（注 1）；下面的业务标签查的是另一个头 `Accept-Contact`。

| NCF 查什么 | 处理结果 |
|---|---|
| 媒体参数可接受，且 SDP offer 提供了 MCPTT 语音编解码器 | 缺任一项，回 **488**；两项都满足才继续。（步骤 1） |
| Accept-Contact 含 `g.3gpp.mcptt`，且有 `g.3gpp.icsi-ref`，其值为 `urn:urn-7:3gpp-service.ims.icsi.mcptt` | 任一条件不满足，回 **403** 并停止。（步骤 2） |
| 组成组是否处于 `MEGC 2: emergency-call-requested` 或 `MEGC 3: emergency-call-granted` | 若为其中之一，回 **403**，Warning 文本为 `166 constituent group is in an emergency call state`，然后停止。（步骤 2A） |
| 伙伴系统同 P-Asserted-Identity 所标识的主系统之间，是否有合并进行中预安排组呼所需的互助关系 | 没有这种关系，回 **403**，Warning 文本为 `128 isfocus already assigned`，然后停止。（步骤 3） |

注 2 提到，TS 23.280 考虑了本地策略允许紧急状态下的组成组加入重组的可能。但本版 TS 24.379 不支持把该组成组的紧急状态转移给重组组，不能拿这条注释跳过步骤 2A) 的拒绝条件。

## 适用边界

不能只凭 SIP 403 判断是业务标签缺失、紧急状态还是互助关系问题；本节没有要求把 Warning 166 或 128 加在所有 403 上。

[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.2.3。

## 相关主题

- [通过检查后，何时生成、发出 200 和完成模式切换？](ncf-ongoing-join-media-switch.md)
