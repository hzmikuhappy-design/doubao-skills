# 工具路由与卡片

本文件只定义工具选择、参数、引用和卡型。全文的内容与卡片顺序只由主 `SKILL.md` 的“唯一展示合同”定义，本文件不重复编排。

## 目录

- 内外边界与工具路由
- 景点图片
- POI、餐饮与酒店
- 火车/高铁与航班
- 引用与出卡
- 失败处理

## 内外边界

- 工具名、参数、错误、空结果、引用、重试和降级都是内部状态，不原样或改写后告知用户。
- 动态票价、库存、房价、开放和天气必须来自本轮真实结果；旧引用不代表当前可用。
- 工具失败或无可用结果时，保留其他已确认内容，用稳定信息自然完成文本。

## 路由

| 需求 | 使用 |
| --- | --- |
| 景点、餐厅、酒店和本地生活 POI | `local_life_search_places` |
| 开放、预约、天气、路况和公告补充 | 专用工具优先，无专用工具时 `general_search` |
| 景点图片 | `image_search` |
| 火车/高铁 | `doubao_query_train_list` |
| 航班 | `recommend_flights_v2` |
| 旅行路线地图 | `map_mark` |
| 展示 POI、交通和地图卡 | `present_cards` |

## 景点图片

对行程正文采用的具体景点，用 `image_search` 查询实体匹配、清晰、构图完整的图；同名异地时在查询中加城市/景区。餐厅、酒店、车站和机场不自动配图。

图片以景点内容单元为展示单位。单元只介绍一个景点时，在其正文后展示该景点图片；同一单元介绍多个景点时，对检索成功的景点各取一张图，按正文顺序合并成一个多 `refs` 横滑卡。图片卡位于该单元正文之后、下一个内容单元之前：

```text
<RichMediaCard>{"refs":["当前小节景点A的真实图片引用","当前小节景点B的真实图片引用"]}</RichMediaCard>
```

- 占位文字必须替换为本轮成功返回的可渲染引用，不编造、不复用旧引用。
- 不用 Markdown 图片、多个单 `refs` 卡、普通链接或只有标题的占位内容代替横滑卡。
- 图片检索成功但没写入 Final Response 不算完成；结束前核对正文采用顺序、实际图片对象数和每张图的单元位置。
- 没有可靠图片的景点静默省略，不将其他景点图片移到该单元充数，也不对用户解释内部失败。

## POI、餐饮与酒店

检索前整理城市/区域、日期、人数、预算、距离、设施、商品和排除项。只采用实体、城市和分店一致的结果，正文、`poi_id` 和卡片引用指向同一地点。

- 景点/餐饮：使用真实结果核对地址、开放/营业、价格和预约；卡片不证明已预约、已购票或一定营业。
- 酒店：先选服务于到离站和每日路线的住宿区域，再查具体酒店。核对入离日、晚数、房间数、人数、房型、取消、早餐和设施。
- 只有真实可购产品/套餐引用时才设置 `withProduct: true`。POI 套餐不等于目标日客房库存；房型、每晚价和取消政策未确认时，提示在卡内核验。

## 火车/高铁

必填 `departCity:string`、`arriveCity:string`、`departDay:string(YYYY-MM-DD)`。按用户条件传入：

- `earliestDepartureTime/latestDepartureTime`、`earliestArriveTime/latestArriveTime`：`YYYY-MM-DD HH:mm`；
- `minPrice/maxPrice`、`minRunMinutes/maxRunMinutes`、`seatTypes/trainTypes/trainNo`；
- `sortTags`：无偏好时可先 `TICKET_AVAILABLE_FIRST` 再 `DEPART_EARLIEST`；
- `maxCount`：获取足够候选后正文精选不超过 5 项。

只有同一 `seatInfos` 项的 `remains` 满足人数才算可买；价格或 `seatMatched=true` 不能代替余票。当天往返先查去程，再按真实到达时间和游玩需求查返程；中转需从前段实际到达时间派生后段日期和换乘余量。

去程和返程候选必须保留为两个引用组，分别交给主 Skill 展示，禁止合并。用户只要无日程的整体攻略时，不为凑卡查明天车票。

## 航班

`recommend_flights_v2` 每次传齐 `date:string(YYYY-MM-DD)`、`isRecommend:integer`、`changeNext:integer`；普通首查为 `isRecommend=1, changeNext=0`，价格扫描为 `isRecommend=0`，明确换一批才用 `changeNext=1`。按需传 `departureName/arrivalName`、`timePeriod/arrivalTimePeriod`、`onlyDirect`、`adultNum/childNum`、`cabinPreference`、`pageSize`、`sortBy/sortOrder`，类型以运行时 schema 为准。

- 同一方案/日期使用含税 `totalPrice`；不在其上重复加 `tax`。
- 中转全程包括各段飞行和 `layoverMinutes`；不把顶层飞行分钟写成门到门时长。
- 直飞/经停/中转、实际承运人、过夜和行李规则以返回为准；多日价格比较需逐日查询同组硬条件。
- 无日期但行程适合乘机时，遵循主 Skill 的下一自然日规则，真实查询并在有效引用存在时展示机票卡。用户补正式日期后，旧价格和引用全部失效。
- 价格/可买性依赖成人儿童数而用户未给时，先澄清，不依赖工具默认人数。
- 明确当天往返则返程同日；给了天数/晚数则派生返程日；无法派生时只查去程，不虚构往返总价。

铁路和航空都合理时，比较票价口径、门到门时间、到达时刻、住宿晚数、中转/行李/老人儿童风险。接驳数据不完整时不编造精确门到门分钟数。

## 引用与出卡

组织正文前，为每个采用项固定本轮业务结果、完整 `reference_id`、卡型和对应正文单元。不得用 `poi_id`、`fid`、车次号、航班号、订单号、链接、工具调用 ID 或示例编号代替引用。

Main Agent 在 Final Response 阶段调用 `present_cards`。先输出对应业务结论，再立即展示该单元的卡片；不同正文单元分开调用。

POI 卡：

```json
{
  "cards": [
    {
      "cardType": "poiCard",
      "referenceIds": ["本轮真实完整引用"],
      "options": {
        "withProduct": true
      }
    }
  ]
}
```

`withProduct`、`withImage`、`onlyProduct` 只放在 `options` 内，且只在业务需要、卡型支持时设置；没有真实产品证据时省略 `withProduct` 或设为 `false`，没有任何展示选项时整个省略 `options`。

高铁、航班和地图小程序卡：

```json
{"cards":[{"cardType":"miniAppCard","referenceIds":["本轮真实完整引用"]}]}
```

不添加 `app_key`、`card_template_id`、`render_data`、`items` 或用户会话字段。同一轮已成功展示的 `cardType + reference_id` 不重复提交。

## 失败处理

- 参数错误、超时或空列表时，最多校验并合理调整一次；仍无有效结果就停止该分支，不推断无票、停运、停飞、满房或地点不存在。
- 没有新引用就不调用 `present_cards`；不复用旧卡、不手工拼卡。
- 动态价格/库存可省略，或提示以正式日期购买页为准；不出现任何内部失败表达。
- 写操作结果未知时不自动重试创建订单，交给对应交通能力查单确认。
