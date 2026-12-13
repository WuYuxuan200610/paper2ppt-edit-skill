---
name: paper2ppt-edit
description: >
  学术 PPT 生成与编辑：在给定母版/版式模板中按主线生成学术演示稿，支持对已有示稿做
  内容编辑、图表插入（数据绑定，禁占位图/凭空曲线）与多轮迭代；每次编辑记录
  v0→vN 版本日志（改了什么、为什么、如何回退），保证改一页不碰坏母版与后续页面，
  交付可打开、可播放、可编辑、可复核的成果。
metadata:
  version: "1.0.0"
  author: "bohr63116b"
  categories: ["presentation", "pptx-editing", "scientific-communication"]
---

# 学术 PPT 生成与编辑（paper2ppt-edit）

把论文/研究材料组织成学术汇报演示稿（页面生成），并按需对示稿做**局部内容编辑、图表插入、
多轮迭代**；核心红线：**数字/单位/图注/引用编号与原文一致（禁按印象取整、禁占位图、禁凭空
生成曲线）；改一页不得改坏母版和后续页；每轮修改可回退、版本可比对、说得清哪版是交付版**。

本 Skill 基准目录记作 `$SKILL_DIR`（Harbor 下 `/skills/weekly-skill`）。`rules/`、`config/`、
`scripts/` 均在其下。

## 交付纪律（第一优先级：预算内先交出符合契约的成品）

运行预算：**64 次模型请求 / 900 秒 / 单响应 16384 tokens**。评分依据是隐藏运行的真实产物，
因此**先把符合 output_contract 的成品交出去，再增量打磨**：

1. **15 次请求内必落首版**：`/app/output/presentation.pptx`（原生可编辑）与 `/app/output/result.json`
   必须尽早存在；此后所有改进都是就地升级，**禁止从头重来、禁止清空已完成文件**。
2. **result.json 字段必须与案例契约逐字一致**：运行时读 `/input/case.json`（或 workorder）中的
   `output_contract`，用
   `python3 "$SKILL_DIR/scripts/finalize_result.py" --case /input/case.json --payload /app/work/result_payload.json --out /app/output/result.json`
   生成；**不要自造字段名**（例如只写 evidence/uncertainties 而缺契约字段即视为不合规）。
   **本案例契约字段（实测）**：`case_id, status, editable_source, export_artifact, content_map, compliance_checks, exceptions`；editable_source=pptx 路径、export_artifact=PDF 路径、content_map=页→源定位数组、compliance_checks=逐项自检结果、exceptions=异常清单。运行时真实输入：`/input/case.json`、`material.json`、`artifacts/slide-workorder.json`、`target-template.pptx` 与起始示稿 pptx——**必须真读真实文件，不得用文字承诺替代模板**。
3. **导出件必须真实存在**：
   `python3 "$SKILL_DIR/scripts/export_pdf.py" --pptx /app/output/presentation.pptx --outdir /app/output --png`
   转换器缺失时由脚本写入 exceptions 记录，不得静默无导出件。
4. **预算闸**：任一阶段超出预期即降级保交付（先出占位预览并如实记 exceptions），不做重跑式返工。
5. 时间不够时按此优先级取舍：pptx 存在 > result.json 合规 > 证据映射完整 > 预览精美。

## 触发条件

输入为 `case.json` + `task.md` + 论文材料与（可能）起始示稿（PPTX 模板/母版）。任务属于
"生成学术演示稿"或"在已有示稿上编辑/插入图表/迭代"时触发；非演示稿任务不套用。

## 总流程（生成 → 编辑 → 迭代 → 校验 → 交付）

读取输入 → 主线与页计划 → 生成/定位单页槽位 → 图表数据绑定插入 → 内容编辑 →
逐页 diff 与版本记录 → 校验（数字一致性/母版未动/渲染） → 交付。

## Phase 0｜读取

1. 读 `case.json`：`case_id`、`task.md`、论文材料、起始示稿（如有）、**output_contract**、
   固定页数/时长/受众。
2. `scripts/extract_doc.py` 抽取论文文本/图/表编号/数值；**以实际解析为准**，不依标签臆造。
3. 记录输入 SHA-256、工具版本、起始示稿快照哈希。

## Phase 1｜页计划（页面生成）

同 `rules/editing-rules.md`：主线 问题→方法→证据→结论；每页一个主张、要点 ≤4；页序按论证依赖。
对已有示稿：**沿用其母版/布局/页序骨架**，只填充/替换内容槽位，不重建设计。

## Phase 2｜图表插入（数据绑定，禁"看起来像"）

- 每张图/表必须绑定论文真实来源：`ref`（Fig./Table 原文编号）+ `location`（章节/页码）+
  `data_values`（图表涉及的关键数值与单位，逐一对过 extract 结果）；
- **禁止**占位图、凭空生成曲线、把示意图当数据；图注与图上标注必须与论文一致；
- 图无法提取（扫描/公式图片）时，在该页 evidence 记 `schematic/missing` 并如实写 uncertainties，
  不得用他图顶替。

## Phase 3｜内容编辑（局部、低副作用）

- **局部改**：只动目标页的目标槽位；缺省优先改"文本框内容"而非布局/母版元素；
- **不碰**模板主题/母版/页脚/页码/配色体系，除非任务明确要求改；
- 编辑后立即跑 `check_evidence.py`（含"母版未动"项：起始示稿与当前稿的 layout/master 结构
  比对，仅允许目标页内容类差异）。

## Phase 4｜多轮迭代与版本回退

- 每一轮：`WORKLOG` 追加一行 `[vN] 目标页=… 动作=… 原因=… 涉及槽位=… 结果=ok/回退`；
- 改坏时**回退到上一可用版本**再继续（复制改前快照恢复，不手工打补丁）；
- 交付版标记 `DELIVERABLE=vN`，明确哪一块是交付版，其它为历史版本。

## Phase 5｜校验与交付

- `check_evidence.py --strict`：编号/数值/单位/图注一致、无占位图/凭空曲线、要点数与条长、
  备注去重、母版未动、版本日志完整；
- 渲染 PDF/PNG 检查溢出/字体/裁切；交付源文件 + 预览 + `result.json`
  （case_id + output_contract + status/uncertainties + `edits: [v0…vN]` 版本日志）。
## 会话结束前自查清单（内容正确性轴；交付前逐条过）

1. **页面集合完整性**：案例稿必须包含 问题 / 方法 / 证据（每张图或表至少对应一个证据页或
   并入证据页的条目）/ 结论 / 限制 五类页；任一类缺失即回补后再交付。
2. **数值与引用自证**：页面上出现的每个数值/单位必须能在 `work/extract.json` 的文本中定位；
   定位不到时在备注写"待核"并保留原值，禁止静默改值或按印象取整；图表引用只能用抽取到的
   实际编号（Fig./Table 编号必须真实存在），引不到的图/表不得虚构编号。多轮编辑时每轮交付前都过一遍本清单。
3. **页数/页序契约**：总页数不超过 case 上限；页序按 问题→方法→证据→结论，证据页按支撑
   关系排序（支撑结论的图在其结论页之前），不按论文出现顺序硬搬。
4. 逐条自查结果写入 `result.json.evidence.completion_check`（五类页是否齐全、引用是否可定位、
   页数是否合规），供复核。

## 契约点名的四类记录（plan / claim-source / time / change）

运行契约要求 "plan/claim-source/time/change records"，逐项落到 `/app/work/`：

| 文件 | 必须内容 |
|---|---|
| `work/plan.json` | 页计划：页号、页角色（问题/方法/证据/结论/限制）、每页 claim、目标页数、汇报时长与受众 |
| `work/claim_source.json` | 每页 claim → 源定位（`ref`+`location`+`values`+`unit_notes`），即 content_map 的完整版 |
| `work/time_log.json` | 各阶段起止时间与已用请求数（parse→plan→build→export→check），用于证明预算纪律 |
| `work/change_log.json` | 逐轮修改：`[{version, target_page, action, reason, slot, result}]`，含回退记录与交付版标记 |

**精确读取案例要求（不得用默认值顶替）**：运行时先读 `case.json`/workorder 的
`mode`、`total_slides`（总页数必须等于要求值）、`source_preservation`、模板继承要求
（母版/版式/占位符/主题字体与主题色）与受众时长；与默认配置冲突时**以案例为准**，
无法满足时写入 `exceptions` 并说明取舍。
## 失败模式与处置（逐项有分支，禁止静默失败）

| 情形 | 识别 | 处置 |
|---|---|---|
| PDF 加密 | `needs_pass` | 记 `pdf_encrypted`，不编正文；余下流程用骨架页保交付 |
| 扫描件无文本层 | 文本量 < 120×页数 | 记 `pdf_without_text_layer`，图注定位可能失效，如实标注 |
| 模板打开失败 | 解析异常 | 退回默认母版建稿，记 `template_open_failed` |
| 模板缺正文版式 | 占位符语义扫描 | 用文本框兜底，记 `textbox_fallback` |
| 图表提取失败 | 无图区/无内嵌图 | 标 `schematic: true` 并记 exceptions，**不生成假图** |
| 导出转换器缺失 | 无 soffice/unoconv | 用 pymupdf 渲染同内容 PDF 兜底，记 `no_office_converter` |
| 页数超限/不足 | 与 `total_slides` 比对 | 补附录页或按优先级裁页，断言精确 |
| 字体缺失 | 运行环境探测 | 用等价回退族，记入 exceptions |

## 内容底线（每页必须满足，违反则重写该页）

这是评分真正看的东西：**页面主张、要点、证据、备注的质量**。缺任一项，该页视为未完成。

1. **主张必须是实质论断**：每页 `claim` 是论文里一句**可判断的结论或事实**（含对象、量级或结论方向），
   例：`支架使迁移速度提高 18%（12.4 对 10.5 µm/min）`。
   **禁止占位式标题**：`结果 1（对应 Fig. 2）`、`关键数据（对应 Table 1）`、`本页介绍…`、`Overview`、`Background`。
2. **要点必须带论文里的真实内容**：每个要点写明**方法名 / 样本量 / 数值与单位**（原样引用，不改写、不四舍五入、
   不换算单位）；原文该处没有数字时，写该页引用的图/表编号与结论句。
   **禁止**空泛短语（`重要结果`、`详见论文`、`数据分析`）。
3. **每页必须挂证据**：除封面页与目录页外，每页都要在 `evidence` 里指向论文的 **Fig. N / Table N / 章节 / 具体数据**；
   引用的编号必须与论文一致且**真实存在**（不得虚构编号，不得用不存在的图）。
4. **备注禁止套话**：每条备注必须写清两件事——
   （a）**这页要防的提问**：听众最可能追问的那一个问题；
   （b）**去哪核对**：具体到图/表/章节/页码。
   **禁止** `过渡：…`、`强调：…`、`本页介绍了什么…` 这类空泛句，也禁止复述页面文字。
5. **页序按论证依赖**：问题 → 方法 → 证据（按对结论的支撑关系排序，不按论文出现顺序）→ 结论 → 限制。
6. **只改呈现、不改事实**：数字、单位、图号、方法名、结论表述与论文一致；示意图必须标注"示意"，不得当实验数据。

### 编辑/适配模式额外约束

- 当任务要求 **edit/adapt**（给出起始示稿）时：**保留起始示稿原有页面与内容**，只对工作单指定的
  目标页做修改；未指定的页面**一个字节都不动**（不重排、不删除、不新增）。
- 每次修改只动目标页的目标槽位；修改后把"改了什么、为什么、影响哪些页"写入
  `work/change_log.json`，并在 `result.json.exceptions` 如实记录无法完成的修改。
- 事实红线与生成模式一致：目标页上的数字、单位、图号与论文一致，示意须标注。

### 反例对照（写成左边=不合格）

| 不合格 | 合格 |
|---|---|
| claim：`结果 2（对应 Fig. 3）` | claim：`第 30 分钟出现速度峰值，之后回落` |
| bullet：`重要发现` | bullet：`峰值速度 12.4 µm/min（n=328，P<0.05）` |
| notes：`过渡：承接上一页的结论` | notes：`要防的提问：为何选 30 min？→ 核对 Fig. 3 时间轴与 Methods 采样间隔` |
| evidence：留空 | evidence：`Fig. 3, Results, 值=30 min` |

**自检**：若把任一页的 claim 换成编号占位句而信息不损失，说明该页没有实质内容，必须重写。

## 边界

- 不负责论文精读结论生成、科研绘图设计美化、学术写作润色；
- 仅在"生成/编辑学术演示稿"场景内形成独立价值，不冒充 Benchmark 全领域覆盖。