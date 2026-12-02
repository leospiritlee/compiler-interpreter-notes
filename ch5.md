# 第5章 LL 与 LR：自顶向下和自底向上

**一句话**：`LL parser` 自顶向下按最左推导预测，`LR parser` 自底向上通过 `shift` 与 `reduce` 构造最右推导的逆过程，两者是语法分析的两大路线。

**为什么需要它**：有了 `context-free grammar`，还需决定怎样用它分析具体记号流。Wikipedia 的 LL parser 与 LR parser 词条分别给出两条路线：一条从起始符号往下展开，一条从输入往上归约。综合报告口径：选哪条路线，直接决定分析器能否手写、能处理多广的文法。

**核心结构**：`LL parser` 从左到右读入输入、采用最左推导、按预测方式选择 `production`；`LR parser` 从左到右读入输入、构造最右推导的逆过程，在状态栈上执行 `shift` 与 `reduce`。`LALR` 与 `SLR` 是为缩小分析表规模而做的实用变体。`recursive descent` 是手写自顶向下分析的常见形式。

**关键设计**：`LL parser` 常由 `FIRST` 与 `FOLLOW` 集合构造预测分析表，遇到 `left recursion` 与公共左因子必须先消除；`LR parser` 能处理比 LL 更广的文法。综合报告口径：`LL` 直观、适合手写，`recursive descent` 因此常被教学与手写实现采用；`LR` 表达力强、适合由生成器自动构造。

**拆解**：

### 自顶向下与 LL
`LL parser` 从起始 `nonterminals` 出发，逐步把产生式展开成 `terminals`。它读一个记号、预测一个产生式，过程直观。`predictive parser` 是它的典型实现——靠查表决定用哪条产生式。

### FIRST 与 FOLLOW
`FIRST` 集合告诉分析器某符号串可能以哪些终结符开头，`FOLLOW` 集合告诉分析器某非终结符之后可以跟哪些终结符。二者合并成预测分析表，让 `LL parser` 无需回溯即可选择产生式。

### 自底向上与移进归约
`LR parser` 把输入记号逐个 `shift` 进栈，当栈顶符号串匹配某产生式右部时执行 `reduce`，替换成左部非终结符，直到归约到起始符号。这一过程等价于最右推导的逆。

### LALR、SLR 与递归下降
`SLR` 与 `LALR` 通过合并状态缩小 LR 分析表，代价是表达能力略降；`LALR` 在表达力与表规模之间取得了工程上常用的平衡。另一边，`recursive descent` 用一组互相递归的函数直接实现自顶向下分析，但必须先消除 `left recursion`。

**今天怎么做**：手写分析器时优先消除 `left recursion`、提取公共左因子，再按 `FIRST` 与 `FOLLOW` 组织分支。**延伸，非语料原文**：今天的分析器生成器能自动构造 `LALR` 表，也有 Pratt 解析等手写表达式分析技巧；语料只给出 `LL parser`、`LR parser`、`LALR`、`SLR` 等概念名，不展开这些现代技巧。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `LR parser` 一定优于 `LL parser`。它表达力更强，但分析表更大、构造更复杂；手写场景常选 `LL` 风格。另一个坑是忽视 `left recursion`——左递归会让 `recursive descent` 无限递归，必须先改写产生式。

**记住这一句**：`LL` 自顶向下靠 `FIRST`/`FOLLOW` 预测，`LR` 自底向上靠 `shift`/`reduce` 归约；手写偏好 `recursive descent`，生成器偏好 `LALR`。

</div>
