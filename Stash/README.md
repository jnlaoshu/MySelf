# Stash 自用配置

源自网络，感谢分享。自用配置，谨慎使用。

仅搬运与同步上游配置和脚本，不维护脚本本身。

> 性质说明：本目录含去广告配置与 TikTok 区域解锁等解锁类内容，均为第三方上游（来源见各文件内引用），使用风险自负。

### 全局配置

* [Config.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Stash/Config.yaml)
* [Default.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Stash/Default.yaml)

### 覆写脚本
* [Script](https://github.com/jnlaoshu/MySelf/tree/main/Stash/Script)

### TikTok 区域解锁

* [TikTok](https://github.com/jnlaoshu/MySelf/tree/main/Stash/Script/TikTokUnlock) 区域解锁、换区，以及发布视频、直播、点赞评论说明

### 使用说明

1. 导入配置：选择「从 URL 下载」：https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Stash/Config.yaml

2. 替换订阅：从「编辑」进入，按配置内提示替换为自己的订阅链接，注意不要粘贴多余空格。

3. 启动使用：点击「启动」按钮即可。如启动时出现以下提示：

![](https://raw.githubusercontent.com/Infatuation-Fei/explain/main/Picture/%E7%AD%9B%E9%80%89%E9%94%99%E8%AF%AF.png)

原因是订阅链接里筛选不到 US（美国）节点。删掉 US 在 `proxy-providers` 中的整段，以及策略组中的 `use` 引用，共两处，即下图红圈标示处：

![](https://raw.githubusercontent.com/Infatuation-Fei/explain/main/Picture/%E7%AD%9B%E9%80%89%E5%88%A0%E9%99%A4.png)

![](https://raw.githubusercontent.com/Infatuation-Fei/explain/main/Picture/%E7%AD%9B%E9%80%89%E5%88%A0%E9%99%A41.png)

若确定订阅中已有相关节点，请在 `proxy-providers` 的 `filter` 后自行增加节点名称关键词，关键词之间用「|」分隔。

- 更新节点：启动后通过策略组左上角「更新外部资源」即可。

![](https://raw.githubusercontent.com/Infatuation-Fei/explain/main/Picture/Config1.jpg)


### 特别提醒

1. 覆写规则通过首页「覆写（Override）」安装；使用时须装好 MITM 证书，并保持 MITM 与重写开关开启。

2. iOS 严格限制 NE 内存，规则过多时低于 iOS 15 的设备可能无法启动；低于 iOS 15 的越狱设备可自行修改 NE 内存限制后使用（方法自行搜索，建议至少 100 MB）。
