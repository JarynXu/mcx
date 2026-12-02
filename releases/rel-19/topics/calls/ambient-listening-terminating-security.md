# 环境监听：受邀端验证并解封安全材料

Rel-19 TS 24.379 V19.4.0。受邀 MCPTT 客户端收到环境监听初始 INVITE，未在第 1 步拒绝并进入第 3 步，且 SDP offer 的 `a=key-mgmt` 属性的 `mikey` 值包含 MIKEY-SAKKE I_MESSAGE。

## 用发起用户标识验证签名

受邀客户端处理 SDP 中的 I_MESSAGE。 须从 `IDRi` 提取发起用户的 MCPTT ID，将其转换为 UID，再用 UID 验证 I_MESSAGE 签名，按 TS 33.180 处理。（§11.1.6.2.1.2；steps 1–2(b) and 3(a)–(c)）

## 认证验证失败时拒绝 INVITE

I_MESSAGE 的认证验证失败。 受邀客户端须按 RFC 4567 用 SIP 488（Not Acceptable Here）拒绝 INVITE，并按 §4.4 在 Warning 头域中带上 `136 authentication of the MIKEY-SAKKE I_MESSAGE failed`。（§11.1.6.2.1.2；step 3(d)）

## 验签成功后解封 PCK

I_MESSAGE 的签名通过验证。 受邀客户端须提取封装的 PCK，用受邀用户由 KMS 配置的 UID 密钥解密；还须从载荷提取 PCK-ID，均按 TS 33.180 处理。（§11.1.6.2.1.2；step 3(e)(i)–(ii)）

## 共享 PCK 只表明可建立安全会话

发起端和受邀端已成功共享 PCK。 注释说明双方可以用 SRTP/SRTCP 建立端到端安全会话，不表明已完成协商或媒体已可用。（§11.1.6.2.1.2；NOTE 1）

## 适用边界

无上述 SDP 属性时的处理不由本步给出。预建立会话的受邀端有单独的入口，回指本条流程不代表每个带 Replaces 的 INVITE 都带密钥消息。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=476)。

## 相关主题

- [按需发起端准备安全材料](ondemand-ambient-listening-client-security-context.md)
- [预建立会话的受邀流程入口](preestablished-ambient-listening-client-setup.md)
- [按需环境监听的整体流程](ambient-listening-ondemand.md)
