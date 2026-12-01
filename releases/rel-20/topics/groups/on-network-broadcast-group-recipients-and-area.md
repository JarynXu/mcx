# 在网广播组通信：须送达哪些成员，能否按地理区域广播？

**接收对象是广播组中在网的成员。** MCX 业务须把本业务内的在网广播组通信送达这些成员。他们可以是该业务系统的全体用户，也可以只是其中一部分。例如广播组只有部分用户，即使组外用户也在网，R-6.5.1-001 也没有要求把这次广播送给他们。“须送达”是对业务的要求，不是某一终端本次已收到的证据。

**地理范围是另一项要求。** 同一 MCX 业务须支持面向动态划定的地理区域（`dynamically defined geographic area`）进行广播组通信。R-6.5.1-002 没有要求每次广播都按区域发送，也没说人一进区就自动入组。要查管理员能否限制某个业务组只能由区内成员使用，见[组使用的地理范围](on-network-group-use-settings.md)；要查业务须支持终端[自动归属哪些广播组](on-network-broadcast-affiliation-and-user-revocation.md)，见 §6.4.4。此处两条要求都不规定加入或终止通信的流程。 查[广播发起时可终止哪些其他组通信](on-network-broadcast-group-termination.md)，见 §6.5.2、§6.5.3。

**MCData 不适用这两项要求。** 对照 §6.5.1 的规范性适用行，MCPTT 表 A.1（印刷页 73）和 MCVideo 表 B.1（页 84）都列出 -001、-002；MCData 表 C.1（页 95）明写 `NA`，不是漏列。该行不能用来断言 MCData 禁止实现广播。查[临时广播组的创建与发送限制](temporary-broadcast-group-creation-and-transmission.md)时，要另按 §6.6.3 的适用表。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) 第 6 章（在网，印刷页 31）、§6.5.1 R-6.5.1-001/-002（页 35）及规范性表 A.1/B.1/C.1 · [来源记录](../../sources.json) · [结构化记录](on-network-broadcast-group-recipients-and-area.json)
