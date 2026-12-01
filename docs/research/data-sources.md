# 数据源调研（第 1 步，待确认）

调研日期：2026-11-30
覆盖目标：2026-12-01 至 2027-01-31（约 9 周）

## 重要说明：本轮调研的局限

本会话的云环境网络策略只允许访问包管理源，对以下请求全部返回 403：
`sites.google.com`、`calendar.google.com`、`hoy-milonga.com`、`tango.info`、`tangosociety.de` 等。
网页读取工具也受同一策略限制。因此本表**完全基于搜索引擎结果和摘要**，没有打开过任何一个页面的源码：

- 没有验证任何 Google Calendar ID（包括关西样例页面里的 ID）。
- “格式”一列中标注 *（推测）* 的，是根据 URL 结构或搜索摘要推断的，例如 `/events/list/`、`?tribe-bar-date=` 是 WordPress “The Events Calendar” 插件的特征，这类站点通常提供 iCal 导出。
- “预计活动数”是数量级估计：用搜索摘要里能看到的“每周 X 场 / 两周 X 场”乘以约 9 周得出，**不是实测值**。

开通网络后，第一件事是跑一个“来源探测脚本”，对表中每个 URL：
检查 robots.txt；在源码里查找 `group.calendar.google.com` / `calendar/embed?src=` / `.ics` / `webcal:`
/ `application/ld+json` 的 Event / `wp-json/tribe/events`；输出实测格式和未来 60 天的活动数，并用实测结果替换本表的推测值。

## 实测结果（2026-12-01，网络放行后）

### 已验证可用

| 来源 | 结果 |
|---|---|
| 关西 Google Calendar | 页面嵌入的 calendar ID 为 base64 编码，解码后是 `milongacalendarjapan@gmail.com`（个人 Gmail 日历，不是 `@group` 形式）。`public/basic.ics` 返回 200，约 1 MB：1,460 个 VEVENT、247 条 RRULE，另有 EXDATE 和 RECURRENCE-ID，时区为 Asia/Tokyo。注意：calendar.google.com 的 robots.txt 对所有爬虫 `Disallow: /`，但公开 ICS 地址本来就是给日历软件订阅用的。是否按“订阅”方式使用，需要你确认。 |
| hoy-milonga.com 页面结构 | 每个城市一页，含 schema.org `DanceEvent` JSON-LD（BA 页 264 条，覆盖 11/29–12/7）。单个 milonga 的页面需要登录。站点覆盖的城市：buenos-aires、athens、berlin、england、turkiye、miami、sao-paulo、nordrhein-westfalen。 |

### 条款明确禁止抓取或转载（未经书面许可）

| 来源 | 依据 |
|---|---|
| tango-argentin.fr（巴黎） | robots.txt 和 FAQ：属于受保护的数据库（法国 CPI L.341-1）；禁止自动采集和再利用，并屏蔽 ClaudeBot 等 AI 爬虫。授权联系 agenda@tango-argentin.fr |
| tango-calendar.de（德国及巴黎等地） | Impressum“Nutzung”条款：禁止自动、系统地读取，也禁止转入其他日历或 App；robots.txt 屏蔽 `/kalender.ics`。可以申请“数据合作”（提供一个每条都链回原站的 feed）。 |
| hoy-milonga.com | 使用条款：未经事先书面同意不得复制，否则追究法律责任。 |
| tangodori.com | 使用条款：禁止 “scrape or abuse the APIs”。 |
| tangoevents.au（悉尼、墨尔本） | 使用条款第 25 条：禁止自动访问、抓取、聚合，除非事先书面许可。 |
| airlibre.eu | 通用条款：禁止未经同意复制站点内容。 |

### 没发现限制（robots 允许，条款里没找到相关条文）

sftangowith.us（The Events Calendar 插件）；theronda.us（`Crawl-delay: 1`，不能碰 `/api/events/export`）；maplonga.com（不能碰 `/api/`）；tangocat.net；tangoweekend.org；tangomarathons.com；letrastango.com；lamilongaargentina.com.ar（BA 常规周表 73 条，每条都写明频率：weekly 63、monthly 7 等；没有更新日期，新鲜度未知）。

其余候选来源（romatango、milanotango、tangokalender.nl、istanbulmilonga、tangocity.ru、tangosociety 等）的条款还没检查。

## 城市数据源表（第一轮，仅基于搜索）

可行性：**高** = 有结构化数据（ICS / API / JSON-LD）或带具体日期的规整 HTML；**中** = HTML 需要逐站适配，或只有“常规周表”；**低** = 主要信息在 Facebook、微信或需登录的社群，公开网页数据少或已过时。

| 城市 | 来源 URL（主 → 备） | 格式 | 可行性 | 预计活动数（12–1 月） |
|---|---|---|---|---|
| 布宜诺斯艾利斯 | [hoy-milonga.com/buenos-aires](https://www.hoy-milonga.com/buenos-aires/en/milongas) → [BAMilonga 官方地图](https://buenosaires.gob.ar/gcaba_historico/cultura/impulso-cultural/bamilonga/milongas-en-la-ciudad-de-buenos-aires) → [lamilongaargentina 周表](https://lamilongaargentina.com.ar/wp/listado-de-milongas-de-buenos-aires/) | HTML + schema.org JSON-LD（搜索摘要里能看到 `startDate`/`location`）；**只显示未来 7 天**。官方地图为按星期的常规表 + PDF | 7 天窗口：高；整两个月：中 | 每天约 25–40 场 → 展开常规表约 1,500–2,500；单次抓取只有约 200–280 |
| 蒙得维的亚 | [letrastango.com 蒙城 milonga 列表](https://letrastango.com/milongas/milongas-en-montevideo-uruguay/)（21 个）→ [tangodatauy.com](https://tangodatauy.com/HTML/en/Milongas.html) | HTML 常规周表，无具体日期 | 低–中（主要在 Facebook 发布） | 120–180（按周表展开） |
| 巴黎 | [tango-argentin.fr/paris](https://tango-argentin.fr/en/paris) | HTML；每个活动页带 JSON-LD（时区 Europe/Paris），以及单条“加入日历”导出 | 高 | 400–600（另有 Tango2Paris 节，12/3–6） |
| 柏林 | [tangosociety.de/milongas-berlin](https://www.tangosociety.de/milongas-berlin) → [milongas-berlin.de](https://www.milongas-berlin.de/en/) → [tango-calendar.de](https://tango-calendar.de/en/) | HTML（tangosociety 是 Wix 周计划；milongas-berlin 是按天列表；tango-calendar 覆盖全德国） | 中 | 350–500（另有 Neotango Marathon，1/15–17） |
| 伦敦 | [londonmilongas.co.uk/events](https://londonmilongas.co.uk/events/) → [tangointegral.com 本周](https://www.tangointegral.com/tango-in-london) → [maplonga London](https://www.maplonga.com/city/london) | WordPress 活动页 *（推测可导出 iCal）*；其余为 HTML | 中–高 | 200–300 |
| 罗马 | [romatango.it](https://romatango.it/) → [tanguedia.net 月度活动](https://www.tanguedia.net/tango-eventi-roma) → [dance-tango.net 罗马](https://www.dance-tango.net/web/milonga-in-rome.html) | HTML 按天日历；dance-tango.net 的每个 milonga 链到外部日历 *（可能有 Google Calendar）* | 中 | 250–400 |
| 米兰 | [milanotango.it](https://milanotango.it/)（每周更新，非营利）→ [tangodove.it](http://www.tangodove.it/)（可能已停更） | HTML | 中 | 200–300 |
| 巴塞罗那 | tangoenbarcelona.es（只在一篇旧文章里被提到，搜索结果里没出现这个站本身）→ [goandance.com](https://goandance.com/en/events/3401-tangobar-weekly-tango-milonga-in-barcelona)（零散） | 未知 | 低–中（待验证） | 100–200 |
| 阿姆斯特丹 | [tangokalender.nl（按地点筛选）](https://www.tangokalender.nl/evenementoverzicht.aspx?mid=M04915&plaats=Amsterdam) → [tangoalma.nl](https://www.tangoalma.nl/tangosalons/?lang=en) → [latangueria.nl](https://www.latangueria.nl/) | ASP.NET HTML，带日期、时间、场地、价格 | 高 | 100–150 |
| 伊斯坦布尔 | [istanbulmilonga.com](https://istanbulmilonga.com/en/)（按天，分亚洲岸和欧洲岸）→ [bailaspot.com](https://bailaspot.com/turkey/events/milonga-soho?instanceDate=2026-10-29)（带具体日期）→ [tangodans.com](https://tangodans.com/en/milongas) | HTML | 中 | 130–200（tangodans：约 15 场/周） |
| 莫斯科 | [tangocity.ru/afisha/milongi](https://tangocity.ru/afisha/milongi)（表格：星期/名称/地址/DJ/时间）→ [elgatotango.ru](https://elgatotango.ru/milonga/) → [tango-map.ru](https://tango-map.ru/ru/) | HTML 周表；tango-map 有带日期的卡片 | 中（.ru 站点可能有地域访问问题） | 300–500 |
| 雅典 | [hoy-milonga.com/athens](https://www.hoy-milonga.com/athens/en)（与 BA 同一站点结构）→ tangoportal.gr（未验证）→ [lifetimetango.com/athens](https://lifetimetango.com/athens) | HTML + JSON-LD *（推测与 BA 相同）* | 中–高 | 120–200 |
| 纽约 | [theronda.us/nyc](https://www.theronda.us/nyc) / [milongas 页](https://www.theronda.us/nyc/milongas) → [danceus.org NYC](https://www.danceus.org/events/argentine-tango/new-york-nyc-tango-calendar/) | HTML，带具体日期（theronda 自称未来 60 天约 338 条，含课程） | 高 | 250–350（不含课程约 150–200） |
| 旧金山 | [sftangowith.us](https://sftangowith.us/events/list/) → [maplonga SF](https://www.maplonga.com/city/san-francisco) | WordPress The Events Calendar（URL 有 `tribe-bar-date` 特征）*（推测有 `?ical=1` 与 REST API）* | 高 | 150–250 |
| 洛杉矶 | [theronda.us/la](https://www.theronda.us/la) → [lifetimetango.com/los-angeles](https://lifetimetango.com/los-angeles) → [maplonga LA](https://www.maplonga.com/city/los-angeles) | HTML，带具体日期 | 高 | 120–200 |
| 蒙特利尔 | tangocalmontreal.ca（[据当地指南](https://tangorenaissance.com/tango-calendar-montreal/)是社区主日历，未能确认格式）→ [studiotango.ca](https://studiotango.ca/milongas-events) → [cosy-montreal.com](https://cosy-montreal.com/milongas-de-montreal/) | 未知（如果是 Google Calendar 则为 ICS） | 中 | 100–160 |
| 东京 | [tokyotango.jp milonga-information](https://sites.google.com/tokyotango.jp/milonga-information/visitors)（Google Sites，*疑似*嵌 Google Calendar）→ [tangodori.com/tokyo-milongas](https://tangodori.com/tokyo-milongas) → [milonga.tokyo](http://milonga.tokyo/) | ICS *（待验证）*；tangodori 为 HTML | 中–高 | 100–250（tangodori：两周约 19 场） |
| 大阪 / 关西 | [milongacalendarkansai](https://sites.google.com/view/milongacalendarkansai)（你给的样例，Google Sites + Google Calendar）→ [tangodori](https://tangodori.com/milongas)（大阪 9、京都 2、神户 2）→ [n-tango.com](https://www.n-tango.com/japan-milongas) | ICS | 高 | 80–150 |
| 首尔 | [Tango Milonga in Corea](https://sites.google.com/view/tangomilongaincorea/where-are-you-now/seoul/seoulhong-dae/saturday%ED%99%8D%EB%8C%80)（Google Sites，按星期和区域的常规表）→ [tangodori](https://tangodori.com/milongas)（首尔约 87 场近期活动）；Daum 카페需登录，不抓 | HTML 常规表 / tangodori HTML | 中 | 250–400 |
| 台北 | [tangodori.com/taiwan-milongas](https://tangodori.com/taiwan-milongas)（两周 12 场，台北 8）→ [tangoweekend.org](https://tangoweekend.org/)（台北 8 个常规活动）→ tangotaiwan.com | HTML | 中 | 40–80 |
| 香港 | [tangoweekend.org](https://tangoweekend.org/)（4 个常规 + 特别活动）→ [tangodori](https://tangodori.com/events/hong-kong-tango-orquesta-extravaganza-milonga-artistica-3-cng4edg6f3) → [tangowithwinnie.com](https://tangowithwinnie.com/events/)（WordPress TEC，单一组织者）→ [enjoytango.com](https://www.enjoytango.com/en/app/list.php?tid=1&date=0124&city=Hong+Kong&view=list) | HTML / iCal *（推测）* | 中 | 30–60（含 12/5 Milonga Artística 3） |
| 上海 | [tangoweekend.org](https://tangoweekend.org/)（21 个常规周活动）→ [tangogo.org](https://www.tangogo.org/) → [enjoytango.com](http://www.enjoytango.com/en/app/show.php?aid=405) | HTML 常规表 | 低–中（主要在微信发布） | 100–180（按常规表展开） |
| 北京 | [tangoweekend.org](https://tangoweekend.org/)（约 5 个常规）→ [Meetup: Tango Viejo Beijing](https://www.meetup.com/tango-viejo-beijing/) | HTML / Meetup 组 iCal *（推测）* | 低–中（主要在微信发布） | 40–60 |
| 新加坡 | [tangodori.com/singapore-milongas](https://tangodori.com/singapore-milongas)（两周 6 场）→ Meetup 组（Tango Kosong、Singapore Tango Meetup） | HTML / Meetup iCal | 中 | 20–40 |
| 曼谷 | [bangkok-comedy.com 社交舞页](https://www.bangkok-comedy.com/social-dancing-bangkok)（只确认到 1 个每周一的 milonga，在 GASTON）→ [tangofestivals.net](https://tangofestivals.net/calendar/)（Bangkok Tango Weekend，12 月初） | HTML | 低（主要在 Facebook 发布） | 10–20 |
| 悉尼 | [tangoevents.au](https://tangoevents.au/)（澳洲各州日历；悉尼子页面待确认）→ [City of Sydney What's On](https://whatson.cityofsydney.nsw.gov.au/events/club-de-tango-la-milonga-2) | WordPress TEC *（推测有 iCal）* | 中–高 | 60–120 |
| 墨尔本 | [tangoevents.au Melbourne & VIC](https://tangoevents.au/calendar-melbourne-vic/) → [melbournesocialtango.com](https://melbournesocialtango.com/) → [tangoclub.melbourne](https://tangoclub.melbourne/melbourne-tango-calendar/) | WordPress TEC *（推测有 iCal）* | 高 | 60–120 |

合计（粗估）：约 5,200–8,500 条，其中布宜诺斯艾利斯约占 30%（前提是按常规表展开；如果只用 hoy-milonga 的 7 天窗口，布宜诺斯艾利斯只有约 250 条）。

## Festival / Marathon / Encuentro 来源（跨城市）

| 来源 | 覆盖 | 格式 | 备注 |
|---|---|---|---|
| [tangocat.net](https://tangocat.net/2026) | 全球 festival + marathon（2026 年约 120 个） | HTML，按年份分页 | 结构规整，首选 |
| [tangofestivals.net/calendar](https://tangofestivals.net/calendar/) | 69 个国家，按周 | HTML | 交叉核对用 |
| [tango-international.eu](https://tango-international.eu/) | 欧洲 encuentro | HTML | encuentro 首选 |
| [theronda.us/festivals](https://www.theronda.us/festivals) | 美国 festival / marathon / encuentro | HTML | |
| [tangopolix.com](https://www.tangopolix.com/search-events/tango-marathons) | 全球 | HTML | 有不少过期条目 |

在 27 个城市内、落在 12–1 月的已知大型活动：Tango2Paris（巴黎，12/3–6）、Neotango Marathon Berlin（1/15–17）、Bangkok Tango Weekend（12 月初）、Milonga Artística 3（香港，12/5）。

## 你点名的聚合站：评估结论

| 来源 | 结论 |
|---|---|
| hoy-milonga.com | **有价值**。除布宜诺斯艾利斯外，至少还有雅典、迈阿密两个城市页面。限制是只显示未来 7 天。 |
| tango.info | 城市 wiki 页面明显过时（例如首尔页面已约 11 年未更新），只作参考，不作为数据源。 |
| milongas-in.com | 只有常规 milonga 目录，没有具体日期；大量条目最后编辑在 2012–2022 年。只用于补充场地和地址。 |
| tangodori.com（新发现） | 亚洲最好的聚合站：东京、关西、首尔、台湾、新加坡、香港都有带日期的活动。 |
| theronda.us（新发现） | 美国城市（纽约、洛杉矶）带日期的活动，覆盖面大。 |
| maplonga.com / lifetimetango.com（新发现） | 全球按城市的页面，用作备选和去重时的交叉验证。 |
| danceus.org | 覆盖城市多，但内容大多转自 Facebook 活动，服务条款也不明确；只作备选，不作为主来源。 |

## 数据明显不足的城市（预计会出现在覆盖率报告里）

- **曼谷**：公开网页只确认到 1 个每周活动，其余基本都在 Facebook。
- **上海、北京**：几乎都在微信群和公众号发布；只能用 tangoweekend.org 的常规表加 Meetup。
- **蒙得维的亚**：以 Facebook 为主，网页上只有常规周表，没有具体日期。
- **新加坡、香港、台北**：数据有，但场次本身少。
- **首尔**：活动很多，但很多公告在需要登录的 Daum / Naver 카페里，抓不到。

## 开通网络时需要放行的主机

```
calendar.google.com sites.google.com
www.hoy-milonga.com hoy-milonga.com buenosaires.gob.ar lamilongaargentina.com.ar
letrastango.com tangodatauy.com tango-argentin.fr
www.tangosociety.de www.milongas-berlin.de tango-calendar.de
londonmilongas.co.uk www.tangointegral.com www.maplonga.com
romatango.it www.tanguedia.net www.dance-tango.net milanotango.it www.tangodove.it
tangoenbarcelona.es www.tangoenbarcelona.es www.tangokalender.nl www.tangoalma.nl
istanbulmilonga.com bailaspot.com tangodans.com
tangocity.ru elgatotango.ru tango-map.ru tangoportal.gr lifetimetango.com
www.theronda.us sftangowith.us tangocalmontreal.ca www.tangocalmontreal.ca studiotango.ca cosy-montreal.com
tangodori.com milonga.tokyo www.n-tango.com tangoweekend.org www.tangogo.org www.enjoytango.com tangowithwinnie.com
www.meetup.com tangoevents.au melbournesocialtango.com tangoclub.melbourne www.bangkok-comedy.com
tangocat.net tangofestivals.net tango-international.eu www.tangopolix.com
www.tango.info milongas-in.com
```

Google Sites 的嵌入内容有时由 `*.googleusercontent.com` 提供，这个需要在环境设置里用通配符放行。
