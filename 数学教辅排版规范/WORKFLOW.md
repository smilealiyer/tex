# LaTeX 排版处理工作流

> 快速入门指南。详细规则见 [排版规范.md](排版规范.md)。

---

## 8 步处理流程

每完成一步，运行对应验证命令。

```
第1步：修复文档类 (→ \documentclass{jiangyi}) 和宏包 (+tikz, -amssymb)
      验证: grep "documentclass" $FILE && grep -c "amssymb" $FILE

第2步：修复环境映射
      definition → theorem[标题=..., 难度=x.x, 章节=1]
      题目块    → example[标题=..., 难度=x.x, 章节=1]
      解析块    → analyse（不带参数）
      验证: grep -c 'begin{' $FILE = grep -c 'end{' $FILE

第3步：重写标题（去除年份/卷名/题号/例题/变式/练习）
      验证: grep -o '标题=[^,]*, 难度=[0-9.]*' $FILE | sort | uniq -d

第4步：修正出处标注
      真题 → \textup{[年份·来源]}，多选 → \textup{[多选]}
      情景题/综合题/自编题 → 不标注

第5步：选择题重新排版
      行内排列 \hfill，四个选项尽量放一行，均匀分布
      禁用 \makebox、itemize、enumerate、\hskip
      验证: grep -c 'makebox\|itemize\|enumerate\|hskip' $FILE

第6步：解析风格化
      - 解析开头直接给答案（如 "A．"、"ACD．"）
      - 选项分析间空行分隔（每个"对于 X，"之间空一行）
      - 推导链用 \implies（只在 \[...\] 中）
      - 删除"显然/易知"等冗余词
      - 导数单调性用表格
      验证: grep -n '\$.*\\implies.*\$' $FILE

第7步：图片位置调整
      解析图 → analyse 内开头，"如图所示，"紧跟 \includegraphics
      题目图 → example 内

第8步：格式统一
      行内公式 $...$（禁止 \(...\)），段落空行分隔
      长公式（含分式/根式/推导链）→ \[...\]
      验证: grep -c '\\(' $FILE
```

## 快速验证脚本

```bash
#!/bin/bash
FILE=$1
echo "=== amssymb ===" && grep -c "amssymb" "$FILE"
echo "=== makebox/itemize/enumerate/hskip ===" && grep -c "\\makebox\|\\begin{itemize}\|\\begin{enumerate}\|\\hskip" "$FILE"
echo "=== analyse[] ===" && grep -n '\\begin{analyse}\[' "$FILE"
echo "=== \implies inline ===" && grep -n '\$.*\\implies.*\$' "$FILE"
echo "=== \therefore/\because ===" && grep -n '\\therefore\|\\because' "$FILE"
echo "=== dup title ===" && grep -o '标题=[^,]*, 难度=[0-9.]*' "$FILE" | sort | uniq -d
echo "=== compile ===" && xelatex -interaction=nonstopmode "$FILE" 2>&1 | tail -15
```

---

详细规则、示例、表格模板均见 [排版规范.md](排版规范.md)。
