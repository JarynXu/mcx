# MCPTT 与 MCVideo 用户档：私呼媒体保护的权限

**`true` 表示用户获准保护私呼媒体，不表示必须启用，也不证明已经保护。** MCPTT 和 MCVideo 的表都管在网、离网私呼媒体的保密性与完整性。两表的默认句拼写不同：MCPTT 写的是声明中的字段名，MCVideo 的默认句多印了一个连字号。

依据：3GPP TS 24.484 V20.1.0，Release 20，Stage 3。分别读 MCPTT 用户档表 8.3.2.7-22 和 MCVideo 用户档表 9.3.2.7-21。

## 先看权限，不拿配置当运行结果

两表的指示都面向**为配置用户执行本业务始发参与功能的服务器**。两张表的 `true` 都说明该用户获准对在网和离网私呼的**媒体**作保密性与完整性保护；`false` 都说明该用户不获准作此保护。表没有因此命令服务器拒绝私呼，也没有说媒体必然明文。角色原文覆盖两种私呼的权限说明，不由它推断实际离网系统部署了服务器或使用了某条信令路径。

例如，档案里明确配置 `true`，能回答这项授权有没有，不能回答某次媒体是否已加密、完整性校验是否启用，或用了什么算法、密钥。只有 `false` 也不能判定某次呼叫已被拒绝。

## 两张表的默认句怎样读

| 业务 | 提纲、Schema 和取值表题中的字段 | 表的默认句 |
| --- | --- | --- |
| MCPTT | `allow-private-call-media-protection` | 表 8.3.2.7-22 明写该单连字号字段的语义默认是 `true`。在已定位的适用配置中确认该字段未配置，才用这条默认说明。 |
| MCVideo | `allow-private-call-media-protection` | 表 9.3.2.7-21 的 `true` 行在默认句写 `allow-private-call-media--protection`，默认 `true`。默认句多一个连字号，表题和字段声明没有。 |

MCVideo 的上下文像是指同一个字段，但本版文字没有把两个拼法对齐。不要把双连字号当成第二个声明字段、可互换的 XML 拼法，或把单连字号字段的缺项行为写成已确定的修正结果。也不能反过来断言默认是 `false`。明确配置的单连字号字段仍按该表的两行读。

## 找字段位置

两业务各自 §.1 的 11(b)(xxii) 都在用户档 `ruleset/rule/actions` 直接列 `allow-private-call-media-protection`，不是 `OnNetwork` 或 `OffNetwork` 块内的一项。各 §.3 均在各自命名空间全局声明它是 `xs:boolean`，无 `default` 或 `fixed`。默认句是数据语义，不是 Schema 自动补写 XML。档案只读了一部分、值异常或未确认适用档案，都不等于确认字段缺项。§8.3.2.6、§9.3.2.6 有整档 Schema 要求，未列这项专用 409。

本版都将字段对应到所引 TS 24.483 [4] 的 `AllowedMediaProtection`：MCPTT §5.2.24、MCVideo §13.2.38N。这里只定位外引，不核 MO 正文、算法或密钥流程。[MCPTT 信令保护](mcptt-on-network-signalling-protection-config.md)和[MCVideo 信令保护](mcvideo-mcdata-signalling-protection-config.md)是业务配置的另一层；[对端 KMS URI](mcvideo-mcdata-user-profile-peer-kms-uri.md)另查密钥服务定位。[MCVideo 私呼发起与受邀参与](mcvideo-user-profile-private-call-origin-and-participation.md)另查是否有权发起或参与呼叫。

查 MCPTT 私呼的话权控制信令，请看[用户的话权信令保护许可](mcptt-user-profile-private-call-floor-control-protection.md)；媒体项的默认值不适用于该项。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcptt-mcvideo-user-profile-private-call-media-protection.json)
