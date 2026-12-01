# 未连接服务网络的 MCX 终端：中继该提供什么业务？

**MCX 终端到网络中继业务须向当前未连接到服务网络的 MCX 终端提供在网 MCX 业务。** “在网”描述的是提供的业务；“当前未连接”（`not currently connected to the serving network`）描述的是终端。义务落在中继业务（MCX UE-to-Network Relay service），不是要求这台终端搜索中继。（R-6.4.8-001，印刷页 34）

有网络覆盖，不等于终端当前已经连接。也不能把“当前未连接”换成“无法从 3GPP 网络获得服务”。后一个条件出现在[覆盖扩展的终端搜索要求](prose-coverage-extension.md)；[尝试使用合适中继](prose-relay-requirements.md)另查 §5.14。§6.4.8 位于一般组通信之下，但这一句没有写“已归属某组”才属于服务对象。它不规定如何发现或接入中继、何时切换，也不能用来证明一次通信已经经由中继。

**三项业务均列这条要求。** MCPTT 的表 A.1（页 73）、MCVideo 的表 B.1（页 84）、MCData 的表 C.1（页 95）在 §6.4.8 下均直接列出 R-6.4.8-001。

依据：[3GPP TS 22.280 V20.2.0（Rel-20，Stage 1）](https://www.3gpp.org/ftp/Specs/archive/22_series/22.280/22280-k20.zip) 第 6 章、§6.4.8、规范性表 A.1/B.1/C.1 · [来源记录](../../sources.json) · [结构化记录](on-network-ue-to-network-relay-service.json)
