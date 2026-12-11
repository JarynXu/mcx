# 在网带话权私呼中，被叫端什么时候解出主叫的 PCK，什么时候自己生成？

被叫 MCPTT 客户端收到按需私呼的初始 INVITE，要分清两个条件：**请求的 SDP 是否已经携带密钥消息**，以及**这是不是需要建立端到端安全上下文的先接先通呼叫**。前者决定要不要验证来件，后者决定被叫是否生成自己的密钥消息。本条将它们列成两个条件步骤，不是二选一的应答模式。

**SDP offer 已携带密钥消息。** 若 `a=key-mgmt` 属性值为 `mikey` 且包含 MIKEY-SAKKE I_MESSAGE，被叫须从消息的发起方字段 `IDRi` 取出主叫用户的 MCPTT ID，转成 UID，用该 UID 验证消息签名。

- 鉴别失败：须以 **488 Not Acceptable Here** 拒绝 INVITE，`Warning` 头字段带警告文本 `136 authentication of the MIKEY-SAKE I_MESSAGE failed`。这串文本在本版写作 `SAKE`；所验证的消息名称则写作 `SAKKE`。
- 验签成功：须用 KMS 为被叫用户配发的 UID 密钥提取并解密封装的 PCK（私呼密钥），并从载荷中提取 PCK-ID。注 3 说，双方成功共享 PCK 后**可以**用 SRTP/SRTCP 建立端到端安全会话；收到或解出密钥，并不证明媒体已经加密传输。

**先接先通且需要建立端到端安全上下文。** 当 INVITE 的 MCPTT XML 正文中 `<session-type>` 为 `first-to-answer`，且需要建立该上下文时，被叫客户端须执行以下动作：

1. 必要时指示密钥管理客户端向 KMS 请求密钥材料；用密钥材料生成 PCK，再用 PCK 生成 PCK-ID。PCK-ID 的高 4 位为 `0001`（保护私呼），其余 28 位随机生成。
2. 加密 PCK 时使用 INVITE 发起方的 MCPTT ID、KMS URI 和时间相关参数，接收对象是与该发起方客户端关联的 UID。发起方身份的取得引用 §6.2.8.3.9，具体密码处理引用 TS 33.180。
3. 用封装的 PCK 和 PCK-ID 生成 MIKEY-SAKKE I_MESSAGE，把**被叫用户自己的 MCPTT ID**写入 `IDRi`；用密钥材料中的用户签名密钥及时间相关参数签名，并把签名加入 MIKEY-SAKKE 载荷。被叫不是这通 SIP 呼叫的发起者，却是这份新密钥消息的发起者。

[先接先通终接客户端如何处理忙线、超时和应答模式](private-call-terminating-answer-mode.md)。

依据：[3GPP TS 24.379 V20.1.0](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§11.1.1.2.1.2 步骤 4a–4e(ii)、5a–5g 及注 3–4。本页定位信令与密钥角色，不展开 TS 33.180 算法。
