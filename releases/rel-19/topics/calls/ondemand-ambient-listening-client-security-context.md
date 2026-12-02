# 按需环境监听：发起端的端到端安全上下文

Rel-19 TS 24.379 V19.4.0。限按需环境监听的发起 MCPTT 客户端需要建立端到端安全上下文的分支。

## 先准备密钥材料、PCK 和用途标识

发起客户端进入端到端安全上下文建立分支。 有必要时，发起客户端须指示密钥管理客户端按 TS 33.180 向密钥管理服务器请求密钥材料。客户端须用材料生成 PCK，再用 PCK 生成 PCK-ID；高四位为 `0001`，表示保护私呼通信，其余 28 位按 TS 33.180 随机生成。（§11.1.6.2.1.1；step 10(a)–(c)）

## 用受邀用户 ID、KMS URI 和时间参数封装

发起客户端加密 PCK。 须按 TS 33.180 使用受邀用户的 MCPTT ID、KMS URI 以及时间相关参数，将 PCK 加密给与 MCPTT 客户端关联的 UID。随后使用封装的 PCK 和 PCK-ID，按 TS 33.180 生成 MIKEY-SAKKE `I_MESSAGE`。（§11.1.6.2.1.1；step 10(d)–(e)）

## 填发起用户 ID 并签署 I_MESSAGE

发起客户端处理 MIKEY-SAKKE I_MESSAGE。 须将发起用户的 MCPTT ID 写入 `IDRi`；须用密钥材料提供的发起用户签名密钥和时间相关参数签署 `I_MESSAGE`，并将签名结果加入 MIKEY-SAKKE 载荷，按 TS 33.180 处理。（§11.1.6.2.1.1；step 10(f)–(g)）

## 适用边界

本段不规定 UID 派生算法、签名的具体载荷字段或受邀端验证结果。预建立会话的安全上下文另见对应主题；按需条文明列 KMS URI，不构成对另一分支使用该 URI 的禁止或许可。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=474)。

## 相关主题

- [按需环境监听的发起、准入和响应](ambient-listening-ondemand.md)
- [预建立会话的安全分支](preestablished-ambient-listening-client-security-context.md)
- [私呼安全材料的相关主题](../security/private-key-distribution.md)
