# 第4章 语法分析：文法与 AST

**一句话**：`parsing` 依据 `context-free grammar` 把 `lexical token` 序列识别成层次结构，产出 `parse tree`，再压成 `abstract syntax tree` 供后续阶段使用。

**为什么需要它**：记号流是扁平的，程序却有嵌套结构——表达式、语句、块彼此包含。Wikipedia 的 parsing 词条指出，语法分析把记号序列按语法规则组织成 `syntax tree`；没有这一步，编译器无法知道哪个 `operator` 先算、哪个作用域属于哪个函数。

**核心结构**：语言的语法由 `grammar` 描述，`context-free grammar` 用 `production` 规定符号如何组合，其中 `terminals` 是记号，`nonterminals` 是语法变量。推导的完整记录是 `parse tree`，也称 `concrete syntax tree`；丢弃括号、分号等辅助记号后得到 `abstract syntax tree`，常缩写为 `AST`。

**关键设计**：从 `concrete syntax tree` 到 `abstract syntax tree` 是一次信息压缩。综合报告口径：前者完整保留面向人类书写习惯的细节，后者只留下面向语义处理的结构本质——这正是 `AST` 成为后续阶段核心数据结构的原因。

**拆解**：

### 上下文无关文法
`context-free grammar` 的产生式形如「非终结符 → 一串符号」。左侧总是单个 `nonterminals`，这使它能描述嵌套结构，又比上下文相关文法容易分析。`grammar` 的歧义性会让同一记号流对应多棵树，需要改写消除。

### 产生式与终结符
`production` 定义合法组合，`terminals` 来自词法分析产出的 `lexical token`，`nonterminals` 是推导中的中间概念。分析器从起始符号出发，反复应用产生式，直到全部展开为终结符。

### 分析树与具体语法树
`parse tree` 又称 `concrete syntax tree`，完整保留推导细节，包括所有括号与分隔符。它忠实于书写形式，但含有大量对语义无用的节点。

### 抽象语法树
`abstract syntax tree` 丢掉辅助记号，只保留结构与运算符。综合报告口径：从分析树到抽象语法树的转换，本质上是一次面向后续处理的再表示；`AST` 的类型与节点形状，决定了语义分析和代码生成能拿到什么。

**今天怎么做**：写语法规则时先确定 `terminals` 与词法输出的对应关系，再设计 `production` 让 `AST` 节点直接对应语义动作。**延伸，非语料原文**：今天的解析器生成器能直接从 Grammar 生成 `parse tree`，也有免扫描解析把词法并入语法；语料只给出 `scannerless parsing` 这一概念名，不含工具实现。

<div class="chapend" markdown="1">

**容易误解的地方**：把 `parse tree` 与 `abstract syntax tree` 混为一谈。前者保留推导的全部细节，后者刻意丢掉对语义无关的括号和分号。另一个误解是 `context-free grammar` 能表达所有约束——类型是否匹配这类上下文相关约束，它表达不了，要留给第 6 章。

**记住这一句**：`context-free grammar` 用 `production` 生成 `parse tree`，压掉辅助记号才得到 `abstract syntax tree`；树才是后续阶段真正的数据结构。

</div>
