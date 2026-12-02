# 第1章 编译与解释的分工：与语言运行时类书区分

**一句话**：`compiler` 把源程序整体翻译成 `target language` 后再执行，`interpreter` 不预先转成 `machine code` 而是在运行时按步执行，两者是同一条转换链上切割点不同的结果。

**为什么需要它**：程序员写下的 `source code` 本质上是一串字符，要让这串字符产生行为，必须在「什么时候做转换」上做出选择。Wikipedia 的 compiler 词条把编译器定义为把一种语言写成的程序翻译成另一种语言的软件，通常落到 `assembly language`、`object code` 或 `machine code`；同词条的对比一节则指出，`interpreter` 执行代码而不把它转成 `machine code`，因此有的解释器直接执行 `source code`，有的执行 `bytecode` 这类中间形式。

**核心结构**：经典三段式把编译划成 `front end`、`middle end`、`back end`。compiler 词条列出的典型阶段依次是 `preprocessing`、`lexical analysis`、`parsing`、`semantic analysis`、转换到 `intermediate representation`、代码优化与机器相关的 `code generation`。综合报告口径：这种划分的价值在于接口固化——前端只关心源语言，后端只关心目标架构，中端在两者之间复用优化成果，`LLVM` 的广泛使用正得益于这一设计。

**关键设计**：把转换工作前置还是摊薄，决定了启动开销与运行速度的分布。`compiler` 一次性付出转换成本，产出可脱离编译器运行的 `target code`；`interpreter` 把分析摊到每次运行，换来灵活与快速启动。`LLVM IR` 与 `bytecode` 都是这种分工下的产物。Wikipedia 还提到 `cross-compiler` 为不同 CPU 或操作系统产出代码，`bootstrap compiler` 常作为临时编译器去编译更完善的编译器。

**拆解**：

### 先翻译后执行
编译器接收全部 `source code`，经过一串阶段后产出 `target code` 或 `machine code`。产物可以脱离编译器独立运行，转换成本只付一次。代价是启动前必须完成整条链，且错误信息集中暴露在编译期。

### 边读边执行
解释器在运行时读取源码或其中间形式，按语义逐步执行。它并不省略分析——词法、语法与语义处理仍在，只是被推迟并与执行交错。Wikipedia 指出，字节码中间形式的速度通常介于纯解释与原生码之间。

### 三段式的接口
`front end` 产出 `intermediate representation`，`middle end` 在其上做与机器无关的优化，`back end` 再映射成目标指令。综合报告口径：接口固化让同一份中端成果能被不同语言和不同平台复用，这是理解现代编译器的钥匙。

### 混合与分工
`just-in-time compilation` 在运行时把热点编译为 `machine code`，用一次性启动开销换后续加速。综合报告口径：与运行时类书的分工——这里讨论的是源码怎样被降级，不是对象在堆上怎样活、协程怎样调度。

**今天怎么做**：读源码时先判断你面对的是哪一层：产出 `LLVM IR` 的是前端与中端，产出 `machine code` 的是后端，直接在 `bytecode` 上跑的是解释器。**延伸，非语料原文**：今天的云构建缓存、单二进制分发与一键交叉编译工具链都是在这条接口之上做的工程封装，语料里没有这些具体做法。

<div class="chapend" markdown="1">

**容易误解的地方**：最常见的误解是「编译一定比解释快」。Wikipedia 的说法更谨慎：`compiler` 产出的原生码通常更快，但 `just-in-time compilation` 能以一次性启动成本接近原生速度；短命脚本未必划算。另一个误解是「解释不做分析」——解释器内部仍做词法、语法与语义处理。

**记住这一句**：编译与解释不是对立，而是同一条转换链上切割点不同——前置转换叫编译，摊到运行时叫解释，混合两者叫即时编译。

</div>
