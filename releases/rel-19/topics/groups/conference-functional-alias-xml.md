# MCPTT 会议状态里的功能别名放哪？怎样读印刷 XSD？

在 `application/conference-info+xml` 的 `user/endpoint` 下找 `mcpttConfInfo:functional-alias`。它描述**这个用户与这一个 MCPTT 组的功能别名关系**。表 10.1.3.6.1.2-1 给扩展前缀 `mcpttConfInfo` 绑定 `urn:3gpp:ns:mcpttConfInfo:1.0`；会议信息正文默认用 `urn:ietf:params:xml:ns:conference-info`。扩展元素不属于默认的 conference-info 命名空间，也不是 `user` 上的属性。[TS 24.379 V19.4.0 §10.1.3.6.1.1–.2，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)；[命名空间表及注，印刷页 364](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=365)。

## 什么时候带，值从哪来？

控制功能生成这份会议状态通知时，按组呼类型和参与者来源选：

| 组呼或参与者 | §6.3.3.4 给出的来源 |
| --- | --- |
| 预安排组呼或 chat 组呼 | `endpoint` 可带一个 `functional-alias`，表示用户与本次通知所针对组绑定的功能别名。 |
| ad hoc：主动发起、加入或重入的参与者 | `endpoint` 同样可带一个 `functional-alias`。控制功能取条文所指 SIP INVITE 中与该参与者 MCPTT ID 对应的 `functional-alias-URI`。 |
| ad hoc：受邀参与者 | 可取按 §17.4.6.1 随 MCPTT ID 保存的受邀别名，或受邀客户端在入站 SIP `200 OK` 的 `connected-functional-alias-URI` 所示的参与别名。两值都有时，控制功能依本地策略选一个；本段未指定哪一个优先。 |

没带可选别名，不足以断定没有绑定。字段是在通知中报告别名，不会替用户执行绑定。[§6.3.3.4 会议信息正文第 2(b)(iii)–(iv) 与注 1，印刷页 152](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=153)。

## 为什么会在校验这份 XSD 时就报错？

p363 把 `functional-alias` 直接声明在 `xs:schema` 下，类型写 `xs:anyURI`，还写了 `use="optional"`。后一个属性不在 XML Schema 允许的 `xs:element` 声明属性中。用两种校验器加载**未改的印刷片段**：libxml2 2.14.6 和 OpenJDK 21.0.13.1 自带的 Xerces 都能把它读成 XML，但都在编译 XSD 时指出 `use` 不允许。错误出在 **schema 文档**，不是某份 `NOTIFY` 里的别名值。预安排和 chat 里“可带一个”的依据是上面的生成正文，不是这里的 `use`。[§10.1.3.6.1.2 印刷 XSD，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)；[W3C XML Schema Part 1 §3.3.2](https://www.w3.org/TR/2004/REC-xmlschema-1-20041028/)。

ad hoc 的生成正文写到 `functional-alias` “包含”信令里点名的 URI 元素；印刷声明却给出 `xs:anyURI` 简单类型，只描述 URI 值，不能声明嵌套的 XML 元素。这里保留正文与印刷声明的差别，只说明 URI 来自哪里，不判定可以把原信令标签原样嵌进去，也不给替代 schema。[§6.3.3.4 第 2(b)(iv)，印刷页 152](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=153)；[§10.1.3.6.1.2，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)；[W3C Structures §3.3.4](https://www.w3.org/TR/2004/REC-xmlschema-1-20041028/)；[W3C Datatypes §3.2.17](https://www.w3.org/TR/2004/REC-xmlschema-2-20041028/#anyURI)。

p364 的命名空间表题写的是 `application/pidf+xml`，而本节标题和生成正文指定 `application/conference-info+xml`。这处印刷差异不能用来把会议信息转为 PIDF。以上只核 **V19.4.0**，不推定新版一样，也不替设备作接收或互通判断。[§10.1.3.6.1 标题，印刷页 363](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=364)；[表 10.1.3.6.1.2-1，印刷页 364](https://www.etsi.org/deliver/etsi_ts/124300_124399/124379/19.04.00_60/ts_124379v190400p.pdf#page=365)。

要查[普通会议状态订阅和通知](conference-state.md)、[向对侧转发通知](conference-peer-notify-forwarding.md)或[按文档版本合并](conference-state-merge.md)，按各自的入口判断。
