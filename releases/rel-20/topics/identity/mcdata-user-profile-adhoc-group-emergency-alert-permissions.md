# MCData 用户档：临时组紧急告警与用告警组建立数据通信

**能激活临时组紧急告警，不等于能用同一组建立数据通信。** MCData 用户档为两件事分别设权。若只配置了激活权限，不能据此认定该用户有权建立数据通信。

依据：3GPP TS 24.484 V20.1.0（Release 20，Stage 3）§10.3.2.7。四张表中，`true` 表示**该 MCData 用户**获准做本行的事，`false` 表示不获准。配置指示的对象是为该用户执行相应参与功能的 MCData 服务器。

| 用户要做的事 | 用户档字段 | 服务器角色 | 取值表 |
| --- | --- | --- | --- |
| 激活临时组紧急告警 | `allow-activate-adhoc-group-emergency-alert` | 始发参与功能 | 10.3.2.7-26 |
| 取消临时组紧急告警 | `allow-cancel-adhoc-group-emergency-alert` | 始发参与功能 | 10.3.2.7-27 |
| 接收这项告警的参加者信息 | `allow-to-recv-adhoc-group-emergency-alert-participants-info` | 终接参与功能 | 10.3.2.7-28 |
| 用这项告警所用的临时组建立临时组**数据通信** | `allow-to-setup-data-comn-using-emergency-alert-adhoc-group` | 始发参与功能 | 10.3.2.7-29 |

取消表没有说明只限自己发起的告警，也没有授予取消任意用户告警的权限。若查任意用户设备上的在网告警，读[通用紧急告警的取消范围](mcdata-user-profile-emergency-alert-permissions.md)。接收信息时也要分清对象：表 -28 管**告警**的参加者信息，表 -34 管**数据通信**的参加者信息。

表 -29 限定要使用哪个组：就是这项告警所用的临时组。表 -30 的 `allow-adhoc-group-data-comn` 管请求临时组数据通信，没有这个用组条件，也没写仅限普通优先级。两张表没有给出谁覆盖谁；即使 -29 为 `true`，也不表示系统在激活告警后会自动建立数据通信。语音或视频建呼查[MCPTT 与 MCVideo 的对应字段](mcptt-mcvideo-user-profile-adhoc-group-emergency-alert-permissions.md)，业务系统是否支持在网临时组数据通信则查[业务配置](mcdata-on-network-adhoc-group-data-config.md)。

## 配置放在哪里，字段缺失怎么读？

§10.3.2.1 第 11(b)(xx) 项 P 至 S 把四项列在 `ruleset/rule/actions/anyExt`。通用紧急告警的三项是 `actions` 的直接子项，不能按同一路径找。§10.3.2.3 将这四个 MCData 字段分别声明为 `xs:boolean`，没有 `default` 或 `fixed`。取值表也没给缺项默认值；确认没配置该项和明确写了 `false` 是两件事。§10.3.2.6 要求整份文档符合 Schema，未为这四项单列 HTTP 409 条件。

## 表 -26 的外引不一致

激活表的 `true` 行印作 **TS 24.281 [25]**，`false` 行和表 -27 至 -29 的六行都印作 **TS 24.282 [25]**。本版 §2 的 [25] 是 TS 24.282（MCData 信令），[28] 才是 TS 24.281（MCVideo 信令）。不一致的是外引；两行的用户都是 MCData 用户，动作都是激活临时组紧急告警。不能据此将 `true` 行改判为 MCVideo 授权，或断定必须执行哪一个外部过程。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](mcdata-user-profile-adhoc-group-emergency-alert-permissions.json)
