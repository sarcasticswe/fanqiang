# 怎么翻墙？从安装客户端、导入订阅到验证连接

第一次设置最常遇到的情况有两种。一种是客户端已经装好，列表里却没有线路。另一种是按钮显示已连接，平时用的应用仍然打不开。前者先查服务配置，后者需要逐步检查网络和应用。

下面按一台设备从零开始的顺序操作。已有可用账号或订阅，可以直接用手上的服务完成验证。

## 第一步，确认拿到的是账号还是订阅

收到的是服务商账号和密码，就先查它是否提供适合当前系统的应用。拿到的是一条订阅地址，就核对页面标明的客户端名称和格式。只有一份配置文件时，找客户端里的本地导入功能。

| 设备 | 软件从哪里找 | 安装后先做什么 |
| --- | --- | --- |
| Windows、macOS | 开发者官网或项目发布页 | 核对系统和处理器版本，确认能找到配置入口 |
| 安卓手机 | 官方应用商店或开发者发布页 | 核对应用名称、开发者和安装来源 |
| iPhone、iPad | App Store | 确认应用支持已有订阅格式，查看购买项目包含什么 |

搜索[小火箭加速器](https://www.shadowrocket.blog/xiaohuojian-jiasu-vpn/)时可能看到多个相似名称。核对开发者以后，再判断手里的服务能否在这个应用中使用。

## 第二步，先让一条线路正常工作

1. 暂时关闭其他代理或 VPN，确认当前 Wi-Fi 或移动网络能正常打开常用网页。
2. 使用独立应用时登录账号并选择地区。使用订阅时，在服务后台复制适配当前客户端的链接。
3. 找到订阅或配置管理，添加链接并更新一次。检查列表有没有出现节点，再选中刚导入的配置。
4. 选一条线路，开启连接。系统提示添加 VPN 配置时，确认请求来自刚安装的应用。
5. 访问目标网页，再打开实际要用的应用。关闭连接后复测一次，确认能恢复原有网络。

不同客户端的菜单名称会有差异。找不到导入按钮时，可对照 [clash订阅](https://www.clashdoor.com/clash-subscription/)了解远程订阅和本地文件的区别。不要把完整链接贴到公开讨论区。

## 第三步，根据现象排查

| 看到的现象 | 先检查 | 接着怎么做 |
| --- | --- | --- |
| 更新成功，列表为空 | 是否启用刚添加的配置 | 核对订阅类型、剩余额度和到期时间 |
| 只有一条线路超时 | 保持网络和应用不变 | 换同地区另一条线路复测 |
| 浏览器能用，其他应用失败 | 应用是否使用系统代理 | 查该应用的代理选项和客户端连接记录 |
| 手机能用，电脑不行 | 两端的配置更新时间 | 检查电脑是否残留旧代理或达到设备上限 |
| 关闭后仍无法上网 | 系统代理是否恢复 | 退出客户端，按安装前记录恢复原设置 |

排查时一次只改一个选项。如果换线后恢复，可再查 [clash代理节点](https://www.clashdoor.com/clash-jiedian/)的地区和可用状态，暂时保留一条备用线路。

## 还没有订阅，按手头设备对照这十个例子

下表按使用条件分组。月费相近的套餐，往往差在设备数和可用的客户端。表中价格和限制仅供比较，以实际服务条款为准。

| 使用条件 | 服务商 | 月付套餐 | 主要限制或特点 |
| --- | --- | --- | --- |
| 单台电脑 | [DOVE](https://aff.kitdude.com/dove?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥21.99 / 100GB | 1 台，100M 共享带宽 |
| 电脑和手机 | [扬帆云](https://aff.kitdude.com/yangfan?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥19.99 / 100GB | 2 台，标准节点 |
| 两台轻量使用 | [尔湾云](https://aff.kitdude.com/erwan?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥24.99 / 100GB | 2 台，标称 50Mbps |
| 三台设备 | [优信云](https://aff.kitdude.com/youxin?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥29.99 / 200GB | 3 台，IPLC 档 |
| 已有 Clash 配置习惯 | [疾风云 JFCLOUD](https://aff.kitdude.com/jifeng?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥24.99 / 100GB | 3 台，支持 Clash 订阅 |
| 需要配套软件 | [BoostNet](https://aff.kitdude.com/boostnet?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥49 / 200GB | 5 台，有桌面和安卓客户端，禁止账号分享 |
| 已有 Shadowsocks 客户端 | [全球云](https://aff.kitdude.com/quanqiu?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥20 / 120GB | 不限设备，核对配置格式 |
| 平时只查资料 | [边缘节点 Edge](https://aff.kitdude.com/bianyuan?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥15 / 50GB | 1 倍率，用量容易估算 |
| 多设备轮换 | [光年梯](https://aff.kitdude.com/guangnian?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥18 / 110GB | 不限客户端，IPLC 线路 |
| 用量接近 200GB | [飞天猪](https://aff.kitdude.com/feizhu?utm_source=github.com%2Fsarcasticswe%2Ffanqiang&utm_content=article_inline) | ¥40 / 240GB | 不限设备，1 倍率 |

如果只是第一次设置，先看[便宜机场](https://www.jichangtuijian.blog/pianyi-jichang/)里的短周期方案，留几天在常用地点和时段验证。地区、运营商和节点负载都会影响结果，保留能复现问题的记录比频繁重装软件更有用。
