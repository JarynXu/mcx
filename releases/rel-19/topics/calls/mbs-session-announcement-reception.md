# MCPTT 5G MBS：客户端收到公告后保留、替换还是丢弃？

收到适用的 MBS 公告后，MCPTT 客户端逐项看 `mbs-service-areas` 是否出现，再用 `mbs-session-id` 查已存记录。§14B.3.2 回引 §14.3.2 的接收入口，并按 §L.3.4 作术语映射：SIP MESSAGE 的 `P-Asserted-Service` 含 `urn:urn-7:3gpp-service.ims.icsi.mcptt`，且 `application/vnd.3gpp.mcptt-mbs-usage-info+xml` 正文含 `announcement` 项。

| 5G 公告项 | 客户端必须怎样处理 |
| --- | --- |
| 有 `mbs-service-areas`，已存相同 `mbs-session-id` | 用收到的公告项替换整条旧项。 |
| 有 `mbs-service-areas`，没有同 ID 旧项 | 保存收到的公告项。 |
| 没有 `mbs-service-areas` | 按 `mbs-session-id` 丢弃先前保存的对应公告。 |

比较的是会话 ID，不是服务区 ID。区域元素有没有出现，也不同于客户端是否位于该服务区。缺失分支没有为找不到同 ID 的旧记录规定额外响应。

## 关联和清理仍走旧流程

区域元素出现时，第 1(c) 步复用旧流程第 1 步余项：将收到的公告关联到 SDP、`GPMS` 和 `P-Asserted-Identity` 所给的公告参与功能业务身份。通用子信道的 SDP 媒体行若含步骤 1(f) 指定的 `a=key-mgmt`、`mikey` 和 MIKEY-SAKKE `I_MESSAGE`，客户端在以下任一情形须返回 SIP 488、Warning 136 并停止余项：发起者 URI 不匹配服务 PF 的公共业务身份，或该消息认证失败。条款没有规定回滚缓存。流程未在前一步停止时，客户端在进入公告会话可用的服务区时按引用步骤监听通用子信道，并检查是否满足状态上报条件。

区域元素缺失时，第 2(b) 步复用旧第 2 步余项：解除与已存 SDP 的关联、停止监听通用子信道。**只有没有其他已存公告仍关联这份 SDP，才删除 SDP。** 客户端还检查状态上报条件。

5G MBS 与 4G MBMS 共存时，第 3 步对 LTE 承载信息直接按 §14.3.2 处理，用 `TMGI` 和 `mbms-service-areas`，不改成 5G 的字段。[LTE 公告和反馈](mbms-announcement-listening-feedback.md)另查。

## 发送端可省略，不改变接收端的缺失分支

[首次公告](mbs-initial-session-announcement.md)第 6(a)(v) 步允许提供一个或多个服务区 ID。§F.2A.2 的 XSD 允许省略外层 `mbs-service-areas`；外层出现时，所列类型至少需要一个 `mbs-service-area-id`。空容器不符合这个声明，不能把空值当作元素缺失。发送侧的可选性不等于接收侧保留旧项，也不表示默认全域。

缓存动作不证明后续校验通过、无线加入、收到媒体、已发状态报告或整个会话已删除。参见[发送侧更新与撤销](mbs-session-announcement-update-and-cancellation.md)和[参与功能如何处理客户端反馈](mbs-listening-and-de-announcement-reception.md)。

依据：TS 24.379 V19.4.0 [§14B.3.2，印刷页 600](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=601)；[§14.3.2，页 589–590](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=590)；[§L.3.4，页 814–815](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=815)；[§14B.2.2.2 第 6(a)(v) 步，页 597](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=598)；[§F.2A.2，页 737–738](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=738)。[结构化记录](mbs-session-announcement-reception.json)
