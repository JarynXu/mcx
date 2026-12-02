# 预建立会话的环境监听 REFER：控制功能、私呼权限与应答

Rel-19 TS 24.379 V19.4.0。适用于预建立会话中收到环境监听 SIP REFER 的发起侧参与功能（PF），仅涵盖步骤 8–15。

## 确定控制功能的 PSI

进入步骤 8。 PF 须按发起人 MCPTT ID 关联的环境监听服务确定控制功能（CF）的公共服务标识（PSI）。PSI 可标识主系统或伙伴系统的 CF；若伙伴系统在另一信任域，PSI 可标识伙伴入口网关，主系统也可经出口网关转发 SIP 请求。规范未定义 PSI 确定方法或经出口网关的路由方法。（§11.1.6.3.1.4；step 8、NOTEs 1–5）

## 无法确定控制功能

PF 无法确定发起人 MCPTT ID 所对应环境监听服务的 CF。 须拒绝 REFER，返回 404，Warning 为 142，并停止剩余步骤。（§11.1.6.3.1.4；step 9）

## 检查发起私呼的权限

PF 上的用户配置档缺少 `<allow-private-call>` 或该值为 false。 须拒绝预建立会话请求，返回 403，Warning 为 107。原句一处称拒绝的请求为 REFER，另一处称响应发给 SIP INVITE；本步骤没有另写停止剩余步骤的指令。（§11.1.6.3.1.4；step 10）

## 检查目标是否在许可范围内

用户配置档中 `<PrivateCall>` 存在且至少有一条 `<entry>`；请求引用的资源列表中每条目标 URI 都不匹配任何许可条目；且配置档未允许呼叫列表外用户。 须返回 403，Warning 为 144，并停止剩余步骤。该处原文将被拒的请求称为发起侧 PF 的 SIP INVITE。（§11.1.6.3.1.4；step 11）

## 不建立隐式订阅

REFER 同时含 Refer-Sub: false 和 Supported: norefersub。 须按 TS 24.229 以及所引 RFC 处理 REFER，不建立隐式订阅。响应中的 Refer-Sub: false 表示未创建隐式订阅。（§11.1.6.3.1.4；step 12、NOTE 6）

## 向客户端应答 REFER

流程到达步骤 13–15。 PF 须为 REFER 生成最终 200 OK，在 Feature-Caps 加入 g.3gpp.mcptt.ambient-listening-call-release，并向 MCPTT 客户端发送应答。注 7 将可解除该环境监听通话的发起人区分为 remote-init 的发起者或 local-init 的发起方。（§11.1.6.3.1.4；steps 13–15、NOTE 7）

## 适用边界

步骤 10 同时写到拒绝 REFER 和对 INVITE 返回响应；步骤 11 写到拒绝 INVITE。按原文记录，不据此确定两处实际应答的事务。REFER 的 200 OK 不表示下游 INVITE 已成功或监听已建立。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=484)。

## 相关主题

- [同一 REFER 的主叫身份、资源列表及监听类型准入](preestablished-ambient-listening-refer-admission.md)
