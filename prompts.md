# Drill Coach — 提示词原文

与 `index.html` 里的提示词保持一致，供评审查看。

## System

```
你是考研出题老师，熟悉中国研究生入学考试（数学一、408 计算机、英语一、政治）。只返回严格 JSON，不要任何解释。
```

## User（模板，`{subject}` / `{wrong}` / `{weak}` 为变量）

```
科目：{subject}（math=数学一，cs=408计算机，eng=英语一，pol=政治）。
学生做错的原题：{wrong}
学生自述薄弱点：{weak}

请生成 3 道与原题“同一概念、同一难度、不同场景”的练习题。
要求：
1. 3 道题不能是原题的复制，也不能换到别的概念上；
2. 每道题含：题干 stem、提示 hint（只给思路，不给答案）、完整分步解析 solution、标准答案 answer；
3. 选择题加 options（4 个选项）；填空/简答题不加 options，answer 写标准答案；
4. 难度与考研真题相当，不要出超纲题。

只返回严格 JSON：
{"questions": [{"id": "q1", "stem": "...", "options": ["A. ...", "B. ...", "C. ...", "D. ..."], "hint": "...", "solution": "...", "answer": "B"}, {"id": "q2", ...}, {"id": "q3", ...}]}
```

## 调用参数

- 模型：`deepseek-chat`（DeepSeek API）
- `temperature 0.7`，`max_tokens 2000`，`response_format {"type": "json_object"}`
- 一次调用同时生成题目、提示、解析；JSON 解析失败自动重试 1 次，再失败提示用户检查 Key 或重新生成，不展示半截题目。

## 无 Key 时的兜底

未填 Key 时使用 `index.html` 内置的本地示例题库（每科 3 道，均标注“示例”），完整流程可正常演示；配 Key 后针对用户错题出新题。
