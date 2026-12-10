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
本地合成样例端到端验证（synthetic，非官方案例结果）：
- extract_doc 实际抽取成功（文本/图表编号/数值）；build 生成可编辑 pptx；check --strict 全绿；
- 金标准与对照机制：给出 gold_pages.json 的页级结构示例与 ab_record.md 的逐页处置记录格式
  （对照条目标明为示例），作为"可核验、可复用"的落点说明；
- 与"基础做法"（段落直贴/引用未校验/数值未保留）的差异在 ab_record 中逐页留痕说明。
限制：未在官方 3 个固定案例上运行；扫描 PDF 依赖 pymupdf 文本层，抽取失败如实标记。
