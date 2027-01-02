# 第三方来源与许可说明（NOTICE）

本仓库为个人自用配置整理，不设统一 LICENSE。仓库内规则集、脚本与图标多为第三方上游的引用、同步或搬运，版权归各原作者所有；具体许可类型以各上游仓库的许可为准，本文件不替代上游许可文本。

## 规则集上游（Build 工作流实际引用）

- [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)：域名规则多源（2027-01-01 起主要来源）
- [Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)：Lan、Twitter 等 IP 段
- [AdGuard SDNS Filter](https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt)：广告过滤规则
- [Cats-Team/AdRules](https://github.com/Cats-Team/AdRules)：广告规则
- [TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)：广告规则
- [SukkaW ruleset](https://ruleset.skk.moe/)：AIGC、Telegram 等规则
- [ConnersHua/RuleGo](https://github.com/ConnersHua/RuleGo)、[Repcz/Tool](https://github.com/Repcz/Tool)：AIGC 等规则
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)：已于 2026-11-28 归档冻结；Direct、Apple、WeChat、BlockHttpDNS、YouTubeMusic、Telegram、Netflix IP 段等仍保留其冻结版，Loon 旧配置亦直引其规则

各规则文件头的「规则来源」标明该文件的实际来源，与本表不一致时以文件头为准。

## 脚本上游

各客户端目录与 `Script/` 下的脚本，来源以文件头注释与 script-path 引用为准，主要上游包括 NobyDa、PoetryU、blackmatrix7、ddgksf2013、fmz200、app2smile、mieqq、zZPiglet、yichahucha、zwf234、Alex0510、nzw9314、ByteValley、LucaLin233、Rabbit-Spec、smartmimi、wf021325、Semporia（TikTok 解锁）等。其中含会员/内购解锁、区域解锁类脚本，仅供个人自用，风险自负。

## 图标

`image/` 下策略组图标来源不一（部分源自 Koolson/Qure、Orz-3 等图标集，逐个出处待补，见 `image/README.md`），版权归原作者所有，以各上游许可为准。

## 本仓库自有内容

主配置的策略组织、手动规则集（`Egern/Rule/Manual/`、Bank、Douyin 等）与文档为仓库维护者自用整理；如需引用，请注明出处并自行核对其中第三方部分的许可。
