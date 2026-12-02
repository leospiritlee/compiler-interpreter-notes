# 第3章 正则与有限自动机：词法的机器模型

**一句话**：`regular expression` 描述词素的构词规则，`finite-state automaton` 给出识别它的算法，二者一一对应，这是把词法规则自动变成识别器的理论基础。

**为什么需要它**：第 2 章说词素要按规则切分，但「规则」本身需要一种既能书写、又能机器执行的表示。Wikipedia 的 regular expression 词条说明正则表达式描述 `regular language`；finite-state machine 词条则给出识别这类语言的机器模型。综合报告口径：正是这种一一对应，让「写规则」与「写识别器」变成同一件事的两面，词法分析器才可能被自动生成。

**核心结构**：`regular language` 是可由 `regular expression` 或 `regular grammar` 描述的语言类。识别它的机器是 `finite-state machine`，也称 `finite-state automaton`，分为 `deterministic finite automaton` 与 `nondeterministic finite automaton` 两类。前者每个状态对每个输入符号只有一条转移，后者可以有多条；二者识别能力等价。

**关键设计**：从 `regular expression` 出发可以构造 `nondeterministic finite automaton`，再转换成等价的 `deterministic finite automaton`，最后用 `state minimization` 减少状态数量。综合报告口径：这条转换链是「描述→机器→精简」的标准路线，它把语言描述自动变成可执行的词法识别器。

**拆解**：

### 正则语言与正则文法
`regular language` 是最简单的一类形式语言，`regular expression` 是它的书写方式，`regular grammar` 是它的文法形式。三者描述同一集合，只是角度不同：表达式偏工程书写，文法偏形式推导。

### 有限自动机
`finite-state automaton` 由有限个状态与转移构成，读入字符后按转移前进。它不需要回溯栈，空间固定，因而非常适合逐字符扫描——这正是词素识别需要的性质。

### 确定与非确定
`nondeterministic finite automaton` 允许一个状态对同一符号有多条转移，书写上更紧凑；`deterministic finite automaton` 转移唯一，执行上更直接。Wikipedia 的词条给出了从前者构造后者的子集构造法。

### 状态最小化
`state minimization` 把等价状态合并，减少 `deterministic finite automaton` 的状态数。综合报告口径：这一步不识别能力，只压缩实现规模，是理论落地为高效代码的关键一环。

**今天怎么做**：设计词法规则时，先确认每条规则确实落在 `regular language` 范围内，再考虑用 `deterministic finite automaton` 实现。**延伸，非语料原文**：今天的正则引擎提供了环视、反向引用等超出正则语言表达力的扩展，这些不是有限自动机能直接识别的；语料只讲 `regular expression` 与 `finite-state automaton` 的对应关系，不展开这些现代扩展。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `finite-state automaton` 能识别括号配对这类嵌套结构。它只能识别 `regular language`，无法计数任意深度的嵌套，那需要第 4 章的 `context-free grammar`。另一个误解是 `nondeterministic finite automaton` 比确定式「更强」——二者识别能力相同，差别只在书写便利与执行效率。

**记住这一句**：`regular expression` 写规则，`finite-state automaton` 跑规则，`deterministic finite automaton` 与 `nondeterministic finite automaton` 等价，`state minimization` 负责压缩实现。

</div>
