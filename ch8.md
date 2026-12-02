# 第8章 代码生成：目标代码与指令选择

**一句话**：`code generation` 把优化后的 `intermediate representation` 翻译成 `target code`，通过 `instruction selection` 与 `addressing modes` 落到具体 `machine code`。

**为什么需要它**：中端产出的 IR 与机器无关，最终却必须跑在某台具体 CPU 上。Wikipedia 的 code generation 词条指出，这一过程把中间语言翻译成输出语言，通常是系统原生机器语言；同时要决定哪些变量放寄存器、哪些放内存。综合报告口径：代码生成的难点不是逐条翻译，而是协调有限资源。

**核心结构**：`back end` 接收中端输出，先做 `Machine dependent optimizations`，例如把短的 `assembly language` 序列改写成更高效形式，再执行 `code generation`。其中 `instruction selection` 决定用哪条机器指令实现 IR 操作，`addressing modes` 决定操作数怎么寻址，`peephole optimizations` 在局部窗口里继续优化。`target machine` 是 LLVM 文档里描述目标架构的概念。

**关键设计**：综合报告口径：代码生成要同时协调寄存器、内存与流水线，使生成的代码既正确又高效。`instruction selection` 与后续的 `register allocation` 彼此影响——选了什么指令，就决定了哪些值需要同时存活。

**拆解**：

### 后端与目标机
`back end` 是与目标 CPU 架构相关的部分。它接收优化后的 `intermediate representation`，执行目标相关优化，再产出 `target code`。`target machine` 描述地址宽度、寄存器集合与指令集等架构信息。

### 指令选择
`instruction selection` 把 IR 操作映射成目标机指令。同一 IR 操作在不同架构上可能有多种实现，选择依据是指令数量、延迟与可用寻址方式。

### 寻址方式
`addressing modes` 规定操作数从哪里取——立即数、寄存器、内存或基址加偏移。好的选择能省掉额外的加载指令，直接影响代码质量。

### 窥孔优化与目标代码
`peephole optimizations` 在指令序列的小窗口里找固定模式并替换成更短或更快的形式。`code generation` 最终产出 `machine code` 或 `assembly language`，供汇编器与链接器继续处理。

**今天怎么做**：读后端代码时把 `instruction selection`、`addressing modes` 与 `register allocation` 放在一起看，三者共同决定代码质量。**延伸，非语料原文**：今天的自动向量化、指令融合与机器学习驱动的指令选择超出了语料范围；语料只讲 `instruction selection` 与 `peephole optimizations` 等基本手段。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `code generation` 是机械的逐条翻译。它充满资源决策：放寄存器还是内存、用哪条指令、哪种寻址方式。另一个误解是后端与中端能完全独立——`Machine dependent optimizations` 说明目标相关信息仍会渗透进来。

**记住这一句**：`instruction selection` 把 `IR` 变成 `machine code`，`addressing modes` 决定操作数从哪来；后端是在有限资源下做选择，不是照抄。

</div>
