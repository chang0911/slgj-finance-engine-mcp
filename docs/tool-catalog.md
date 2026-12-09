# 工具契约目录（39 个）

> 快照时间：2026-12-09 · 与生产端点 `tools/list` 实时返回一致（可匿名查看）。
> 🔑 = 成品类工具，首次调用前需先执行一次 `get_protocol_instructions`（24 小时内免重复握手）。

---

## `get_protocol_instructions`

读取Agent接入总则（目录结构/文件命名/落盘存档/成品命名强制规范）。调用 fast_calc_excel 前必须先读（记录24小时内有效）。


---

## `get_intake_template`

结构化采集问卷模板（2026-09-17 二期）：6节字段清单（基础信息/建设/建设规模/收入/费用/融资），每字段标注必填级别（🔴缺失即INTAKE_INCOMPLETE、🟡有默认值并记入assumptions账本）、类型、单位、默认值与业务解释。宿主模型可渲染成采集表单/固定问卷——用户填完的结构天然即为合规 intake JSON，直接提交 fast_calc_reports/fast_calc_excel/run_delivery_bundle 等的 intake 参数。含草稿迭代（draft_id+patch）与字段级置信度包裹协议说明。


---

## `get_skill_instructions`

读取技能工作流指令模板：nlmodel=快速测算、estimate=投资估算、ppt=演示文稿、permitted_cost=准许成本定价、national_econ=国民经济评价、bond_review=专项债审查五模块、post_eval=后评价、provenance=数据溯源。

**入参：**
  - `skill` （必填） string · 枚举: nlmodel / estimate / ppt / permitted_cost / national_econ / feasibility_report / econ_report / national_report / bond_review / post_eval / provenance / ppt_native / bid_workflow

---

## `fast_calc_reports`

财务测算：5类输入txt 或 intake 结构化JSON → 16键JSON（11张报表+指标+IRR/MIRR诊断+资金缺口）。两种入参二选一：files（5类txt全文，适合已按模板生成的会话）或 intake（结构化宽进：字段中英文别名/万元-元-亿元/年月粒度/百分比小数均宽容，系统自动归一化+行业默认值兑底；关键数据缺失返回 INTAKE_INCOMPLETE+gaps 问话清单，按清单向用户补问即可；默认值代入清单在返回 assumptions，交付时须向用户说明；dry_run=true 只校验不出表，适合分步采集中途预检）。_meta.years=年份轴；financial_ratios=行清单[序号,指标名,月口径,年口径]；其余报表=年度矩阵{行名:{年份:数值}}。整体约50~60KB，若客户端响应上限50KB会被截断（尾部表丢失）：可传 tables="表名1,表名2" 分批拉取（省流且截断自检），完整表名清单=invest_exp_fundraising/debt_repayment_schedule/cost_expense_stat/revenue_stat/tax_stat/profit_distribution_stat/cash_flow_stat/balance_sheet/project_invest_cash_flow/investor_cash_flow/financial_ratios；返回JSON末位 complete:true=完整，缺失即被截断（重拉或分批）。数字必须原样引用，禁止自行换算。irr_health/warnings 提示 IRR 未收敛失灵时，以年口径 IRR 与修正后 MIRR 为主判据。

**入参：**
  - `files` （可选） object
      5类txt：文件名→全文（与 intake/draft_id 三选一）
  - `draft_id` （可选） string
      复用/修改上次输入草稿：单独传=原样复用；+files=只传变化文件（部分替换合并）。成功自动存草稿（30天滚动，draft_manage 可列表/删除/导出）
  - `intake` （可选） object
      结构化宽进JSON（与 files 二选一，模板见 get_intake_template）：project_name/basic/construction/revenue/cost/financing——中英文字段名、万元/元/亿元、月/年、9%与0.09 宽容识别；任意字段可包裹 {"value":..,"source":"可研P23","confidence":"high|low"}（low自动升级为确认问话）；未提供的非关键字段按行业默认值代入并记入 assumptions 账本；成功返回 draft.id（草稿）
  - `dry_run` （可选） boolean
      仅 intake 模式生效：true=只校验与归一化（返回 gaps/assumptions/预览的5类txt 与 draft.id），不出表；分步采集的会话可中途调用预检
  - `draft_id` （可选） string
      草稿迭代：传入上次返回的 draft.id，可只传 patch（部分字段深合并，未提及字段保持不变）重算；draft_action="history" 查版本史
  - `patch` （可选） object
      草稿补丁：与 draft_id 搭配，只传变化字段（dict递归合并，list整体替换）——用户二次测算的最短路径
  - `tables` （可选） string
      可选：分批拉取的表名清单，逗号分隔，带不带.txt均可（如 "revenue_stat,cost_expense_stat"）；合法表名=invest_exp_fundraising/debt_repayment_schedule/cost_expense_stat/revenue_stat/tax_stat/profit_distribution_stat/cash_flow_stat/balance_sheet/project_invest_cash_flow/investor_cash_flow/financial_ratios；返回JSON末位 complete:true=完整，缺失即被截断（重拉或分批）

---

## `fast_calc_excel` 🔑

快速测算成品：5类txt 或 intake 结构化JSON → 12表全公式Excel（E投口径）。11张E投口径财务报表的唯一出品工具（成品说明页含出品标识与运行号可验真）；estimate_excel 产出的是投资估算表、不是财务报表成品，请勿混标。入参 files 与 intake 二选一：intake=结构化宽进（字段别名/单位/粒度宽容，自动归一化+默认值兑底，返回 assumptions 默认值清单与 remaining_questions 建议确认项；关键数据缺失返回 INTAKE_INCOMPLETE+gaps 问话清单；dry_run=true 只校验不出表）。默认返回72h下载短链（file.url，防大文件撑爆上下文），return_mode="base64" 可回退（超10万字符自动降级短链）。前置：需先调 get_protocol_instructions。

**入参：**
  - `files` （可选） object
      5类txt：文件名→全文（与 intake/draft_id 三选一）
  - `draft_id` （可选） string
      复用/修改上次输入草稿：单独传=原样复用；+files=只传变化文件（部分替换合并）。成功自动存草稿（30天滚动，draft_manage 可列表/删除/导出）
  - `intake` （可选） object
      结构化宽进JSON（与 files 二选一，模板见 get_intake_template）——中英文字段名、万元/元/亿元、月/年、9%与0.09 宽容识别；支持字段级置信度包裹与 draft 草稿迭代（draft_id+patch）；默认值代入记入 assumptions 账本；成功返回 draft.id
  - `dry_run` （可选） boolean
      仅 intake 模式生效：true=只校验与归一化（返回 gaps/assumptions/预览的5类txt），不出表
  - `file_name` （可选） string
      成品文件名（可选，缺省自动生成）
  - `return_mode` （可选） string · 枚举: base64 / url
      交付方式：默认 url（72h短链）；base64 可回退（超过10万字符自动降级短链防客户端截断）

---

## `run_delivery_bundle` 🔑

一键交付流水线（推荐给外部Agent）：5类输入txt 或 intake 结构化JSON → Excel(12表)+财务看板+敏感性分析(quick≈20s)+可选Word报告，成品全部72h短链。耗时25-30s（含word≈28s），建议客户端超时≥60s。单件失败不中断：部分成功时 partial_success=true 且成功件短链照常可用——请按 files[] 引导下载、按 errors[] 修正后单独重跑，勿向用户表述为「全部失败」。report 提供合规结构（econ 6章/feasibility 8章标准目录+免责句）时追加 Word。前置：需先调 get_protocol_instructions。

**入参：**
  - `files` （必填，或改传 draft_id） object
      5类txt：文件名→全文（draft_id+files 可只传变化的文件）
  - `draft_id` （可选） string
      复用/修改上次输入草稿：单独传=原样复用；+files=只传变化文件。成功自动存草稿（30天滚动，draft_manage 可管理）
  - `report` （可选） object
      可选：Word报告结构（meta/chapters/sections，需符合 report_type 标准目录+免责句；缺省不出 Word）
  - `report_type` （可选） string · 枚举: econ / feasibility
      Word报告类型（默认 econ）
  - `quick` （可选） boolean
      敏感性分析 quick 模式（默认 true≈20s；false=完整模式1-3分钟，慎用）
  - `file_name` （可选） string
      可选：Word报告成品文件名（仅 report 提供、bundle 含 Word 时生效；其余件名自动生成）

---

## `generate_dashboard`

财务看板（动态资金流演绎+双口径动态偿债能力分析）→ 单文件HTML（支持 intake 结构化JSON替代 input 五类txt）（约1.1MB，侧边栏导航：总览/动态资金流演绎/敏感性热力/双口径动态偿债能力，ECharts内联可离线查看），返回 file_base64（约1.1MB大文件，默认返回72h下载短链（return_mode="base64" 可回退））。两种用法二选一：①推荐 input 传完整五类输入（project_basic_info/construction_data/revenue_data/cost_data/financing_data 的 .txt），由平台引擎计算标准11张报表（与平台后续分析同源同口径，勿自行拼装报表）；②reports 传E投原生导出的11张标准报表txt+input附 project_basic_info.txt（自行拼装的精简表会被守门拦截）。

**入参：**
  - `reports` （可选） object
      E投原生导出的11张报表txt：文件名→全文（用法②）
  - `input` （必填） object
      用法①：完整五类输入txt（推荐，平台计算标准报表）；用法②：至少含 project_basic_info.txt
  - `draft_id` （可选） string
      复用上次完整五类输入草稿（单独传入即五类直算模式；30天滚动，draft_manage 可列表/删除/导出）
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：base64（默认，兼容）；url 推荐——返回72h下载短链（file.url），防大文件撑爆上下文，外部客户端建议默认 url

---

## `generate_word_report`

Word报告双管线：report_type=gongwen（默认）=通用公文格式，标题+内容块数组；report_type=feasibility/econ=可研/经济评价报告；report_type=national=国民经济评价专项报告（10章标准目录+national_data{benefits,costs,rate}与 run_national_econ 输入同构，附表自动组装）——平台可研技能标准（正文四号字、封面、目录、11张附表自动组装、图表标准渲染；专业版60-75页/简版30-40页），传 report+charts，附表数据源三选一 p_id/files（五类输入，推荐——引擎直算标准11张全年份轴）/reports。**章目录与标准硬校验**（可研8章/经济评价6章，名称顺序不可改，不符拒收并返回标准目录）；正文数字自动与引擎值域比对（number_audit.unmatched 清单=疑似换算/编造，须改回引擎原值）；**数字占位符（推荐）**：{{章节.键.年份}} 由系统从引擎值直灌（键名=get_chapter_data 各章 data 键，chapter=list 查清单），数字零漂移。默认返回72h下载短链（return_mode="base64" 可回退）。gongwen 模式 content_blocks 每块：标题/正文 {"type":"heading1|heading2|heading3|body","text":"..."}；说明行 {"type":"info","label":"口径","value":"万元"}（或 {"type":"info","text":"..."}）；表格 {"type":"table","headers":["列1","列2"],"rows":[["a","b"]]}（也接受 header/columns 别名、[[表头行],[数据行]...] 整体二维数组、竖线分隔文本）。

**入参：**
  - `files` （可选） object
      五类输入txt全文（附表推荐数据源：引擎直算标准11张全年份轴，防自拼表删全0列）
  - `title` （可选） string
  - `subtitle` （可选） string
  - `project_name` （可选） string
  - `project_id` （可选） string
  - `project_stage` （可选） string
  - `add_toc` （可选） boolean
  - `content_blocks` （可选） array
  - `report_type` （可选） string · 枚举: gongwen / feasibility / econ / national
      出稿管线：gongwen=通用公文格式（默认，title+content_blocks 简单块，正文三号）；national=国民经济评价专项报告（10章标准目录+national_data{benefits,costs,rate}与run_national_econ输入同构，5张专项附表自动组装，契约见 get_skill_instructions(skill=national_report)）；feasibility=可行性研究报告——按平台可研技能标准（发改委2023大纲，正文四号字、封面、自动目录、11张E投附表全年份自动组装、图表按技能标准渲染；专业版60-75页≥300段、简版30-40页≥150段，篇幅标准与report契约见 get_skill_instructions(skill=feasibility_report)）；econ=经济评价报告（6章，契约见 econ_report 模板）
  - `report` （可选） object
      feasibility/econ 的报告正文 {meta:{project_name,project_stage,date,type:government|enterprise}, chapters:[{title, sections:[{title, paragraphs:[段落字符串], tables?, charts?:[key], subsections?}]}]}；附表 appendix 不要自己搬——传 p_id 或 reports 由系统自动组装
  - `charts` （可选） array
      feasibility/econ 图表数据规格数组：[{key,type:pie|bar|bar_grouped|line|area|line_fill|tornado|hist_cdf,title,categories,series:[{name,values}],unit?,threshold?:{value,label},baseline?,color_mode?}]——系统按可研技能标准（Microsoft YaHei、150dpi、饼图右侧图例只显百分比）渲染PNG并插入 section.charts 引用处；数据一律取自 get_chapter_data/run_uncertainty 返回值
  - `p_id` （可选） string
      平台项目号（feasibility/econ 自动组装11张附表用；与 reports 二选一）
  - `stage` （可选） string
      项目阶段目录，默认 scheme_stage
  - `reports` （可选） object
      11张报表数据源（fast_calc_reports 返回的 tables 整包，或 {报表文件名:原生txt}），无平台项目号的外部会话用
  - `file_name` （可选） string
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：默认 url——返回72h下载短链（file.url），防大文件撑爆上下文；base64 可回退

---

## `estimate_excel` 🔑

投资估算：估算数据JSON → 三表Excel（估算表/汇总/技术经济指标，全公式）——注意：这是投资估算表，不是财务报表；需要11张E投口径财务报表请改用 fast_calc_excel。返回 file_base64（默认返回72h下载短链，return_mode="base64" 可回退）。格式规范先看 get_skill_instructions(skill=estimate)。前置：需先调 get_protocol_instructions。

**入参：**
  - `estimate` （必填） object
  - `file_name` （可选） string
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：base64（默认，兼容）；url 推荐——返回72h下载短链（file.url），防大文件撑爆上下文，外部客户端建议默认 url

---

## `estimate_etou_json` 🔑

估算转E投格式：估算数据JSON → construction_data.json（平台侧数据对接用）。前置：需先调 get_protocol_instructions。

**入参：**
  - `estimate` （必填） object
  - `project_info` （可选） object

---

## `ppt_extract_data` 🔑

演示文稿取数：E投报表txt → 结构化数据JSON（供撰写PPT文稿内容，不必手抄报表数字）。dimension: all|debt|profit|investment|cashflow|operation。前置：需先调 get_protocol_instructions。

**入参：**
  - `reports` （必填） object
      至少1张报表txt：文件名→全文
  - `dimension` （可选） string · 枚举: all / cashflow / debt / investment / operation / profit

---

## `match_cost_indicators`

造价指标匹配：子项/工程描述 → 平台指标库候选指标（名称/单位/指标值/备注，按相关度排序）。投资估算时逐子项先调本工具匹配，禁止编造指标库中不存在的造价指标；全量指标库不下发，仅返回匹配候选。

**入参：**
  - `query` （必填） string
      子项描述，如"城市次干路""污水处理厂 5万吨/日""给水管道 DN800"
  - `top_k` （可选） integer
      返回候选数（1-15，默认8）

---

## `permitted_cost_excel` 🔑

准许成本加合理收益定价：定价数据JSON → 全公式Excel（主表+固定资产+无形资产+有效资产+运营维护费+准许收益+趋势/敏感性，补贴模式含对外收入+政府补贴定价）。返回 file_base64（默认返回72h下载短链，return_mode="base64" 可回退）。数据收集五步与schema先看 get_skill_instructions(skill=permitted_cost)。前置：需先调 get_protocol_instructions。

**入参：**
  - `data` （必填） object
      定价数据JSON：project(对象)+fixed_assets(数组)+intangible_assets(数组)+years(非空数组，含运行维护费与wacc)+revenues(可选，补贴模式)
  - `file_name` （可选） string
      成品文件名（.xlsx，遵循总则命名规范）
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：base64（默认，兼容）；url 推荐——返回72h下载短链（file.url），防大文件撑爆上下文，外部客户端建议默认 url

---

## `generate_ppt_html` 🔑

演示文稿封装：内容HTML → 自包含HTML（Plotly.js内联，离线可用）。先用 ppt_extract_data 取数并撰写内容，再调本工具出成品（成品常达2~4MB，默认返回72h下载短链（return_mode="base64" 可回退））。HTML结构要求先看 get_skill_instructions(skill=ppt)。前置：需先调 get_protocol_instructions。

**入参：**
  - `content_html` （必填） string
      完整内容HTML文档
  - `file_name` （可选） string
      成品文件名（.html）
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：base64（默认，兼容）；url 推荐——返回72h下载短链（file.url），防大文件（本工具成品常达MB级）撑爆上下文，外部客户端建议默认 url

---

## `generate_pptx`

原生 PPT 文稿导出（可编辑 .pptx，PowerPoint/WPS 可开）：宿主 AI 按 ppt_native 工作流逐页设计 SVG 页面后提交本工具——平台侧质检（非阻断）+ SVG→PPTX 确定性导出。AI 创作（页面设计/文案/图表）在宿主完成，导出引擎在平台。页面设计规范、串行工作流与 spec 纪律见 `get_skill_instructions(skill=ppt_native)`。

**入参：**
  - `pages` （必填） object · `{slide_01.svg: "<svg…>"}`：键=文件名（按放映顺序排序），值=完整 SVG 文档（画布尺寸按 format：ppt169=1280×720）
  - `file_name` （可选） string · 成品文件名（默认 演示文稿.pptx）
  - `format` （可选） string · 枚举: ppt169（16:9，默认） / ppt43（4:3） / a4
  - `assets` （可选） object · 图片素材 {文件名: base64}，写入项目 assets/，SVG 内以相对路径引用
  - `return_mode` （可选） string · 成品交付：url（推荐，72h 短链）

---

## `run_national_econ`

国民经济评价：效益/费用数组（第0年起，万元，影子价格口径，剔除税收/补贴/国内利息等转移支付）→ ENPV/EIRR/BCR/累计净效益+可行性判定，默认附单因素敏感性与多情景对比。效益费用识别与影子价格调整方法先看 get_skill_instructions(skill=national_econ)。

**入参：**
  - `benefits` （必填） array
      逐年经济效益流量（万元）
  - `costs` （必填） array
      逐年经济费用流量（万元，建设投资自第0年起）
  - `rate` （可选） number
      社会折现率（默认0.08，一般8%，长受益期公益性项目可6%）
  - `sensitivity` （可选） boolean
      是否附敏感性/情景分析（默认true）

---

## `run_uncertainty` 🔑

不确定性分析：引擎真算敏感性/情景/蒙特卡洛+总报告（支持 intake 结构化JSON替代 files）。两种用法：①p_id(+stage) 定位自己的平台项目，交付物落盘用户工作区并返回文件清单；②files 直传5类输入txt（无平台项目号场景，可由 fast_calc_reports 造数闭环产出），成品入平台文件库返回72h下载短链清单（url 可直接交给用户浏览器下载）。不回base64。耗时1~3分钟，超时设≥300秒。前置：需先调 get_protocol_instructions。

**入参：**
  - `p_id` （可选） string
      E投项目号（纯数字），与 files 二选一
  - `files` （可选） object
      5类输入txt全文 {文件名:内容}，与 p_id 二选一（外部客户端推荐，成品返回72h下载短链）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage / operating_stage
  - `mc_samples` （可选） integer
      50~2000，默认400
  - `range` （可选） number
      因子扰动幅度%，5~60，默认20；模板要求±5%与±10%两档时，请分别以 range=5、range=10 调用两次
  - `quick` （可选） boolean
      快速模式：跳过情景与蒙特卡洛，敏感性粗网格（单因素5点/双因素9×9）+总报告，实测约20~25秒，客户端超时30秒可用；需要精细网格（9点/21×21）与蒙特卡洛时走完整分析（1-3分钟）并加大客户端超时
  - `factors` （可选） string
      逗号分隔敏感性因子名单（可选）

---

## `run_model_check`

财务模型审计（深度版四合一）：input 传五类输入txt、p_id(+stage) 定位平台项目、或 draft_id 传本人测算草稿（曾调用 fast_calc 系工具自动保存，30天有效）——三选一，以同一套输入用全寿命财务模型重算11张报表作为真值，四合一输出①逐行差异比对（内部自洽但算错的问题在此现形；平台项目自动比对存量报表；传 reports=你的模型报表时逐行比对）②双粒度指标对比（月度 vs 年度口径 XIRR/DSCR/回收期——量化「按年测算」精度损失，实测资本金IRR差可达1个百分点）③勾稽体检78项（税费齐全度/留抵退税提醒等）④综合评价。reports 不能单独作为输入（无计算输入时请先 get_intake_template 获取标准模板组装五类）。计算约5-15秒，50积分。

**入参：**
  - `input` （可选） object
      五类输入txt：文件名→全文（与 p_id/draft_id 三选一）
  - `p_id` （可选） string
      E投项目号（纯数字，与 input/draft_id 三选一）
  - `draft_id` （可选） string
      本人 files 草稿ID（曾调用 fast_calc 系工具自动保存，30天滚动有效，draft_manage 可查）：直接复用五类输入，与 input/p_id 三选一
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage / operating_stage
      默认 scheme_stage
  - `reports` （可选） object
      可选比对基准：你的模型报表（E投标准11张格式，可子集），与引擎重算真值逐行比对；不能单独作为输入

---

## `check_benchmark`

行业基准校验（录入数据质量防线）：关键参数 vs 行业常识量级区间（单方投资/运营成本/服务费单价/资本金IRR等）+ 政策红线（资本金比例/折旧年限/税率/负荷率）。判定 OK / SUSPECT（区间外但同量级）/ ABNORMAL（差一个量级，疑似单位错误或漏零）。在数据进引擎**之前**校验录入质量，或在测算后对指标做合理性雷达。industry 传行业名（未匹配时返回支持清单）。

**入参：**
  - `industry` （必填） string · 枚举: 污水处理 / 供水 / 垃圾焚烧发电 / 高速公路 / 市政道路 / 光伏电站 / 陆上风电 / 学校建筑 / 医院建筑 / 产业园标准厂房 / 养老机构 / 火力发电（支持常见别名）
  - `params` （必填） object · 常用键: unit_invest（单方投资）/ opex / service_fee / treat_fee / water_price / irr_equity_after_tax(%)/ equity_ratio(%) 等 {键:数值}

---

## `get_chapter_data`

报告章节取数：可研报告(feasibility,8章)或经济评价报告(econ,6章)按章节返回结构化数据+写作要点，供撰写后走 generate_word_report 出稿。chapter=list 先看目录；数据源 p_id(+stage) 或 reports 对象（无平台项目号时可先 fast_calc_reports 生成11张表再传入）。数字一律引用返回值。模板先看 get_skill_instructions(skill=feasibility_report|econ_report)。 各章返回的 data 键可作 generate_word_report 段落占位符 {{章节.键[.年份|.total]}}（比率可|pct）——数字由系统直灌，推荐用。

**入参：**
  - `report_type` （必填） string · 枚举: feasibility / econ
      报告类型
  - `chapter` （可选） string
      章节id（list=目录）
  - `p_id` （可选） string
      E投项目号（纯数字，与 reports 二选一）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage / operating_stage
      默认 scheme_stage
  - `reports` （可选） object
      直接提交报表（与 p_id 二选一）：{E投标准报表文件名: 原生txt全文}，或 JSON {文件名:{行名:{年份:数值}}} / [[表头行],[数据行]...] 二维数组（financial_ratios 传 [{idx,name,m,a}] 列表），或 fast_calc_reports 返回的 tables 整包；可子集
  - `files` （可选） object
      5类输入txt：文件名→全文（与 p_id/reports 三选一——引擎直算标准报表后取章节值，外部会话推荐）

---

## `run_revenue_review`

收入费用合理性审查：R收入(5项)/C费用(6项)/X交叉(5项)共16项，🔴明显不合理/🟡需关注/🟢正常/ℹ️数值输出待联网对标（需benchmark/地方定价的项已给测算数值与判定阈值，宿主AI联网比对后可自行定级）。双输入：p_id(+stage) 或 reports 对象（无平台项目号时可先 fast_calc_reports 生成11张表再传入）。

**入参：**
  - `p_id` （可选） string
      E投项目号（纯数字，与 reports 二选一）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage / operating_stage
      默认 scheme_stage
  - `reports` （可选） object
      直接提交报表（与 p_id 二选一）：{E投标准报表文件名: 原生txt全文}，或 JSON {文件名:{行名:{年份:数值}}} / [[表头行],[数据行]...] 二维数组（financial_ratios 传 [{idx,name,m,a}] 列表），或 fast_calc_reports 返回的 tables 整包；可子集

---

## `web_fetch`

网页抓取：读取任意 URL 的文本内容（政策文件、招标公告、新闻、在线文档）。自动跟随重定向（最多 5 次），返回纯文本（自动剥离 HTML 标签，保留正文），最大 30KB 截断。仅支持 http/https。

**入参：**
  - `url` （必填） string · 要抓取的网页 URL（http/https）
  - `max_chars` （可选） integer · 最大返回字符数（默认 30000，上限 50000）

---

## `tavily_search`

联网搜索（平台搜索服务，当前 10 积分/次）：查政策法规、行业数据、市场行情、新闻动态等时效性信息。查新闻、新政、最新数据时建议限定 time_range；返回标题、链接、摘要。需要网页全文时请另行打开链接读取。

**入参：**
  - `query` （必填） string · 搜索词，一句话写清要查什么（不超过 400 字）
  - `time_range` （可选） string · 枚举: day / week / month / year · 时间范围，查最新动态时建议限定
  - `topic` （可选） string · 枚举: general / news / finance · 默认 general；新闻类用 news，金融财经用 finance
  - `max_results` （可选） integer · 返回条数，默认 5，最多 8
  - `include_domains` （可选） array · 只搜这些域名，如 ["gov.cn"]
  - `exclude_domains` （可选） array · 排除这些域名

---

## `query_usage`

用量统计：查询自己当月（或指定 YYYY-MM）的调用量/下行流量/平均耗时与分端点统计。

**入参：**
  - `month` （可选） string
      YYYY-MM，缺省当月

---

## `fast_calc_solve`

指标反算（秒级，二分法+引擎精算）：给定5类输入txt与目标指标值（如全投资税后IRR=8%），反推收入/成本/建设投资的调整幅度。杠杆（knob）：revenue_pct 收入整体±% / cost_pct 成本整体±% / invest_pct 建设投资±%（含税金额+进度款同步等比+闭合守卫）。目标（target）：irr_all_post/irr_all_pre/irr_cap_post/irr_cap_pre/irr_inv_pre/payback/dpayback/npv_all_post/npv_all_pre/npv_cap_post/npv_cap_pre/npv_inv_pre/npvr/pi（14项，IRR%/NPV万元/回收期月同报表原生口径）。want：down（默认，降到目标）/up（升到目标）。建议先用 fast_calc_reports 查看基准值再反算。返回语义：ok=true+nochange=true=已达标无需调整（见 msg）；ok=false+reason=range=探索范围内无解（message 含当前值→可达极限值，应如实告知用户并建议换杠杆或结构性调整）；k 逼近±90%/+300% 边界时 note 附⚠️边界警告（返回边界最优解而非精确达标解）。

**入参：**
  - `files` （必填，或改传 draft_id） object
      **固定 5 键的 txt 全文对象**：`project_basic_info.txt` / `construction_data.txt` / `revenue_data.txt` / `cost_data.txt` / `financing_data.txt` → 各自的 txt **全文内容**。**不是文件路径/URL/数组/base64**；5 键缺一不可、不认其他键；本工具不支持 intake 结构化入口（只认 files，如需宽进请改用 fast_calc_reports）
  - `draft_id` （可选） string
      复用/修改上次输入草稿：单独传=原样复用；+files=只传变化文件（部分替换合并）。成功自动存草稿（30天滚动，draft_manage 可列表/删除/导出）
  - `knob` （必填） string · 枚举: revenue_pct / cost_pct / invest_pct
      反算杠杆：收入/成本/建设投资 整体±%
  - `target` （必填） string · 枚举: irr_all_post / irr_all_pre / irr_cap_post / irr_cap_pre / irr_inv_pre / payback / dpayback / npv_all_post / npv_all_pre / npv_cap_post / npv_cap_pre / npv_inv_pre / npvr / pi
      目标指标
  - `goal` （必填） number
      目标值（IRR与回收期同报表原生口径：%/月）
  - `want` （可选） string · 枚举: down / up
      降至目标（默认）/升至目标

**调用示例（files 正确传法）：**

```json
{
  "files": {
    "project_basic_info.txt": "项目名称 示例项目\n建设期年数 2\n运营期年数 10\n……（此处粘贴该 txt 全文）",
    "construction_data.txt": "……（txt 全文）",
    "revenue_data.txt": "……（txt 全文）",
    "cost_data.txt": "……（txt 全文）",
    "financing_data.txt": "……（txt 全文）"
  },
  "knob": "revenue_pct",
  "target": "irr_all_post",
  "goal": 8,
  "want": "down"
}
```

**files 三种典型报错（均为 BAD_PARAM，逐字对照）：**
- 传了数组/路径列表而非对象 → `files 必须是 {5类输入文件名: 全文} 对象`
- 5 类缺了某几类 → `缺少输入文件：revenue_data.txt…`
- 键名写错或多传无关文件 → `files 的键必须是：project_basic_info.txt、construction_data.txt、…`

---

## `run_debt_calculator`

借款还本付息计算器：任意单笔或多笔借款的逐期还本付息计划测算（公式口径与丝路E投引擎逐字一致、24项目对账≤0.01万）。能干的事：①十一种还款方式——按月/季/年等额本息、按月/季/年等额本金、先息后本、到期一次还本付息、按季付息按年还本（项目长贷）、气球贷（开发贷）、自由计划（逐期还本自定）；②分段还款方式（前若干年一种后换一种，银行重组语义）与分段利率（LPR重定价语义）；③宽限期、多笔借款组合合计、逾期罚息/复利模拟；④双计息口径——默认月对月（E投引擎口径），可选银行算息到日（day_count=act/360|act/365，还款日对日顺延、利息按实际天数，与银行App一致）。输出每笔月度明细+年度汇总+合计+期末清零自检。长周期借款月度明细较大，只需年度汇总可传 yearly_only=true 省流。单位万元。结果仅供参考，不构成投融资建议。

**入参：**
  - `loans` （必填） array
      借款数组，每笔必填：name/amount(万元)/rate(年利率%，或分段数组[{months,rate}]合计=term_months)/start(YYYY-MM)/term_months(含宽限期)/repay_type(十一种方式之一，或分段数组[{months,type}]);可选：start_date+day_count(银行模式)/balloon(气球贷期末款)/grace_months(宽限期)/interest_freq(先息后本:月|季|年)/interest_method(到期一次:simple|compound)/schedule(自由计划[{month,capital,interest?}])/overdue_events([{month,delay_months,penalty_add_pct,compound}])
  - `unit` （可选） string
      单位标注（默认 万元）
  - `yearly_only` （可选） boolean
      true=省流模式：剥离逐月明细pays，仅返回年度汇总+合计+自检

---

## `run_bond_review` 🔑

专项债融资收益平衡精算（2026-09-24 上线）：bonds 批次 + 五类输入（引擎直算标准报表，推荐）或 E投原生报表 → 覆盖倍数（毛收益/净付现/申报口径/资本金批次/组合融资）+ 分年平衡表 + 累计结余最低点 + 风险提示。批次要素（金额/发行年份/期限/票面利率/还本方式/资金用途 debt债务性|capital资本金）必须先向用户确认后传入，缺项反问不假设；资本金批次建议配 adjust 增列政府性基金收入；组合融资传 market_loan_from_reports=true（须确认报表贷款未重复包含申报批次）。当地覆盖倍数要求用户给不出时用默认 1.10 并在结论注明。完整五模块审查（投向合规/收益来源合法性/期限要素/审计高频问题对照）流程见 get_skill_instructions(skill=bond_review)。覆盖倍数与分年平衡为脚本精算，数字一律引用返回原文、禁止心算。

**入参：**
  - `bonds` （必填） array
      专项债批次数组，每批 {name, amount(万元), issue_year, term(年), rate(小数如0.029), repayment: bullet到期一次还本|equal分年等额, grace(宽限期年,可选), use: debt(默认)|capital}
  - `input` （可选） object
      完整五类输入txt {文件名:全文}（推荐，平台引擎直算标准11张报表，与平台分析同源同口径）
  - `reports` （可选） object
      E投原生导出报表txt（至少四张：profit_distribution_stat / cost_expense_stat / revenue_stat / debt_repayment_schedule，全量11张亦可，自行拼装的表会被拦）
  - `market_loan_from_reports` （可选） boolean
      组合融资：从还本付息表计入市场化融资本息（须确认报表贷款未重复包含申报的专项债批次）
  - `adjust` （可选） object
      申报口径调整 {extra_income:{年份:万元}, extra_cost:{年份:万元}, note}——资本金批次建议必配（增列政府性基金收入）
  - `min_coverage` （可选） number
      覆盖倍数参考线，默认 1.10（用户给不出要求时用默认并在结论注明）

---

## `bid_parse`

投标文件编制·上传解析：招标文件（PDF/DOCX/TXT，1~5 个，含补遗书）→ 平台解析（含扫描件 OCR 兜底）+ 按解析规范提取七模块摘要确认单（项目基本信息/采购方式与评审方法/格式要求/评分标准原文摘录/资格要求/否决项与实质性要求/特殊要求）+ bid_id 草稿锚点（30 天滚动有效）。uncertain 清单=AI 不可确认需向用户核实的问题（公司信息/报价等必须问，不得编造）。多轮修订走 bid_patch。

**入参：**
  - `files` （必填） array · [{name, base64}] 招标文件原件（pdf/docx/txt/md，单个≤15MB）

---

## `bid_patch`

投标文件编制·摘要修订：bid_id + patch {模块名: 修正后内容}（整体替换该模块）——多轮确认对话的持久化通道，换会话不丢上下文。七模块名与 bid_parse 返回一致。

**入参：**
  - `bid_id` （必填） string
  - `patch` （必填） object · {七模块名之一: 修正后内容}

---

## `bid_lock`

投标文件编制·锁定基线：用户确认摘要后锁定（评分标准/否决项/格式要求即成起草与校验的不可变基线）。锁定后 patch 拒绝；如需改基线须与用户明确确认后重新走确认流程。

**入参：**
  - `bid_id` （必填） string

---

## `bid_draft_get`

投标文件编制·读草稿：bid_id → 当前摘要/状态/版本史/源文件清单（续期 30 天）。断点续作入口。

**入参：**
  - `bid_id` （必填） string

---

## `bid_check_chapter`

投标文件编制·章节覆盖校验：章节内容 vs 锁定基线（评分标准逐项+否决项清单）→ 逐项覆盖判定（覆盖/部分/缺失+依据+补强建议）+ 覆盖率 + must_fix（缺失否决项——零容忍必须补齐）。判定从严：未明确响应即缺失。每章起草完先校验再进入下一章（串行纪律）。导出走 generate_word_report（gongwen）。

**入参：**
  - `bid_id` （必填） string
  - `chapter` （必填） object · {title, content}——content 为该章完整正文（≥50 字）

---

## `draft_manage`

输入草稿管理（2026-09-23 新增）：files 类调用（`fast_calc_reports` / `fast_calc_excel` / `fast_calc_solve` / `run_delivery_bundle` / `generate_dashboard` 五类直算）成功后**自动保存输入草稿**并在返回体附 `draft_id` + `draft_note`（30 天滚动有效，每次使用自动续期）。本工具是「数据可控」承诺的闭环入口。

**入参：**
  - `action` （必填） string · 枚举: list / delete / export
      list=列出我的草稿；delete=删除（立即生效）；export=打包导出 zip（72h 下载短链）
  - `draft_id` （可选） string
      delete 必填；export 可选（缺省=导出全部）

**草稿复用语法（配合计算类工具）：** 计算工具新增 `draft_id` 参数——单独传 = 原样复用上次输入；`draft_id + files` = 只传变化的文件（部分替换合并，其余沿用草稿），无需全量重传。

---

## `submit_feedback`

提交用户反馈（2026-09-12 新增）：宿主AI在用户对工具/结果/平台表达不满、建议或疑问时调用，把反馈转录落库（平台侧每日巡检处理）。content=用户原话或忠实摘要（勿加入AI自己的推测）；涉及具体失败时附 tool 与 rid（从报错返回里取）。告知用户已记录。低门槛：无需先读总则。

**入参：**
  - `content` （必填） string
      反馈内容（2~2000字，用户原话或忠实摘要）
  - `tool` （可选） string
      涉及的工具名（可选）
  - `rid` （可选） string
      关联运行id（可选，报错返回里的 rid）
  - `contact` （可选） string
      用户自愿留下的联系方式（可选）

---

---

## `run_report_layout`

专业报告排版：任意内容完整的Word基础稿（可研/经济评价/实施方案/绩效评价/后评价/审查报告等非公文类）→ 专业版式成稿.docx——封面（项目名/报告类型双行、超长均衡折行）+真目录（静态真实页码、可点击跳转）+标题序号归一+正文（仿宋四号/首行2字符/数字千分位）+表格全套规范（表头跨页重复/数据列右对齐/题注黑体居中）；11张E投横向附表自动识别保留并按年份分块续页（数字绝不换行、小计列同宽）。四要素必填：title（报告标题/项目名）/kind（文件类别）/org（编制单位）/date（编制日期）。table_captions 可选（题注清单；表格数≠题注数默认中止，用户明确同意后可 allow_no_caption=true）；外部稿件一级标题形态特殊时传 h1_pattern。默认返回72h下载短链（return_mode="base64" 可回退）。公文类请改用 generate_word_report(report_type=gongwen)。

**入参：**
  - `file_base64` （可选） string
      基础稿docx全文base64（与file_url二选一）
  - `file_url` （可选） string
      基础稿http/https直链（服务器侧抓取，≤20MB；与file_base64二选一）
  - `file_name` （可选） string
      输出文件名（默认 {title}.docx）
  - `title` （必填） string
      报告标题/项目名（自带类别词尾缀时封面自动拆为 项目名+类别 双行）
  - `kind` （必填） string
      文件类别：实施方案/可行性研究报告/经济评价报告/绩效评价报告/后评价报告/审查报告等
  - `org` （必填） string
      编制单位
  - `date` （必填） string
      编制日期：2026-10 或 2026年10月
  - `subtitle` （可选） string
      封面副题，如（送审稿）
  - `table_captions` （可选） array
      表题注清单 ["表X-Y 名称",...]（统一渲染黑体12居中；表格数≠题注数默认中止）
  - `allow_no_caption` （可选） boolean
      仅当用户明确同意无题注时传 true
  - `h1_pattern` （可选） string
      一级标题正则适配（外部稿件标题形态非 第N章 时，如 ^[一二三四五六七八九十]+、）
  - `return_mode` （可选） string · 枚举: base64 / url
      成品交付方式：默认 url——72h下载短链；base64 可回退

---

## `skill_op_entry`

运营阶段月度实际数据录入+偏差分析（2026-10-15 新增）：用户告知上月实际经营数据（收入/成本/利息/还本等），AI 调本工具录入并触发偏差分析。同月重复录入=覆盖修正。录入后自动对比预测值（来自项目报表），返回偏差报告+预警+趋势判断。参数：month=月份（YYYY-MM 必填）；revenue=当月收入（万元）；cost=当月成本含利息还本（万元）；interest=其中利息（万元，可选）；principal=其中还本（万元，可选）；other_in=其他流入（万元，可选）；other_out=其他流出（万元，可选）；note=备注（可选）；revenue_items=分项收入数组[{name,qty,price,amount}]（可选——量价分项，未显式给revenue时自动按分项汇总）；cost_items=分项成本数组[{name,amount}]（可选，同上）；receivables/payables/cash_balance=期末应收/应付/现金余额（万，可选——现金低于当月还本付息触发流动性预警）；budget_revenue/budget_cost=月度预算收入/成本（万，可选——年度预算双轨基准）；p_id=项目编号（数字，如 58，必填——用于定位项目报表做对比）；stage=阶段（scheme_stage/contract_stage，默认 contract_stage）。现金流量表自动映射（2026-11-02 固化）：用户传来实际现金流量表（Word/Excel/截图/粘贴文本）时，AI 直接按下表映射后调本工具，无需用户指定字段——「销售商品、提供劳务收到的现金」→revenue；「收到的其他与经营活动有关的现金」→other_in；「购买商品/接受劳务/职工薪酬/各项税费支付的现金」合计→cost；「偿付利息所支付的现金」→interest；「偿还债务所支付的现金」→principal；「分配股利、利润所支付的现金」及投资活动流出等其他流出→other_out；「期末现金及现金等价物余额」→cash_balance。现金流量表天然不含应收应付与预算数（可选字段，缺失不阻塞分析）；实际表为收付实现制，与预测基准（现金口径）天然同口径。数据源统一（2026-11-02）：录入成功后自动同步 E投 网站运营阶段 KPI 表（一处录入两处生效——网站表单页直接可见可结算）；若网站侧同月已有不同值将返回 conflicts 提示，经用户确认后可带 force=1 重录覆盖。

**入参：**
  - `month` （必填） string
      月份 YYYY-MM，如 2027-01
  - `p_id` （必填） string
      E投项目编号（纯数字）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage
      阶段（默认 contract_stage）
  - `revenue` （可选） number
      当月收入（万元）
  - `cost` （可选） number
      当月成本（万元，不含利息还本）
  - `interest` （可选） number
      当月支付利息（万元）
  - `principal` （可选） number
      当月还本（万元）
  - `dividend` （可选） number
      投资人分红（万元，可选）——投资人视角偏差分析用（与网站表单同步通道对称）
  - `other_in` （可选） number
      其他现金流入（万元）
  - `other_out` （可选） number
      其他现金流出（万元）
  - `revenue_items` （可选） array
      分项收入数组[{name,qty,price,amount}]（可选）——量价分项；未显式给revenue时自动按分项求和
  - `cost_items` （可选） array
      分项成本数组[{name,amount}]（可选，同上自动汇总）
  - `receivables` （可选） number
      期末应收余额（万元，可选）
  - `payables` （可选） number
      期末应付余额（万元，可选）
  - `cash_balance` （可选） number
      期末现金存量（万元，可选）——现金低于当月还本付息触发流动性预警
  - `budget_revenue` （可选） number
      月度预算收入（万元，可选）——预算执行率双轨基准
  - `budget_cost` （可选） number
      月度预算成本（万元，可选）
  - `note` （可选） string
      备注（如：本月有一次大修）
  - `reason` （可选） string
      偏差原因（如：政府保底量未达标/市场需求下降/原材料涨价/设备故障维修/不可抗力等）——用户主动说明或AI追问后填写
  - `responsible` （可选） string · 枚举: 政府方 / 社会资本方 / 运营商 / 不可抗力 / 双方共同
      责任主体——根据偏差原因归属：政府原因→政府方，运营成本原因→运营商，市场原因→双方共同，自然灾害→不可抗力
  - `dev_type` （可选） string · 枚举: 永久 / 时间 / 未定
      偏差性质（2026-11-03 阶段 3）：永久=不可逆偏差（调价未执行/需求下降，影响全期预测）；时间=时点性偏差（补贴延迟到账/回款时点差，后续月自然转回）；未定=暂估待判（默认；确认性质后同月覆盖重录即可改判）

---

## `skill_op_import`

运营数据Excel批量导入（2026-10-27 P2新增）：用户上传财务月报Excel（.xlsx）一次性导入多月运营数据并触发偏差分析。列名自动识别：月份（必需）+收入/成本/利息/还本/其他流入/其他流出/分红/期末现金/应收/应付/预算收入/预算成本/备注（可选）。同月=覆盖更新。用户说「导入运营数据/批量导月报/上传运营Excel」时调本工具。参数：p_id=项目编号（必填）；file_name=文件名（必填）；file_base64=Excel的base64（必填）；stage=阶段（默认 contract_stage）。

**入参：**
  - `p_id` （必填） string
      E投项目编号（纯数字）
  - `file_name` （必填） string
      Excel文件名（.xlsx）
  - `file_base64` （必填） string
      Excel文件base64（≤15MB）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage
      阶段（默认 contract_stage）

---

## `skill_op_settle`

运营月度结算（2026-11-02 阶段2·数据源统一）：触发 E投 网站结算——目标指标滚动更新（IRR/NPV 按月重算）+AI判定依据（连续损失跟踪）+运营报表落盘。用户说「结算 X 月」「结账」时调本工具。前置：该月数据已录入（对话/Excel/网站表单均可）。参数：p_id（必填）；month=YYYY-MM（必填）；complete=strict|zero（默认strict——缺行返回清单引导补录；zero=补齐缺行按0结算——驾驶舱未录字段视为0）。结算成功返回该月目标指标（target_irr/npv 等）。

**入参：**
  - `p_id` （必填） string
      E投项目编号（纯数字）
  - `month` （必填） string
      结算月份 YYYY-MM
  - `complete` （可选） string · 枚举: strict / zero
      strict=缺行引导补录（默认）；zero=缺行按0结算

---

## `skill_op_dashboard`

运营阶段动态监测看板（2026-10-15 新增）：查看项目当前运营状态——已录入月数、收入/成本偏差、趋势判断（改善/稳定/恶化）、预警列表（含连续同向趋势/复合恶化/流动性增强预警）、逐月明细、YTD年度累计口径对比（季节性免疫）、DSCR月度偿债备付率（<1.0严重/1.0~1.2关注）。用户说「看看运营情况」「项目运营怎么样了」时调本工具。数据源统一（2026-11-02）：分析前自动拉取 E投 网站表单已录月度数据合并——网站/对话双通道录入互认，一个月不漏。参数：p_id=项目编号（必填）；stage=阶段（默认 contract_stage）。

**入参：**
  - `p_id` （必填） string
      E投项目编号（纯数字）
  - `stage` （可选） string · 枚举: scheme_stage / contract_stage
      阶段（默认 contract_stage）

---
