# MCPTT 用户配置档：本地发起环境监听查哪项请求许可？

看请求用户配置档的 `allow-request-locally-initiated-ambient-listening`。TS 24.484 V20.1.0 表 8.3.2.7-41：`true` 表示该 MCPTT 用户获准提出本地发起环境监听呼叫的请求，`false` 表示未获准提出这类请求。这里规定的是**提出请求的许可**，不是某次请求已通过或呼叫已建立。

字段位于规则的 `actions` 下的 `anyExt`，是可列项。§8.3.2.1 第 11(b)(xxxviii)(D) 把 `ambient -listening` 多写了一个空格；§8.3.2.3 的全局 XML 声明和表 41 使用上面的字段名。该声明为 `xs:boolean`，无 `default` 或 `fixed`；表 41 只解释明示的两种值，不把缺项当作明示 `false`，也没有给缺项指定业务默认。

本地发起和[远程发起的请求权限](remote-mcptt-request-permissions.md)分属表 41 和表 40，不用一项的值判定另一项。表 41 前文把本项对应到 TS 24.483 §5.2.48S 的 `AllowedLocallyInitiatedAmbientListening`，表值将请求程序指向 TS 24.379。本页未用这两个引用推断运行行为。

[3GPP 原文归档](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip) · [来源与版本](../../sources.json) · [结构化记录](locally-initiated-ambient-listening-request-permission.json)
