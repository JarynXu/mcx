# 预建立环境监听：发起端的端到端安全上下文

Rel-19 TS 24.379 V19.4.0。限预建立环境监听需要建立端到端安全上下文时的发起 MCPTT 客户端。

## 按需向 KMS 请求材料

客户端需要向 KMS 请求密钥材料。 发起客户端须指示密钥管理客户端按 TS 33.180 向密钥管理服务器请求材料；只有这一步有额外的按需条件。（§11.1.6.2.2.1；security context step 1）

## 生成 PCK 和用途标识

发起客户端使用密钥材料建立上下文。 须按 TS 33.180 生成 PCK，再用 PCK 生成 PCK-ID。该 ID 的高四位为 `0001`，表示保护私呼通信；其余 28 位按 TS 33.180 随机生成。（§11.1.6.2.2.1；security context steps 2–3）

## 封装密钥并构造 I_MESSAGE

发起客户端处理已生成的 PCK 和 PCK-ID。 须按 TS 33.180 使用受邀用户的 MCPTT ID 和时间相关参数，将 PCK 加密给与 MCPTT 客户端关联的 UID。随后用封装的 PCK 和 PCK-ID 生成 MIKEY-SAKKE `I_MESSAGE`。（§11.1.6.2.2.1；security context steps 4–5）

## 填发起方标识并签名

发起客户端处理 MIKEY-SAKKE I_MESSAGE。 须把发起用户的 MCPTT ID 填入 `IDRi`，并用密钥材料所提供的发起用户签名密钥和时间相关参数签署 `I_MESSAGE`，将签名结果加入 MIKEY-SAKKE 载荷，均按 TS 33.180。本条未指明对应载荷字段。（§11.1.6.2.2.1；security context steps 6–7）

## 适用边界

本段把密钥机制交给 TS 33.180；不据此定义 UID 派生、消息字段编码、I_MESSAGE 在 REFER 中的位置或受邀端验证结果。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=478)。

## 相关主题

- [建立请求的发起权限](preestablished-ambient-listening-client-setup.md)
- [构造并发送 REFER 的字段](preestablished-ambient-listening-client-refer.md)
- [私呼安全材料的相关主题](../security/private-key-distribution.md)
