# 普通私呼与先接先通的密钥从哪里来？200 OK 验签失败后还算接通吗？

普通私呼在需要建立端到端安全上下文时，由主叫为已知被叫准备私呼密钥。先接先通则另有一条应答分支：200 OK 的 SDP 携带指定的 MIKEY-SAKKE 消息时，主叫要先验证应答者，失败就结束会话。

**适用范围：** Rel‑20，TS 24.379 V20.1.0，Stage 3。在网、按需建呼、有话权控制；角色为发起侧 MCPTT 客户端。

### 普通私呼：准备 PCK 和用途标识

**条件：** 用户发起私呼，并且需要建立端到端安全上下文。

必要时须让密钥管理客户端向 KMS 申请密钥材料，再用材料生成私呼密钥 PCK，并由 PCK 生成 `PCK-ID`：高 4 位为 0001，表示私呼通信用途；其余 28 位按 TS 33.180 随机生成。这里只把向服务器取材料限定为“必要时”。

### 普通私呼：按被叫身份封装，按主叫身份签名

**条件：** 用户发起私呼，并且需要建立端到端安全上下文。

用被邀请用户的 MCPTT ID 与 KMS URI（按 §6.2.8.3.9 确定）及时间相关参数，按 TS 33.180 向相应 UID 加密 PCK；再以封装的 PCK、`PCK-ID` 生成 MIKEY-SAKKE `I_MESSAGE`。须在 IDRi 写发起用户的 MCPTT ID，用发起用户密钥材料中的签名密钥配合时间参数签名，把签名加进载荷。

### 先接先通：验证的是 200 OK 发送方

**条件：** 原 INVITE 用于发起先接先通；200 OK 的 SDP answer 含 `a=key-mgmt`，值为 mikey，载有 MIKEY-SAKKE `I_MESSAGE`。

从 `I_MESSAGE` 的发起方字段 IDRi 提取 200 OK 发送者的 MCPTT ID，按 TS 33.180 转成 UID，用 UID 验证 `I_MESSAGE` 签名。这不是从 `mcptt-called-party-id` 显示字段中取得验签身份。

### 验签通过才解封装

**条件：** 原 INVITE 为先接先通；200 OK 的 SDP answer 的 `a=key-mgmt` 含值为 mikey 的 MIKEY-SAKKE `I_MESSAGE`，且其签名验证通过。

须使用 KMS 为主叫用户配置的 UID 密钥提取并解密被封装的 PCK，再从载荷取出 `PCK-ID`。注 7 说两端成功共享 PCK 后可以使用 SRTP/SRTCP 建立端到端安全会话，不是说收到 200 OK 就证明媒体已经加密。

### 验签失败要发 BYE，后续成功通知不再执行

**条件：** 原 INVITE 为先接先通；200 OK 的 SDP answer 的 `a=key-mgmt` 含值为 mikey 的 MIKEY-SAKKE `I_MESSAGE`，但其认证验证失败。

须依 §11.1.3.1.1.1 释放会话；BYE 的 `application/vnd.3gpp.mcptt-info+xml` 体内填写 `release-reason`，然后跳过本条余下步骤。V20.1.0 给出的原因字面值为 `authentication of the MIKEY-SAKE I_MESSAGE failed`（原因字符串写 SAKE，不同于协议名 SAKKE）。

### 验签失败时，哪些紧急状态复位？

**条件：** 主叫发起先接先通，收到 200 OK；SDP answer 的 `a=key-mgmt` 值为 mikey，所带的 MIKEY-SAKKE `I_MESSAGE` 验证失败。原 INVITE 同时请求紧急私呼，紧急私呼状态为 MEPC 2（`emergency-pc-requested`）。

须把 MEPC 置 1（`emergency-pc-capable`）。仅当本次私呼的 MEPP 为 4（`confirm-pending`）才置为 1（`no-emergency`）；仅当原紧急请求 mcptt-info 体中 alert-ind 为 true 才把 MPEA 置为 1（`no-alert`）。不满足这个紧急分支并不取消验签失败后的释放要求。

**另查：** [其他响应与用户通知](on-demand-private-originating-responses.md)；[初始 INVITE 的业务寻址](on-demand-private-originating-invite.md)。

本页核对 TS 24.379 的使用条件和两端身份分工；不独立核验 TS 33.180 的密码算法，也不把适用于普通私呼的建呼密钥步骤推广至所有先接先通请求。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，§11.1.1.2.1.1（发起客户端）。[结构化记录](on-demand-private-originating-keying.json)
