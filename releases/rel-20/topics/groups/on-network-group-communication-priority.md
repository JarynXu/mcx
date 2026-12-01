# 在网组通信：传输和呈现的相对优先级怎么分？

**先看在比较谁，再看比传输还是呈现。** 在网时，MCX 业务须提供机制，在下面四种情形中都能动态、实时地建立相对优先级。

| 比较对象 | 传输（transport） | 呈现（presentation） |
| --- | --- | --- |
| 不同的 MCX 业务组通信之间 | R-6.4.7-001 | R-6.4.7-002 |
| MCX 业务组通信与其他流量之间 | R-6.4.7-003 | R-6.4.7-004 |

例如，两路组通信 A 和 B，可以把 A 的传输优先级设得比 B 高（-001）。由此不能判定 A 的呈现优先级也更高，呈现另查 -002。若比较的是组通信 A 与其他流量，传输查 -003，呈现查 -004。后两项没有规定组通信必然优先。

§3.1 把 MCX 业务组通信定义为某项 MCX 业务的组通信（印刷页 10）。这里比较的是**通信**，不是把组 ID 排序；-001/-002 没有把比较限定为不同组 ID。能在当时建立相对优先级，不等于每次都要调整，更不等于某次传输或呈现已经按该次序发生。条文没有指定队列处理、话权授予或承载 QoS 映射。

若问不同 MCX 业务怎样一起决定各数据流的优先级，查[跨业务的数据流优先级](../calls/cross-service-data-flow-priority.md)。若在查用户档的相对呈现优先级字段，见 [MCVideo、MCData 用户档](../identity/mcvideo-mcdata-user-profile-group-presentation-priority.md)，不要把字段取值当作本节的动态排序算法。若比较对象包含私用通信，查[私用通信的相对优先级](../calls/private-communication-relative-priority.md)的 §6.7.4。

§6.4.7 四项正文在印刷页 34。规范性表 A.1（MCPTT，页 73）、B.1（MCVideo，页 84）、C.1（MCData，页 95）都在本条下列齐四项。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) §3.1、§6.4.7 及表 A.1/B.1/C.1 · [来源记录](../../sources.json) · [结构化记录](on-network-group-communication-priority.json)
