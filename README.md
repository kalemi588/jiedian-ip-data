# 机场节点 IP 纯净度实测数据

连上机场节点，用 [IPPure](https://ippure.com/) 检测出口 IP，再把结果和日期记下来。目前有 **20 家机场、80 个节点**，最近检测于 2026 年 12 月 28 日。

完整记录、检测截图和解读在 **[节点IP实测 jiedianip.blog](https://jiedianip.blog/)**。

## 每家机场的 IPPure 系数

系数越高，风险越大。点机场名称可以看截图、IP 来源和六个定位来源的结果。

| 机场 | 香港 | 台湾 | 新加坡 | 美国 |
|---|---|---|---|---|
| [闪跃](https://jiedianip.blog/shice/shanyue/) | 49% | 52% | 36% | 44% |
| [微风网络](https://jiedianip.blog/shice/weifeng/) | 54% | 49% | 55% | 49% |
| [飞猫云](https://jiedianip.blog/shice/feimaoyun/) | 13% | 57% | 62% | 61% |
| [暮光加速](https://jiedianip.blog/shice/muguang/) | 11% | 51% | 29% | 33% |
| [大佬云](https://jiedianip.blog/shice/dalaoyun/) | 3% | 35% | 32% | 52% |
| [Firefly](https://jiedianip.blog/shice/firefly/) | 52% | 46% | 36% | 51% |
| [灵猫](https://jiedianip.blog/shice/lingmao/) | 46% | 41% | 36% | 56% |
| [跨界云](https://jiedianip.blog/shice/kuajieyun/) | 46% | 48% | 41% | 45% |
| [无忧链接](https://jiedianip.blog/shice/wuyou/) | 40% | 49% | 49% | 44% |
| [唯兔云](https://jiedianip.blog/shice/weituyun/) | 43% | 50% | 41% | 60% |
| [星岛梦](https://jiedianip.blog/shice/xingdaomeng/) | 42% | 53% | 53% | 57% |
| [全球云](https://jiedianip.blog/shice/quanqiuyun/) | 52% | 44% | 53% | 71% |
| [飞V](https://jiedianip.blog/shice/feiv/) | 10% | 20% | 40% | 26% |
| [隐形人](https://jiedianip.blog/shice/yinxingren/) | 19% | 20% | 32% | 26% |
| [灵动云](https://jiedianip.blog/shice/lingdongyun/) | 7% | 27% | 32% | 26% |
| [U1S1](https://jiedianip.blog/shice/u1s1/) | 46% | 53% | 48% | 79% |
| [快狸](https://jiedianip.blog/shice/kuaili/) | 11% | 27% | 40% | 34% |
| [边缘节点](https://jiedianip.blog/shice/bianyuan/) | 12% | 52% | 37% | 34% |
| [一翻云](https://jiedianip.blog/shice/yifanyun/) | 10% | 22% | 37% | 35% |
| [二猫云](https://jiedianip.blog/shice/ermaoyun/) | 6% | 26% | 38% | 47% |

排列顺序不是排名。每家每个地区只测了一个节点，**不能代表整家机场**。

## 各地区的情况

| 地区 | 节点数 | 平均系数 | 最低 | 最高 | 原生 IP | 广播 IP |
|---|---|---|---|---|---|---|
| [香港](https://jiedianip.blog/shice/xianggang/) | 20 | 29% | 3% | 54% | 0 | 20 |
| [台湾](https://jiedianip.blog/shice/taiwan/) | 20 | 41% | 20% | 57% | 0 | 20 |
| [新加坡](https://jiedianip.blog/shice/xinjiapo/) | 20 | 41% | 29% | 62% | 8 | 12 |
| [美国](https://jiedianip.blog/shice/meiguo/) | 20 | 46% | 26% | 79% | 20 | 0 |

## 哪个定位来源最常认错

同一个 IP，不同数据库可能写不同国家。把全部记录加起来，只写“亚太地区”也算没认对：

| 定位来源 | 查过的节点 | 认对地区 |
|---|---|---|
| Cloudflare | 71 | 71（100%） |
| DB-IP | 80 | 80（100%） |
| MaxMind | 80 | 80（100%） |
| IPinfo | 80 | 80（100%） |
| IP2Location | 80 | 72（90%） |
| Bilibili | 80 | 20（25%） |

原因见：[香港节点为什么显示成美国](https://jiedianip.blog/jiaocheng/xianggang-xianshi-meiguo/)

## 完整记录

每个节点的截图、网络归属、IP 来源和六个定位来源的结果，都在[实测总表](https://jiedianip.blog/shice/)，可以按机场和地区筛选。IP 只保留前两段。

## IPPure 系数怎么看

| 系数 | IPPure 标的等级 |
|---|---|
| 0% 到 15% | 极度纯净 |
| 15% 到 25% | 纯净 |
| 25% 到 40% | 中性 |
| 40% 到 50% | 轻度风险 |
| 50% 到 70% | 中度风险 |
| 70% 以上 | 极度风险 |

刚好落在分界上的，算前一级。例如 40% 是中性，50% 是轻度风险。

- 这是 IPPure 一家的判断，别的检测网站可能给出不同结果。
- 系数高不代表网站一定会挡，系数低也不代表是住宅 IP。
- 详细说明：[IPPure 分数怎么看](https://jiedianip.blog/jiaocheng/ippure-fenshu/)、[原生IP 和广播 IP 的区别](https://jiedianip.blog/jiaocheng/yuansheng-ip/)

## 怎么测的

1. 客户端切到全局代理，连上节点。
2. 打开 IPPure，确认显示的是节点的 IP。
3. 截图，照截图录入，不修改数字。
4. 没测过的就写没测过。

完整步骤：[检测方法](https://jiedianip.blog/fangfa/)｜自己动手测：[IP纯净度检测怎么做](https://jiedianip.blog/jiaocheng/ip-chunjingdu-jiance/)

## 使用和说明

- 欢迎引用这些数据，请注明来源“节点IP实测”，并附上 https://jiedianip.blog/
- 出口 IP 会更换，结果只代表检测当天。
- 本仓库没有推广链接。网站上的机场注册链接是推广链接，详见[推广说明](https://jiedianip.blog/tuiguang/)。检测数字不受影响。
- 发现数据有误，可以在 Issues 提出，或通过[联系页面](https://jiedianip.blog/lianxi/)写信。
