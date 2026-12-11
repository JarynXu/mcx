# 新建组呼时，非控制 MCPTT 功能怎样区分 500、488 与缺业务标签的 403？

Rel‑20 TS 24.379 V20.1.0 §10.1.1.5.2.2。以下检查适用于组的非控制 MCPTT 功能：它收到发给该功能的 INVITE，而且预安排组呼尚未在进行。注 1 描述来件的 `Contact` 含 `isfocus`；步骤 3 检查的是另一个头字段。

**500 可以回。** 资源不足导致无法处理请求，或存在拥塞风险时，非控制功能可以拒绝；未拒绝则继续。原文紧接着说，**控制** MCPTT 功能可以按 RFC 3261 在这条 500 中加入 `Retry-After`。这两句的主体写法不同。（步骤 1）

**488 必须回。** 检查媒体参数能否接受，以及 SDP offer 有没有提出 MCPTT 语音编解码器。任一条件不满足，就以 488 拒绝；两项均满足才继续。（步骤 2）

**403 对应业务标签检查失败。** 若 `Accept-Contact` 缺 `g.3gpp.mcptt`，或缺带指定值 `urn:urn-7:3gpp-service.ims.icsi.mcptt` 的 `g.3gpp.icsi-ref`，须回 403 并停止处理余下步骤。（步骤 3a、3b）

## 适用边界

注 1 没有规定缺 isfocus 时应返回哪种状态码；步骤 1 也未要求每个 500 都含 Retry-After。

[规范原文：3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§10.1.1.5.2.2。

## 相关主题

- [先按当前通话和角色选流程](ncf-terminating-mode-selection.md)
- [同一流程中，另查因系统互助关系而返回的 403](ncf-new-call-mutual-aid-refusals.md)
