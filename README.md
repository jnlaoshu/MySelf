# MySelf 自用代理配置仓库

> 更新：2027-01-01 规则上游迁移 C 方案三批完成（v2fly 多源）；Build 定时为北京时间每天 06:17。

## 目录结构

| 目录 | 内容 |
|---|---|
| `Egern/` | Egern 主配置 Profile.yaml、去广告模块 Module/、规则集 Rule/、小组件 Widget/ |
| `Clash/` | Clash 配置与规则集 Rule/ |
| `Mihomo/` | Mihomo 内核的 Clash Party / Clash Verge 配置与规则集 Rule/ |
| `Surge/` `Loon/` `QuantumultX/` `Shadowrocket/` `Stash/` | 各客户端配置、脚本与规则集 |
| `Script/` | 通用脚本（京东比价、黄历、网络信息等，见 `Script/README.md`） |
| `TikTokUnlock_README.md` | TikTok 区域解锁、换区与发布说明（各客户端目录内另有对应版本，互为补充） |
| `NOTICE.md` | 第三方上游来源与许可说明 |
| `sing-box/` | sing-box 配置 |
| `image/` | 策略组图标 |
| `.github/workflows/` | Build 每日北京时间 06:17 同步上游规则、Convert-and-Distribute 转换分发、ClearCommits |

## 维护状态

| 客户端 | 状态 |
|---|---|
| Egern | 现行（主配置） |
| Mihomo / Clash | 现行（规则集由工作流分发） |
| Surge / QuantumultX / Shadowrocket / Stash | 现行（配置与脚本引用，规则集由工作流分发） |
| Loon | 冻结（`Config.conf` 为 2024-10-27 旧配置，直引的 blackmatrix7 上游已归档；`Script.conf` 等脚本订阅仍保留引用） |
| sing-box | 现行（单配置文件） |

命名约定：模块文件用驼峰命名（如 `AudiAdBlock.yaml`）；Egern 原生模块为 `.yaml`，`.sgmodule` 为 Surge 格式模块的兼容引用（如 `SkipProxy.sgmodule` 与 `SkipProxy.yaml` 内容对应、格式不同，两者并存）；图标用驼峰命名，重复图标只保留一份。

规则集由工作流每日自动同步上游，并转换分发到各客户端目录。请勿手动修改各 `Rule/` 目录下的文件；手动增删请放 `Egern/Rule/Manual/`。

> 上游状态（2027-01-01 迁移）：blackmatrix7/ios_rule_script 已于 2026-11-28 归档冻结。14 组规则与 AIGC 已分三批迁至 v2fly/domain-list-community 多源（Lan、Twitter 另加 Loyalsoldier geoip；AIGC 保留 ConnersHua、Repcz 并加 SukkaW 合并；Netflix 只换域名，IP 段保留冻结版）。Direct、Apple、WeChat、BlockHttpDNS、YouTubeMusic 五组口径与 v2fly 不同，暂保留 blackmatrix7 冻结同步，待单独评估；Telegram 仍为 blackmatrix7（冻结）与 SukkaW 合并。Build 定时为北京时间每天 06:17，Convert 在 Build 成功后分发。各规则文件头的「规则来源」标明实际来源。

---
## 致谢与声明

源自网络，感谢分享。本仓库为个人自用配置，含去广告配置与会员/内购解锁、区域解锁等第三方脚本引用（Loon、Surge、Stash 等目录），各脚本来源见文件内 script-path 与 [NOTICE.md](NOTICE.md)。谨慎使用，风险自负。

### 特别感谢

* [qingr](https://surge.qingr.moe/) * [Semporia](https://github.com/Semporia)   * [mieqq](https://github.com/mieqq/mieqq)  * [app2smile](https://github.com/app2smile/rules)  * [Maasea](https://github.com/Maasea/sgmodule) * [ddgksf2013](https://github.com/ddgksf2013/ddgksf2013) * [xream](https://github.com/xream/scripts/tree/main) * [zqzess](https://github.com/zqzess/)
* [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) * [fmz200](https://github.com/fmz200/wool_scripts)   * [Hackl0us](https://github.com/Hackl0us)  * [ByteValley](https://github.com/ByteValley/NetTool/tree/main)   * [anker1209](https://github.com/anker1209/Scriptable)  
* [Fei](https://github.com/Infatuation-Fei/rule/tree/main/Stash/)  * [Brian](https://github.com/TributePaulWalker/Profiles)  * [Coldvvater](https://github.com/Coldvvater/Mononoke/tree/master)  * [Rabbit](https://github.com/Rabbit-Spec/Surge) * [Johnshall](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever) * [Repcz](https://github.com/Repcz/Tool) * [GetSomeCats](https://github.com/getsomecat/GetSomeCats) * [666OS](https://github.com/666OS/YYDS/tree/main/mihomo/config)   
* [Koolson](https://github.com/Koolson/Qure)   * [Orz-3](https://github.com/Orz-3)

规则集 Build 实际上游（与工作流引用同步，详见 [NOTICE.md](NOTICE.md)）：[v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)、[Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)、[AdGuard SDNS Filter](https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt)、[Cats-Team/AdRules](https://github.com/Cats-Team/AdRules)、[TG-Twilight/AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)、[SukkaW ruleset](https://ruleset.skk.moe/)、[ConnersHua/RuleGo](https://github.com/ConnersHua/RuleGo)、[Repcz/Tool](https://github.com/Repcz/Tool)、[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)（已归档冻结，部分规则仍保留其冻结版）。

### 免责声明

* 本仓库是个人自用配置的整理与同步，内容多为第三方上游规则集、脚本与图标的引用或搬运，版权归各原作者所有，许可口径见 [NOTICE.md](NOTICE.md)，以各上游仓库许可为准。
* 其中含会员/内购解锁、区域解锁类脚本，仅供个人学习与自用，使用可能违反相关服务条款或当地法规，并可能带来账号风险，请自行判断、后果自负。
* 不保证配置与脚本的合法性、准确性、完整性和持续可用性；上游变更或失效可能导致功能异常。
* 请勿将本仓库内容用于商业目的。如权利人认为内容侵权，请联系删除。
