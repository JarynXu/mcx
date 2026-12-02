# MCData 伙伴系统迁移配置：结构提纲和 XSD 不同

TS 24.484 V20.1.0，Rel-20 Stage 3，限 MCData 用户配置档的在网扩展。

## 提纲：位置和两个包装元素

适用条件：按本条结构提纲读取 OnNetwork 的 anyExt。

扩展可包含一个或多个 MigratablePartnerMCDataSystemInfo；可不配置该类记录。提纲给每条记录列出 PartnerMCDataSystemId/uri-entry 和 AccessInformationForPartnerMCDataSystem/mcptt-UE-initial-configuration。

依据：§10.3.2.1 9(i)(vi)(A)–(B)。

## XSD：URI 和初始配置根元素直接相邻

适用条件：按本版 XSD 的 MigratablePartnerMCDataSystemInfoEntryType 读取已声明类型。

该类型的顺序是直接的 PartnerMCDataSystemId（xs:anyURI）、直接引用的 mcpttiup:mcptt-UE-initial-configuration（两者各一且必需），再跟可选的 anyExt，末尾还可有零个或多个其他命名空间的元素（xs:any，namespace=##other，processContents=lax）。这段序列约束单条记录，不规定上层 OnNetwork/anyExt 中此类记录的专用上限。独立导入的配置 namespace 是 urn:3gpp:mcptt:mcpttUEinitConfig:1.0，schemaLocation 为 ue-init-config.xsd。该类型没有声明提纲中的 uri-entry 和 AccessInformationForPartnerMCDataSystem 两层包装，两种写法不等同。

依据：§10.3.2.3。

## URI 标识伙伴系统；内嵌的是通用 UE 初始配置

适用条件：解释伙伴系统标识或内嵌配置。

PartnerMCDataSystemId 标识该 MCData UE 可迁往的伙伴 MCData 系统。该元素不出现在所引 TS 24.483 的 MCData 用户配置档管理对象中。记录内嵌 §7.2 定义的 UE 初始配置；§7.2.1.0 的注说明，根元素虽保留 mcptt 名称，文档用于通用 MC 服务配置。

依据：§10.3.2.7、7.2.1.0 注、7.2.2.3。

## 边界

这是同版配置记录和结构差异，不证明某终端已获迁移授权、已注册或迁移成功；不以本页决定具体 XML 文档通过或拒绝验证，也不把该字段与通用伙伴接入流程混为一谈。

[3GPP 原文（TS 24.484 V20.1.0 ZIP）](https://www.3gpp.org/ftp/Specs/archive/24_series/24.484/24484-k10.zip)
