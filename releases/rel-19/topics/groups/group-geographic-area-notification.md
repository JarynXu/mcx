# 进出 MCPTT 组地理区域：通知回执与组归属

Rel-19，TS 24.379 V19.4.0，Stage 3；在网 MCPTT 客户端实际收到 §12.1.1.4 命名的组地理区域进出 SIP MESSAGE 通知。

客户端先向发来通知的参与 MCPTT 功能（PF）回 SIP 200 (OK)，再按 `application/vnd.3gpp.mcptt-info+xml` 正文中的 `group-geo-area-ind` 处理 **PF 指示的组**：

| 区域标记 | 客户端必须做什么 | 可以提示什么 |
| --- | --- | --- |
| `true` | 执行 §9.2.1.2，发起归属（affiliation）。 | 已进入组地理区域。 |
| `false` | 执行 §9.2.1.2，发起撤销归属（de-affiliation）。 | 已离开组地理区域。 |

调用的是组归属程序，不是改变当前选组、加入通话或发送 BYE。通知的 200 不证明后续归属成功，不用等归属过程完成或显示提示才回。要看归属的请求与结果，分别查 [PUBLISH 请求](explicit-affiliation-publish.md)、[撤销归属请求](explicit-deaffiliation-request.md)和[归属结果观察](explicit-affiliation-observation.md)。不要把用户手动撤销归属的额外条件加到地理通知的入口。

未进入该条命名的通知处理时，不能用本页处置任意 MESSAGE。第 2 项只列明确的 `true` 和 `false`，未给缺项或其他字段值设默认动作。本页不展开区域判定或服务器如何构造通知。

如果是 `emergency-alert-area-ind`，查[紧急告警区域](../emergency/emergency-alert-area-notification.md)。[MCData 的组地理区域](../mcdata/group-geographic-notification.md)有同名标记，MIME 和调用程序不同。

依据：[TS 24.379 V19.4.0 §12.1.1.4 第 1、2 项](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=543)，印刷页 542。[结构化条件](group-geographic-area-notification.json)。
