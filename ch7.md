# 第7章 中间代码：IR 为何存在

**一句话**：`intermediate representation` 是源程序的一种较低层表示，既要接近源语言以保留语义结构，又要接近机器以便后续映射，它让优化与具体 CPU 架构解耦。

**为什么需要它**：如果前端直接生成目标机指令，每种语言配每种平台就要写一整套后端。Wikipedia 的 intermediate representation 词条指出，IR 是源程序在编译过程中形成的中间形式；常见形态包括 `three-address code`、四元式、`static single assignment` 与树形表示。综合报告口径：引入这一层，本质是给「理解源语言」和「适配目标机」之间加一道可复用的接口。

**核心结构**：`LLVM IR` 是工业界广泛使用的中间表示，具有强类型、基于 `static single assignment`、支持三地址风格指令等特点。中端在 IR 上构造 `control-flow graph`、`call graph`，执行 `data-flow analysis`，再做 `dead-code elimination`、`constant propagation`、`loop transformation` 与 `inline expansion` 等优化。`basic block` 是这些分析的基本单位。

**关键设计**：优化作用域可以是一个 `basic block`、一个过程乃至整个程序。综合报告口径：作用域越大，优化机会越多，但编译时间与内存开销也越大——这是编译实践里永恒的权衡。准确的程序分析是任何优化的前提，一个保守假设往往比激进却不准确的结论更有价值。

**拆解**：

### 为什么需要中间表示
`intermediate representation` 同时满足两个相反要求：保留足够多的源语言语义，又足够接近机器便于映射。它不是最终代码，而是让前端与后端各司其职的公共货币。

### 三地址码与 SSA
`three-address code` 把运算写成「结果 = 操作数 运算符 操作数」的线性形式；`static single assignment` 让每个变量只被赋值一次，使数据流更显式。`LLVM IR` 把二者结合起来，成为强类型的 SSA 形式。

### 控制流图与数据流分析
`control-flow graph` 把程序划成 `basic block` 并连成图，`data-flow analysis` 在图上收集信息，`call graph` 则描述过程间调用关系。综合报告口径：这些分析结果决定后续优化是否安全——没有可靠分析，优化就无从谈起。

### LLVM IR 与分层复用
`LLVM` 把优化组织成可复用的分析与变换 pass，`LLVM IR` 因此能在不同源语言与目标平台间共享。综合报告口径：这正是中间表示这一抽象层的工程价值——中端的成果不再随平台重复实现。

**今天怎么做**：设计体系时先问「哪些优化与机器无关」，把它们放在 `intermediate representation` 层，用 `control-flow graph` 与 `data-flow analysis` 支撑。**延伸，非语料原文**：今天的多层中间表示体系在语料里没有对应词，本文不展开；语料只给出 `LLVM IR`、`three-address code`、`static single assignment` 等形态。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 IR 就是机器码。它是源程序的较低层表示，还要经过 `instruction selection` 与寄存器分配才成为 `machine code`。另一个误解是 `static single assignment` 等于 `three-address code`——前者讲赋值次数，后者讲指令形状，是两个维度。

**记住这一句**：`intermediate representation` 让优化与机器解耦；`LLVM IR` 用 `static single assignment` 和三地址风格把这种解耦做成了工业接口。

</div>
