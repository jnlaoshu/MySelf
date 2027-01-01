# 手动增删规则

本目录供手动调整规则集，工作流每日北京时间 06:17 同步时合并生效。

- 追加：`Egern/Rule/Manual/{规则名}.txt`，内容追加到对应规则集的合并结果中。
- 排除：`Egern/Rule/Manual/{规则名}.exclude.txt`，包含其中关键字的行将被过滤掉。
- 例外：`Manual/AdBlock.txt` 只接受 `DOMAIN,` 开头的行，其余类型直接报错。
