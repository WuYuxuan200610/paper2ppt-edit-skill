# paper2ppt-edit — 学术 PPT 生成与编辑（Agentic Science Playground 参赛作品）

演示稿生成 + 内容编辑 + 图表数据绑定插入 + 多轮迭代版本管理。
见 `SKILL.md`（入口）、`rules/editing-rules.md`（六类底线）、`scripts/`、`config/skill.yaml`。

## 使用
1. 输入论文材料 + （可选）起始示稿 + `case.json`；
2. 按 SKILL Phase 1-2 生成页计划，插入图表（ref/location/data_values 三件套）；
3. 编辑遵循局部低副作用：改一页不碰母版；每轮写 `WORKLOG`（vN/动作/原因/槽位/结果）；
4. `python3 scripts/check_evidence.py ... --strict`（含母版未动检查）；
5. 渲染 PDF/PNG 预览，交付 `result.json`（case_id + output_contract + edits 日志）。

依赖：Python 3；可选 pymupdf、python-pptx。License: MIT

## 预算与契约（重要）
运行预算 64 请求 / 900 秒 / 单响应 16384 tokens；先交付、再打磨。
- `python3 scripts/finalize_result.py --case /input/case.json --payload /app/work/result_payload.json --out /app/output/result.json`
  （按案例 output_contract 逐字生成字段）
- `python3 scripts/export_pdf.py --pptx /app/output/presentation.pptx --outdir /app/output --png`
