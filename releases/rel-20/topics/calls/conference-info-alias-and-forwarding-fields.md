# 会议状态 XML 怎样区分参与者的功能别名、转接人和转接目标？

Rel‑20 的 MCPTT 在 RFC 4575 的 `application/conference-info+xml` 正文中扩展了两类信息。**功能别名**表示某位用户和这个 MCPTT 组关联的别名：Schema 在 `functional-alias` 声明前的注释把它放在 `endpoint` 下，类型是 `xs:anyURI`。**转接信息**在呼叫转接时描述每位用户的转接原因、谁转的、转到谁，以及当时用的目标身份。别名的编码不等于客户端一定要显示它；显示条件见[客户端收到会议状态通知后的处理](conference-client-subscribe-and-notify.md)。

**一条转接记录怎样读？** `forwarding-info-list` 可以含零到多条 `forwarding-info`。每条记录用 `xs:sequence` 定义下列五个子元素；五项均未另设出现次数，因此各一次，顺序如下：

| 顺序 | 元素 | 对应的信息 |
|---|---|---|
| 1 | `forwarding-reason` | 本用户的呼叫转接原因。原文所列原因类型限制为四个字符串：`immediate`、`no-answer`、`manual-input`、`migrated`。 |
| 2 | `forwarded-by-mcptt-id` | 执行转接的用户的 MCPTT ID（`xs:anyURI`）。 |
| 3 | `forwarding-target-id` | 转接结果所指向的目标 MCPTT ID（`xs:anyURI`）。 |
| 4 | `forwarding-target-orig-id` | 转接时使用的目标 URI（`xs:anyURI`），与上一项的结果 ID 分开表达。 |
| 5 | `forwarding-target-is-functional-alias` | 转接所用目标身份是否为功能别名（`xs:boolean`），不是别名 URI 本身。 |

**解析时要区分两个命名空间。** 表 10.1.3.6.1.2-1 用 `mcpttConfInfo` 对应扩展命名空间 `urn:3gpp:ns:mcpttConfInfo:1.0`；表注把 `urn:ietf:params:xml:ns:conference-info` 指定为正文的默认命名空间，不加前缀。扩展 Schema 本身给出 `elementFormDefault="qualified"`、`attributeFormDefault="unqualified"`。本版的表题写成 `application/pidf+xml`，但小节标题和引言指向 conference-info，表注也写会议状态正文；不能凭表题把扩展当作 PIDF 格式。

**按原样使用 Schema 时留意原因类型。** `forwarding-reason` 上的 `type` 字面写作 `forwardingReasonType`，无前缀；同一段中对 `ForwardingInfoType` 等自定义类型的引用却带 `mcpttConfInfo:`。列出的 Schema 根元素没有声明默认命名空间。上表给出原文的类型声明和值，不把该无前缀引用改写成规范要求，更不据此断言这段 Schema 可直接用于校验。

依据：[3GPP TS 24.379 V20.1.0 原文](https://www.3gpp.org/ftp/Specs/archive/24_series/24.379/24379-k10.zip)，Rel‑20，Stage 3，§10.1.3.6.1.1、§10.1.3.6.1.2（Schema 与表 10.1.3.6.1.2-1）。
