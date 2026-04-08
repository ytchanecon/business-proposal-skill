---
description: 根据大纲逐节生成商业计划书正文，并自动合并（分步执行）
---

# 撰写项目正文 (Draft Proposal)

基于已确定的大纲，采用“分步执行 (Step by Step)”的策略，逐节撰写商业计划书正文，并最终使用 Python 脚本合并。

**用法:** `/draft-proposal [可选：based on outline.md and market_research.md]`

---

## 步骤

1. **准备阶段:**
   - 读取 `outline.md` 中的大纲结构，并参考 `market_research.md` 中的市场数据和分析。
   - 分析需要撰写的章节总数 N。

2. **逐节撰写循环 (Loop for i from 1 to N):**
   - 针对第 i 节，基于大纲（及参考范文的风格）进行撰写。
   - **内容要求:** 
     - 必须用中文书写。
     - 必须直接撰写可用于提交的正式商业计划书正文。
     - **绝对不要**提及任何专家的评审意见、批评、“诚实版”声明、“红蓝博弈”过程或“回复评审专家”等字眼。
     - 直接展示完善后的商业计划和内容，保持自信、专业的商业语调。
     - 使用段落书写，而不是简单的项目符号（bullet points）。
     - 确保当前章节的内容与前面已经生成的章节内容保持**高度连贯和一致**。
   - 将第 i 节的内容保存到独立文件 `section_i.md`（如 `section_1.md`, `section_2.md` 等）。

3. **自动化合并 (Automated Execution):**
   - 编写一段 Python 代码，将所有生成的 `section_i.md` 文件按顺序合并成一个完整的草稿文件 `draft.md`。
   - 执行该 Python 代码完成合并。
   - 确认合并成功后，可以清理临时的 `section_i.md` 文件。

4. **最终输出:**
   - 告知用户完整的初稿已生成并保存至 `draft.md`。
