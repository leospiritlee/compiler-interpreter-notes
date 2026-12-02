# 第6章 语义分析：类型、作用域与符号表

**一句话**：`semantic analysis` 在 `abstract syntax tree` 上附加含义，用 `symbol table` 完成 `type checking`、`binding` 与 `scope` 管理，让「语法正确」变成「语义正确」。

**为什么需要它**：一棵语法正确的树仍可能毫无意义：变量未声明、类型不匹配、函数引用找不到定义。Wikipedia 的 semantic analysis 词条指出，这一阶段在语法树上附加语义信息，完成类型检查、对象绑定与确定赋值检查。综合报告口径：语法正确只说明形式合法，语义分析才让程序「有意义」。

**核心结构**：`type checking` 发现类型错误，`object binding` 把变量与函数引用关联到定义，`semantic checks` 覆盖更多上下文相关约束。这些信息都挂在 `symbol table` 上——它把每个符号映射到位置、类型与 `scope` 等信息。`attribute grammar` 是自动化部分语义分析的手段。

**关键设计**：`symbol table` 是贯穿编译全过程的数据结构。综合报告口径：前端用它完成绑定与 `type checking`，后端又用它决定变量的存储分配；它是连接源码名字与运行时存储的桥梁。语义分析逻辑上位于 `parsing` 之后、`code generation` 之前，但实现中常与前面阶段合并成一趟扫描。

**拆解**：

### 类型检查
`type checking` 依据操作数的类型判断表达式是否合法。它处理的是上下文相关约束，而 `context-free grammar` 无法表达这类约束——这正是语义分析难以被文法自动生成的原因。

### 作用域与绑定
`scope` 规定名字在何处可见，`binding` 把每次引用关联到正确的定义。综合报告口径：同一名字在不同作用域可指向不同对象，`symbol table` 必须按作用域分层维护，才能正确解析引用。

### 符号表
`symbol table` 保存符号到类型、位置与作用域的映射。它既服务前端的语义检查，也服务后端的存储分配，因此是跨越整条链的核心数据结构。

### 属性文法
`attribute grammar` 给文法符号附加属性与计算规则，把一部分语义信息沿 `AST` 传播。综合报告口径：它能自动化部分语义分析，但上下文相关约束的复杂性使多数编译器仍选择手写语义分析器。

**今天怎么做**：审代码时把 `type checking` 与 `binding` 分开想：前者查类型是否相配，后者查名字指向谁。**延伸，非语料原文**：今天 IDE 的即时诊断、跨文件索引与语言服务器把这些检查做成了增量、后台运行的服务；语料只讲 `semantic analysis` 的阶段职责，不涉及这些工程形态。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `semantic analysis` 只是「查类型」。它还包含 `binding`、`scope` 与确定赋值检查。另一个误区是把它当成一次独立扫描——实现上常与词法、语法合并，但逻辑职责独立。

**记住这一句**：`semantic analysis` 用 `symbol table` 把名字绑到定义、用 `type checking` 把类型查清；语法树由此变成有含义的树。

</div>
