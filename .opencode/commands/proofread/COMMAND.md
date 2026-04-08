---
description: 大创项目/商业计划书校对工作流。协调 proofreader 和 slide-auditor 进行排版和语病检查。
---

# 校对工作流 (Proofread Workflow)

协调并执行商业计划书 (Word/Markdown/PDF) 和路演 PPT (PPT/PDF) 的校对工作。

**用法:** `/proofread [文件名]`

---

## 流程

1. **确定文件类型:**
   - 如果是商业计划书（如 `.md`, `.docx`, `.tex`），调用 `proofreader` 助手。
   - 如果是路演 PPT（如 `.ppt`, `.pptx`, `presentation_*.tex/md`），同时调用 `proofreader` 和 `slide-auditor` 助手。

2. **运行 `proofreader` 助手:**
   - 让 `proofreader` 分析文本的语法、错别字、语气和格式一致性。

3. **运行 `slide-auditor` 助手（如适用）:**
   - 让 `slide-auditor` 分析视觉排版、文本密度和演讲逻辑。

4. **运行 `verifier` 助手:**
   - 让 `verifier` 确保文件能够正确编译/渲染（如果是 markdown/LaTeX）。

5. **整合报告:**
   - 将所有发现的问题整合到一份具有可操作性的报告中。
   - 保存至 `quality_reports/proofread_[filename].md`。

---

## 输出格式

```markdown
# 商业计划书/路演PPT 校对报告: [文件名]

**日期:** [YYYY-MM-DD]

## 1. 语法与语调
[由 proofreader 发现的问题]

## 2. 排版与格式
[由 slide-auditor 或 proofreader 发现的问题]

## 3. 编译/渲染状态
[来自 verifier 的验证结果]

## 4. 修改建议汇总
- [ ] 待办事项 1
- [ ] 待办事项 2
```
