# MySelf 自用代理配置仓库

> 更新：2027.01.01 规范整理（自有链接统一 main 分支、失效引用清理、Egern 主配置同步 v13）

## 目录结构

| 目录 | 内容 |
|---|---|
| `Egern/` | Egern 主配置 Profile.yaml、去广告模块 Module/、规则集 Rule/、小组件 Widget/ |
| `Clash/` | Clash 配置与规则集 Rule/ |
| `Mihomo/` | Clash Party / Clash Verge 配置与规则集 Rule/ |
| `Surge/` `Loon/` `QuantumultX/` `Shadowrocket/` `Stash/` | 各客户端配置、脚本与规则集 |
| `Script/` | 通用脚本（京东比价、黄历、网络信息等） |
| `sing-box/` | sing-box 配置 |
| `image/` | 策略组图标 |
| `.github/workflows/` | Build 每日同步上游规则、Convert-and-Distribute 转换分发、ClearCommits |

规则集由工作流每日自动同步上游并转换分发到各客户端目录，请勿手动改 Rule/ 下文件（手动增删放 `Egern/Rule/Manual/`）。

> ⚠️ 上游状态（2027.01.01 核查）：主要规则上游 blackmatrix7/ios_rule_script 已于 2026-11-28 被作者归档（只读），最后提交 2026-10-27，规则不再更新；归档不影响文件访问，同步工作流仍可正常拉取，但拉到的是冻结内容，规则会随时间逐渐过时。AdBlock（AdGuard/AdRules/AWAvenue）与 AIGC、Telegram 的其他合并源不受影响。替代上游迁移待定，确定前维持现状。

---
# 源自网络，感谢分享！自用配置，谨慎使用！

### 特别感谢：

* [qingr](https://surge.qingr.moe/) * [Semporia](https://github.com/Semporia)   * [mieqq](https://github.com/mieqq/mieqq)  * [app2smile](https://github.com/app2smile/rules)  * [Maasea](https://github.com/Maasea/sgmodule) * [ddgksf2013](https://github.com/ddgksf2013/ddgksf2013) * [xream](https://github.com/xream/scripts/tree/main) * [zqzess](https://github.com/zqzess/)
* [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) * [fmz200](https://github.com/fmz200/wool_scripts)   * [Hackl0us](https://github.com/Hackl0us)  * [ByteValley](https://github.com/ByteValley/NetTool/tree/main)   * [anker1209](https://github.com/anker1209/Scriptable)  
* [Fei](https://github.com/Infatuation-Fei/rule/tree/main/Stash/)  * [Brian](https://github.com/TributePaulWalker/Profiles)  * [Coldvvater](https://github.com/Coldvvater/Mononoke/tree/master)  * [Rabbit](https://github.com/Rabbit-Spec/Surge) * [Johnshall](https://github.com/Johnshall/Shadowrocket-ADBlock-Rules-Forever) * [Repcz](https://github.com/Repcz/Tool) * [GetSomeCats](https://github.com/getsomecat/GetSomeCats) * [666OS](https://github.com/666OS/YYDS/tree/main/mihomo/config)   
* [Koolson](https://github.com/Koolson/Qure)   * [Orz-3](https://github.com/Orz-3)

### 免责声明：

* 本项目涉及的脚本仅用于资源共享和学习研究，不能保证其合法性、准确性、完整性和有效性，请根据情况自行判断。
* 间接使用该项目的任何用户，包括但不限于建立 VPS 或在某些行为违反国家/地区法律或相关法规的情况下进行传播，本项目对于由此引起的任何隐私泄漏或其他后果概不负责。
* 请勿将本项目的任何内容用于商业或非法目的，否则后果自负。
* 如果任何单位或个人认为该项目的脚本可能涉嫌侵犯其权利，则应及时通知并提供身份证明、所有权证明，我们将在收到认证文件后删除相关脚本。
* 对任何脚本问题概不负责，包括但不限于由任何脚本错误导致的任何损失或损害。
* 您必须在下载后的 24 小时内从计算机或手机中完全删除以上内容。

