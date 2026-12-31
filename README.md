# loon-plugins

Loon 国内直连合并规则集与哔哩哔哩换区插件。由公开规则集合并维护。

## 国内直连订阅
远程规则订阅（policy=DIRECT）：
https://raw.githubusercontent.com/k93799650-sudo/loon-plugins/main/ChinaDirect.list

合并来源：ddgksf2013/Filter（Unbreak、Streaming）、blackmatrix7/ios_rule_script（WeChat、ChinaMax）、VirgilClyne/GetSomeFries（ASN.China）、mphin/proxy_tools（ChinaMedia、LocalAreaNetwork），另含局域网私有段与 GEOIP,CN。

## 哔哩哔哩换区插件
插件地址：
https://raw.githubusercontent.com/k93799650-sudo/loon-plugins/main/BilibiliRegion.plugin

安装时选择承接 PROXY 的策略组（台湾/香港/DIRECT），在插件设置里改指向即可换区。视频 CDN 域名保持直连。

## 海外去广告插件（国外专用）
插件地址：
https://raw.githubusercontent.com/k93799650-sudo/loon-plugins/main/OverseasAdBlock.plugin

只含海外向规则（国内去广告不在此插件内）：blackmatrix7 的全球广告网络表（约 29 万条）+ AdGuard DNS 过滤域名表（约 10.9 万条）+ 全球反追踪表（约 4 万条），全部 REJECT；另带一份默认关闭的轻量版广告表可二选一。网络层拦截挡不住网页留白和应用信息流广告。
