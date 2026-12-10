# doubao-skills

> 从豆包（Doubao）容器里 dump 出来的完整 Skills 目录存档。

## 这是什么

- **来源**：豆包（Doubao）容器运行时 `/runtime/skills` 目录，原样导出
- **规模**：60 个顶层技能目录、67 个 `SKILL.md`（含子技能）、1603 个文件，约 46M
- **组织方式**：每个技能以 `SKILL.md` 为入口（frontmatter 中含 `name` / `description`），附带 `references/`、`scripts/`、模板等资源文件
- **性质**：个人存档 / 逆向学习用途，非官方发布，未经任何内容修改

## 来源截图

导出时的原始对话记录（技能库打包为 zip 后从豆包容器中取出）：

![doubao skills dump screenshot](assets/doubao-dump-screenshot.png)

## 目录结构

```
runtime/
└── skills/
    ├── doubao-book-writer/
    │   ├── SKILL.md
    │   ├── references/
    │   └── scripts/
    ├── lark-im/
    │   ├── SKILL.md
    │   └── ...
    └── ...（共 60 个技能目录）
```

## 技能清单

| 技能 | 说明 |
| --- | --- |
| `browser-operator` | Read before built-in-browser discovery, tab selection, navigation, observation or interaction throug… |
| `browser-use` | Control websites through the Aha Browser Use backend with `browser_use`, `plane="bu"`, and `aha_brow… |
| `browser-use-automation` | Control websites through the Aha Browser Use backend with `computer_use_tool`, `plane="bu"`, and `ah… |
| `browser-use-automation-mac` | Control websites exclusively through the CNGC Browser Use stack: `mac_computer_use_tool` with `plane… |
| `byted-mediakit-image` | 面向现成图片的背景移除、质量优先瘦身、文字识别、画质评估、人脸打码和元信息查询。用户要保留主体并去掉背景、读取图片文字、检查画质、保护人脸隐私或尽量保持画质缩小体积时，按相应目标选择工具。只说“处理图… |
| `byted-mediakit-shared` | MediaKit 提供现成素材的字幕识别、擦除与压制，视频理解、画质增强与检测、转码、语义分段、人脸打码、抠像及暗水印添加和提取，图片背景移除、瘦身、文字识别、画质评估与人脸打码，音频转码、人声分离和… |
| `byted-mediakit-video` | 面向音视频素材中的语音转字幕，以及视频画面文字识别、已有字幕精细擦除、内容理解、画质增强与检测、视频转码和极智超清转码、语义分段、人脸打码、人像或绿幕抠像、暗水印添加和提取、视频元信息查询。根据用户要… |
| `computer-operator` | Read before desktop-app discovery, selection, observation or interaction through omni_device_use on… |
| `computer-use-automation` | Use this Windows Computer Use skill whenever the user wants to open, switch to, or operate a desktop… |
| `computer-use-automation-cloudhost` | Use this Windows Computer Use skill whenever the user wants to open, switch to, download, install, o… |
| `doubao-book-writer` | 豆包办公里的非虚构长文档工作台。用于手册、白皮书、报告、培训材料、人物口述、家谱、资料型书稿等长文档的新建、续写、组装、改写、扩写、精修、去AI味、质检和交付。不用于小说、网文、剧本、诗歌、世界观设定… |
| `doubao-creative-design` | 用于简单的图片生成、编辑及商业、品牌、社媒、电商与知识的视觉创作，支持复刻、系列延展、多比例适配；覆盖海报、长图、详情页、画册、故事图像创作、简历、科普说明、Logo、VI、IP、包装和品牌应用物料。 |
| `doubao-creative-video` | 当用户需要通用视频生成、视频创作、视频提示词规划或文生/图生视频时使用，包括创意视频、长视频规划、产品广告、商品广告、UGC 口播/带货/信息流视频、品牌 TVC、企业宣传片、商务视频、品牌形象片、产… |
| `doubao-cron-scheduler` | 创建、查看、更新或删除定时任务，包括一次性提醒、周期任务、复杂日历规则、后台监控和多轮编辑。用于用户要求提醒、持续关注、按小时/日/周/月/年运行或管理已有任务。 |
| `doubao-ecom-aftersale` | 处理手机端用户对已确认归属抖音电商的已购订单发起售后，或要求联系商家、平台客服、投诉举报商家、平台介入及人工服务的请求，支持从抖音或豆包发起。仅问购物或平台客服热线时适用热线快捷分支。不处理下单、单纯… |
| `doubao-ecom-search` | 用于提供商品资源、检索商品信息。用户了解、挑选、对比或寻找可购买的实物商品，或者用户提供有明确商品的图片时使用，包括求推荐、问购买经验、查价格参数、看口碑、找搭配、找同款 / 平替、以及穿搭、配饰、妆… |
| `doubao-ecom-styling` | 电商视觉搭配主技能，完成必要选品、商品卡与效果预览；用于穿搭试戴、单品组合、家居摆放，含基于本轮或历史用户图的“配什么、怎么搭配、哪个更搭”等提问，也支持无用户图的虚拟模特/空间搭配方案预览，无须明说… |
| `doubao-ecom-transaction` | 处理豆包/抖音电商商品的预约或开售提醒、明确购买指令下的提单，以及订单、物流和售后进度查询。用户询问商品何时预售、如何预约，要求预约或开售提醒，明确要求帮忙购买/下单，或要求查订单/物流/取件码时使用… |
| `doubao-enterprise-search` | 判断是否调用 `enterprise_agentic_search` 工具前，必须先完整读取 `doubao-enterprise-search` skill。适用场景包括：用户本轮输入包含 `[企业… |
| `doubao-interpretation` | AI 同传（同声传译）：用户要现在开同传，或要把现场、通话里正在说的话实时翻译时使用；问用法、翻译已有文字、录音转写或会议纪要、闲聊都不开启。也用于查看同传记录与纪要、处理结束与设置类问题。 |
| `doubao-locallife-fulfillment` | 当用户处理抖音或豆包已购本地生活订单的预约或取消预约、券码与核销使用查询、退款时使用；地点推荐、购买下单、仅咨询规则、核销异常申诉及站外订单不使用。仅限用户所处平台是手机端时触发，网页端 / 电脑客户… |
| `doubao-locallife-transaction` | 处理豆包/抖音本地生活的酒店、门票、到店团购等交易。用户明确要求预订或购买生活服务商品，或查询相关订单、使用状态和退款进度时使用。不处理实物电商订单及物流、其他平台订单，也不用于仅推荐酒店、景点或餐厅… |
| `doubao-map-moa` | 当用户问地点在哪、自己所在位置或街道、附近地点、两地距离或耗时、怎么走、公交地铁线路，或要求导航、地图展示时使用。包括“从 A 到 B”“多久到”“哪个更近”“导航去这里”等短句、比较和上下文承接；起… |
| `doubao-pc-optimizer` | 用户需要清理磁盘垃圾、释放空间、处理电脑卡顿或开机慢、优化 Windows/macOS 性能、提升游戏帧率、生成安全清理脚本，或提到 C 盘满、磁盘空间不足、掉帧、运行慢时使用。 |
| `doubao-record` | 「录音转写」技能：现场录制会议、课堂、通话、口述或外放声音，实时转文字并出纪要。未附音频文件或链接时直接开录；已附音频文件不走此技能。支持录音中查询；选中本技能无其他输入直接开录。 |
| `doubao-trade-locallife` | 当用户查询、推荐或比较中国大陆的餐厅、酒店、景区等地点。地点还包括场馆、公园及其他休闲娱乐、生活服务地点。可查询地址电话、营业时间、门票与预约方式、人均消费、设施评价、预订渠道、游玩时长、适宜时间、门… |
| `doubao-travel-planning` | 当用户需要中国大陆一日游、多日多晚、当天往返、分时段路线、吃住玩组合、目的地整体攻略，或在已有旅行任务中补日期、晚数、同行人、交通时长及增删节点必须使用此技能。单独查票订票、纯地点属性、纯 A 到 B… |
| `dreamina-canvas-cli` | 通过即梦（dreamina-canvas）完成图片、视频、音频与 3D 模型创作及即梦画布管理，涵盖授权、生成、编辑与结果交付，支持文生图、图生图、文生视频、多模态参考视频、首尾帧视频、智能配音、音乐… |
| `ecom-copilot-product-detail-skill` | 用于豆包电商商品详情页中的继续追问场景。当用户基于当前商品详情页询问价格优惠、是否划算、尺码规格、材质参数、物流发货、服务保障、评价口碑、差评风险、适用建议、与前序浏览商品对比，或要求基于当前商品做搭… |
| `ecom-copilot-search-res-skill` | 用于豆包电商搜索结果页中的继续追问场景。当用户基于当前搜索结果页继续找商品、调整筛选或排序、缩小范围、找平替、找同款或类似款，或追问页内商品详情、优惠、尺码、材质、服务、评价，或查询订单、发起售后时触… |
| `general-computer-use` | Operate macOS apps using the exact tool name general_computer_use, with persistent Python, accessibi… |
| `gift-card-redemption` | 查询豆包订阅礼品卡的可兑换状态和套餐，并在确认后完成兑换。适用于查询或兑换豆包订阅礼品卡，支持文本兑换码和上传的二维码图片。不处理购买、退款、订单、优惠券或非豆包礼品卡。 |
| `html` | 专门设计、生成和修改可直接在浏览器中打开的 HTML 页面或已发布的 doubao-html 链接。交付物以独立 .html 文件为主，可包含内联或本地 CSS、JavaScript，支持页面布局、视… |
| `jianying-create` | 用户说“使用剪映 MCP”或要列出、查找、打开剪映草稿时，先加载本技能。豆包当前任务在云电脑时，直接请用户手动切换到「本地电脑」，暂停搜索和调用剪映工具，也不自行切换执行环境或尝试其他设备。用户提出“… |
| `jimeng-drama` | 商品剧情带货、品牌植入和商品拟人短剧使用电商流程。创作短剧、漫剧或有角色和台词的剧情视频时，从剧本写作、角色与场景设计、分镜预演到视频生成和成片后期，各环节都优先使用本技能，也可单独完成其中一项。可从… |
| `lark-approval` | 飞书审批：查询和处理审批待办/已办/实例，搜索可发起审批定义、查看定义详情、发起原生审批实例，以及查询、创建、回复、编辑、删除审批评论。当用户要处理审批任务、查看审批实例、搜索或发起审批、操作审批评论… |
| `lark-attendance` | 飞书考勤打卡：查询自己的考勤打卡记录 |
| `lark-base` | 多维表格：可视化表格数据库与业务系统，可搭建台账/进度/项目/订单/客户/排班等业务场景，具备多表联动、多视图、表单问卷、仪表盘、自动化工作流、行列权限；遇到 /record/ 记录分享链接时使用 |
| `lark-calendar` | 飞书日历：管理日历日程和会议室。查看/搜索日程、创建/更新/回复日程、管理参会人、查询忙闲和推荐时段、预定会议室。当用户需要查看日程安排、创建/修改会议、查询/预定会议室时使用。不负责：查询过去的视频… |
| `lark-contact` | 飞书 / Lark 通讯录:按姓名 / 邮箱解析成 open_id,或按 open_id 反查姓名 / 部门 / 邮箱 / 联系方式 / 个人状态 / 签名,以及按关键词搜索当前用户可见的机器人 /… |
| `lark-doc` | 飞书/豆包在线文档（`/docx`、`/wiki`）的阅读、新建和修改以及操作思维笔记，使用此技能。不处理 Office Word(.docx)、PDF文件；创建文档副本走 drive；`/page/… |
| `lark-drive` | 飞书云空间（云盘/云存储）：管理 Drive 文件和文件夹，包含上传/下载、创建文件夹、复制/移动/删除、查看元数据、查询权限设置、评论/权限/订阅、标题、版本、飞书文档密级标签（secure lab… |
| `lark-im` | 飞书即时通讯：收发消息和管理群聊。发送和回复消息、搜索聊天记录、管理群聊成员（含用户、AE / Agent Employee 和应用机器人）、上传下载图片和文件、管理表情回复、发送应用内/短信/电话加… |
| `lark-mail` | 飞书邮箱：当用户提到起草邮件、写邮件、草稿、发送/回复/转发邮件、查阅邮件、看邮件、搜索邮件、邮件文件夹、邮件标签、邮件联系人、邮件收信规则、自动回复等需求时使用；仅用于邮件相关意图。不用于云文档、电… |
| `lark-markdown` | 飞书 Markdown：查看、创建、上传、编辑和比较飞书中的原生 Markdown 文件。当用户要操作飞书 Markdown 文件，或比较其远端版本及本地草稿时使用。纯本地 Markdown 文件操作… |
| `lark-meeting` | 飞书视频会议：查询会议记录与会议产物(纪要/逐字稿/妙记)、妙记搜索/上传/下载/编辑；基于 meeting_id、meeting_no、event_id、note_id、minute_token、v… |
| `lark-meeting-realtime` | 基于会议或关联录音的实时发言、聊天和共享内容回答问题；查询进行中的飞书会议，邀请参会人，发送会中文本/表情，管理会议聊天、倒计时、文档共享、录制、本人麦克风、主持操作及个人笔记。 |
| `lark-okr` | 飞书 OKR：管理目标与关键结果。查看和编辑 OKR 周期、目标、关键结果、对齐关系、量化指标和进展记录。当用户需要查看或创建 OKR、管理目标和关键结果、查看对齐关系时使用。不负责：待办任务管理（l… |
| `lark-openapi-explorer` | 飞书/Lark 原生 OpenAPI 探索：从官方文档库中挖掘未经 CLI 封装的原生 OpenAPI 接口。当用户的需求无法被现有 lark-* skill 或 lark-cli 已注册命令满足，需… |
| `lark-task` | 飞书任务：管理任务、清单和任务智能体。创建待办任务、查看和更新任务状态、拆分子任务、组织任务清单、分配协作成员、上传任务附件、注册或注销任务智能体、更新任务智能体的主页数据、写入智能体任务记录。当用户… |
| `lark-whiteboard` | — |
| `lark-wiki` | 飞书知识库：管理知识空间、空间成员和文档节点。创建和查询知识空间、查看和管理空间成员、管理节点层级结构、在知识库中组织文档和快捷方式。当用户需要在知识库中查找或创建文档、浏览知识空间结构、查看或管理空… |
| `lark-workflow-standup-report` | 日程待办摘要：编排 calendar +agenda 和 task +get-my-tasks，生成指定日期的日程与未完成任务摘要。适用于了解今天/明天/本周的安排。 |
| `pdf` | 用于处理所有 PDF 相关任务，包括读取、创建、编辑、转换、内容提取、页面处理、表单填写和扫描件解析。用户提供、提及或要求生成 PDF 时使用。 |
| `ppt` | 制作、读取和编辑 PPT、PowerPoint 演示文稿（.pptx）和飞书幻灯片。用户要求生成 PPTX 文件时也使用本技能，通过 Slides 制作，默认交付在线幻灯片，明确要求本地文件时从成稿导… |
| `seed-music-doubao` | 用户要写一首歌或纯音乐、改编一首已有歌曲、或用某个演唱声音来唱时使用：先读完本 skill，再按 text_to_music / audio_to_music / voice_clone 的路由调用。… |
| `seedance-25` | 介绍 Seedance 2.5 的视频生成参数。用户指定 Seedance 2.5 或显式调用本 Skill 时使用；实际生成前必须路由 doubao-creative-video，固定使用 seed… |
| `sheet` | 表格全场景（本地Excel/CSV与飞书/doubao在线表格）：创建、读写、分析、计算、财务建模、语义处理、可视化与美化。若用户上传附件、提供表格链接/token，或要求任何表格操作，必须加载。 |
| `skill-creator-for-work` | 创建有效 Skill 的指南。当用户想要创建新的 Skill，或更新现有 Skill，以便通过专门知识、工作流程或工具集成来扩展 AI Agent 能力时，应使用此 Skill。 |
| `word` | Office Word 的阅读、新建、修改，以及通过图片生成Word。不处理 飞书/豆包在线文档、PDF文件。党政公文、正式文书、商务与项目合同、专利司法等专业领域文书写作或有格式排版要求的写作使用此… |

## 使用说明

- 每个技能从对应目录下的 `SKILL.md` 读起，`description` 描述了触发条件与适用场景。
- 部分技能依赖豆包 / 飞书内部工具链（如 `lark-cli`、`omni_device_use`、各类 `*_tool` 后端），脱离原容器环境不一定能直接运行，本仓库仅为内容存档。

## 免责声明

- 所有技能内容的版权归原权利人（字节跳动 / 豆包）所有。
- 本仓库仅用于学习、研究与存档，请勿用于商业用途或二次分发。
