# 环境监听：受邀端自动启动与角色缓存

Rel-19 TS 24.379 V19.4.0。限受邀 MCPTT 客户端处理初始环境监听 INVITE，且请求未在前序步骤被拒绝，流程到达以下相应步骤。

## 资源优先头可检查，自动启动须执行

受邀客户端继续处理收到的 INVITE。 客户端可检查 `Resource-Priority` 是否出现，并可按 TS 24.229 对收到的头域作进一步处理，处理动作不由本规范定义。客户端须执行 §6.2.3.1.1 的自动启动流程；注 2 说明两种发起类型的双方均用自动接听。（§11.1.6.2.1.2；steps 4–5 and NOTE 2）

## 同一发起类型在受邀端映射为固定角色

收到的 INVITE 的 `application/vnd.3gpp.mcptt-info+xml` 正文含环境监听类型。 若 `ambient-listening-type` 为 `remote-init`，须缓存本端为被监听方；若为 `local-init`，须缓存本端为监听方。（§11.1.6.2.1.2；steps 7(a) and 8(a), with their guards）

## 类型值和角色分开缓存

受邀客户端按第 9 步处理收到的 INVITE。 须把该 MIME 正文中的 `ambient-listening-type` 值缓存为本次环境监听类型；它不是前两步计算出的本端角色。（§11.1.6.2.1.2；step 9）

## 适用边界

只说明自动启动入口和本地缓存，不把启动动作当成媒体已建立、话权已授予或其他参与方状态。此页不规定未识别类型的默认角色。

[规范原文](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=476)。

## 相关主题

- [容量与资源的前序拒绝](ambient-listening-terminating-capacity-rejection.md)
- [条件性验签与认证失败](ambient-listening-terminating-security.md)
- [按需环境监听的总体时序](ambient-listening-ondemand.md)
- [预建立会话的受邀端入口](preestablished-ambient-listening-client-setup.md)
