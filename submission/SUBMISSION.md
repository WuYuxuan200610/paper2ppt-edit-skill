# SUBMISSION.md

## 好任务
学术汇报场景最高频的真实工作不是"从零生成"，而是**在业界模板上生成后不断编辑迭代**：改数字、
插图表、调版式，改一页不该碰坏母版，多轮下来还能回退、说得清交付版。现有 Agent 的常见失败
是：把摘要整段塞进文本框、数字按印象取整、图表放占位图或凭空生成曲线、改一页改坏所有页、
迭代后无法回退。本作品把"生成/编辑/迭代"做成带版本纪律和机器校验的可运行 Skill。

## 好作品
入口 `/app/submission/SKILL.md`（`paper2ppt-edit`）。六阶段：读取（extract_doc.py 实际解析）
→ 页计划（保留起始示稿母版骨架）→ 图表插入（ref+location+data_values 三件套数据绑定，
禁占位图/凭空曲线）→ 内容编辑（局部低副作用、不覆盖主题）→ 多轮迭代（WORKLOG：每轮
[vN] 目标页/动作/原因/槽位/结果，改坏回退上一版，DELIVERABLE=vN）→ 校验交付
（check_evidence.py --strict 含"母版未动"与版本日志完整性；渲染 PDF/PNG 检查溢出/字体/裁切；
result.json 记 case_id/output_contract/status/uncertainties/edits）。`rules/editing-rules.md`
六类底线；`config/skill.yaml` 参数化（local_only/preserve_theme/master_intact 等）。
边界：不负责论文精读结论、科研绘图美化、学术写作润色。

## 好效果（如实）
本地用合成论文样例 + 5 页起始示稿验证：extract_doc 抽取数值/图/表成功；build 生成 5 页 .pptx（可编辑）；模拟一轮编辑（改数值+插 Fig.2）后 check_evidence --strict 通过、母版结构比对仅含目标页内容差异；WORKLOG 记录 2 轮版本，可回退。### 内容正确性自证（synthetic 样例）
本地合成样例的量化记录：5 页稿引用 Fig.1/2/3 与 Table.1（均真实存在），页面出现的数值与单位
（12.4 um/min、18%、n=328、30 min、95% CI [8,27]）均在抽取文本中可定位；页序按
问题→方法→证据→结论；五类页齐备且页数不超上限。以上为合成样例自证，非官方案例结果。
限制：未在官方 3 个固定案例实测；扫描 PDF 依赖 pymupdf 文本层，失败如实标记。

### 交付契约与预算适配（v4）
- 新增 `scripts/finalize_result.py`：运行时读取案例 `output_contract`，**逐字生成**契约字段的
  `result.json`（不再自造字段名），缺字段显式记入 `exceptions`；
- 新增 `scripts/export_pdf.py`：LibreOffice/unoconv/pdftoppm 优先，真实产出 PDF+PNG 预览，
  无转换器时写明确异常记录而非静默缺失；
- SKILL 顶部新增"交付纪律"：64 请求 / 900 秒 / 单响应 16384 tokens 预算内，15 次请求内先落
  可用 pptx 与合规 result.json，禁止从头重来（对应运行契约的 save-partial-early 要求）。

### v6 内容底线 + 编辑适配（本版唯一改动轴）
按归因结论（只有改变隐藏运行真实产物才移动分数；本套行为约束在 ppt-c7b80f0d 上已将 71 提到 73）：
- 每页 claim/要点/证据/备注的内容底线（实质论断、真实数字、真实图表引用、防问备注、论证页序）；
- **编辑/适配模式**：保留起始示稿原有页面与内容，只改工作单指定的目标页，未指定页一个字节不动，
  修改写入 change_log，无法完成项记入 exceptions。
