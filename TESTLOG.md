# Drill Coach MVP — 测试记录

日期：2026-12-10（赛期内，16:00 开工红线之后开工）
位置：`~/workspace/goals/ai/files/drill-coach/`

## 已跑的检查（全部通过）

1. **JS 语法**：提取 `<script>` 内容，`node --check` 通过。
2. **HTML 结构**：Python `html.parser` 检查，未闭合标签 0 个。
3. **T1 KMP next 数组独立验证**（node 独立实现经典 next 算法复算）：
   - `ababaa` → `[-1,0,0,1,2,3]`，与题库选项 A 一致 ✓
   - `aabaaa` → `[-1,0,1,0,1,2]`，与题库选项 A 一致 ✓
   - `abcab` 的 next[4] = 1，与题库填空答案一致 ✓
4. **逻辑测试**（node vm 加载真实脚本，`document` 未定义时跳过 init）：
   - 提示词模板含设计 §6 全部要素（原题、同一概念/难度/不同场景、严格 JSON）✓
   - 示例题库 4 科 × 3 道，每道含 stem/hint/solution/answer；选择题答案均为有效选项字母 ✓
   - T1 模拟：CS 题库答 A/A/1 → 3/3 全对 → 已掌握 ✓
   - T6 模拟：错 1 道 → 2/3 → 未掌握，显示“再练 3 道” ✓
   - 代码中无真实 API Key（仅 `sk-...` 占位符），未引用 strive-deploy ✓

## 未在本地跑通的部分（需浏览器实测）

- T2（数学极限出题）、T3（英语阅读出题）：需配 DeepSeek Key 后在浏览器里点“生成 3 道题”实测；示例题库的数学/英语题答案已人工核对（极限 3、2、1；meticulous=B、neither...nor...=were、diligent=勤奋的）。
- T4：按本次任务要求，无 Key 时改用标注“示例”的本地题库兜底（与设计文档“提示配 Key”不同，页面已明确标注）；不崩、不出半截题。
- T5（刷新后历史还在）：localStorage 读写代码已实现，待浏览器实测。
- DeepSeek 真实调用：未实测（无 Key 可用）；调用参数与 Strive 已验证的封装一致（deepseek-chat、temperature 0.7、max_tokens 2000、response_format json_object，JSON 失败重试 1 次）。

## 已知 MVP 限制

- 示例题库每科只有 3 道；“再练 3 道”在示例模式下是同一批题打乱顺序，页面已明确告知，配 Key 后可出新题。
- 功能清单第 6 项（免费网课推荐）与第 7 项（一键复制）未做，按设计属于“有时间再做”。
