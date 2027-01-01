# Egern 桌面小组件

源自网络，感谢分享。自用配置，谨慎使用。

本目录提供一套为 [Egern](https://github.com/egerndaddy/quick-start) 设计的 iOS 桌面小组件（Widgets），含 5 款常用工具，共享统一的色彩与弹性排版规范，支持 iOS 深色与浅色模式。

可安装合集模块统一管理，也可按需选择下方独立模块安装。

**合集模块链接（YAML）：**
```http
https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/Widgets.yaml
```

## 组件与安装链接

### 1. 岁时黄历（Almanac）
源码： [Almanac.js](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/Almanac.js)
模块： [Almanac.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/Almanac.yaml)
* **核心推算**：实时推算公历、农历、干支生肖、时辰，以及未来 4 个节气的倒数天数。
* **数据聚合**：调用开放 API 获取每日宜忌、冲煞方位与运势星级评定。
* **专属定制**：右上角角标可在「星座」与「当年/当月周次」两种模式间切换；星座模式下还可外挂显示「教学周」进度。

### 2. 时光倒数（Countdown）
源码： [Countdown.js](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/Countdown.js)
模块： [Countdown.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/Countdown.yaml)
* **核心展示**：提取并按就近时间排序展示未来法定、民俗与国际节日。
* **个性配置**：高度可定制，支持设定最多 6 个专属纪念日；支持一键开关春假/秋假，以及 A 股期指/期权金融交割日显示。
* **智能置顶**：倒数 ≤ 200 天时自动置顶对应节假日。

### 3. 实时网络信息（Network Info）
源码： [NetworkInfo.js](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/NetworkInfo.js)
模块： [NetworkInfo.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/NetworkInfo.yaml)
* **状态侦测**：实时侦测内网、本地与代理节点 IP 及详尽地理位置，智能映射国旗 Emoji。
* **深度测速**：解析 ASN 与风险评分，动态测算 Ping 延迟并分级提示。
* **便捷交互**：识别 Wi-Fi 或蜂窝网络制式与运营商，支持点击打开运营商官方 App。

### 4. 全国油价（Gas Price）
源码： [GasPrice.js](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/GasPrice.js)
模块： [GasPrice.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/GasPrice.yaml)
* **实时追踪**：抓取指定省市各标号（92 / 95 / 98 / 0 号）最新油价与本轮调价涨跌。
* **趋势倒数**：内置历法推算，精准倒数下轮油价调整窗口（精确到小时）。
* **底层机制**：正则解析配合原生 Flex 布局，呈现等宽四宫格。

### 5. 服务器监控（Server Monitor）
源码： [ServerMonitor.js](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/ServerMonitor.js)
模块： [ServerMonitor.yaml](https://raw.githubusercontent.com/jnlaoshu/MySelf/main/Egern/Widget/ServerMonitor.yaml)
* **核心探针**：通过 SSH 直连远程 VPS、NAS 或软路由，内置私钥解析。
* **多台轮播**：最多配置 5 台服务器，轮播频率可调，面板带页码指示。
* **全景面板**：并发抓取 CPU、内存、磁盘、温度、系统负载与实时网络速率，支持 GPU 状态（利用率、显存、温度）与 Docker 容器数量检测。

---

## 安装

合集与各独立组件均提供 `.yaml` 模块文件，可在 Egern 中下载安装并图形化配置：

1. 打开 Egern，进入「模块（Modules）」页面。
2. 点击右上角「+」，选择「从 URL 下载（Download from URL）」。
3. 粘贴上方所需的模块链接（YAML）完成下载，并开启该模块。
4. 返回 iOS 桌面添加 Egern 小组件，在组件设置中选择对应脚本即可。

---

## 参数配置

在 Egern 模块详情的「环境变量」中可进行个性化配置：

* **黄历显示**：自由切换右上角显示星座或周次，并可设定教学周的起始日。
* **专属纪念**：支持自定义重要日期（格式 `MM/DD`，如 `12/13`）。
* **自动置顶**：通过 `PINNED_HOLIDAY` 指定需要全盘高亮的节假日（默认：高考）。
* **油价查询**：直辖市输入拼音（如 `beijing`），其他输入省份/省会（如 `sichuan/chengdu`）。
* **休假推算**：留空春/秋假自定义日期，即可自动启用内置的专属假期推算逻辑。
* **SSH 探针**：填入目标主机的 IP、端口、用户名及私钥文本或密码；未填写的槽位自动跳过。私钥与密码只保存在本机模块参数中，请勿分享截图或配置。
```
