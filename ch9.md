# 第9章 寄存器分配：资源怎么分

**一句话**：`register allocation` 把程序中的虚拟寄存器映射到数量有限的物理寄存器，需求超过供给时把部分值 `spilling` 到内存。

**为什么需要它**：目标机寄存器数量有限，而 IR 里的临时值可能很多。Wikipedia 的 register allocation 词条指出，当需求超过供给时必须把一些值放到内存。综合报告口径：寄存器分配是 NP 难问题，实践中依赖启发式算法，这也是不同编译器生成代码质量差异显著的根源之一。

**核心结构**：`graph coloring` 是经典方法：为每个虚拟寄存器构造 `interference graph`，两个变量生存期重叠就连一条干扰边，然后用图着色分配颜色，每种颜色对应一个物理寄存器；若无法用现有颜色着色，就选节点 `spilling` 并重构。`copy coalescing` 合并复制指令，`instruction scheduling` 重排指令，`delay slots` 是需要填充的延迟槽。

**关键设计**：综合报告口径：`interference graph` 上一条边意味着两个值同时活跃，不能共用同一寄存器。图着色把「分配」变成「染色」，让成熟的图算法可被借用；溢出则是在资源不足时的退让。

**拆解**：

### 虚拟寄存器与物理寄存器
IR 里的临时值先放在无限的虚拟寄存器里，后端再映射到有限的物理寄存器。`register allocation` 就是在做这个映射，目标是把尽可能多的热点值留在寄存器中。

### 干扰图
`interference graph` 的每个节点代表一个虚拟寄存器，生存期重叠的两个节点之间连边。综合报告口径：这张图把「什么时候两个值不能共用一个寄存器」变成了可计算的图问题。

### 图着色与溢出
`graph coloring` 为节点分配颜色，颜色数等于可用物理寄存器数。着色失败时选择节点 `spilling` 到内存，再重新构造图并重试。溢出不是失败，而是资源不足时的正常策略。

### 复制合并与指令调度
`copy coalescing` 把复制指令两端合并成一个节点，省掉搬运；`instruction scheduling` 重排指令让并行单元保持忙碌，并填充 `delay slots`。综合报告口径：调度会改变生存期，从而影响干扰图——两个阶段的耦合要求反复迭代。

**今天怎么做**：分析性能问题时先看 `spilling` 是否频繁，再看 `copy coalescing` 是否省掉多余搬运。**延伸，非语料原文**：语料没有线性扫描分配的具体算法名；它只给出 `graph coloring`、`interference graph`、`spilling`、`copy coalescing` 等概念，本文不展开现代分配器实现。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `spilling` 代表分配失败。它是在供给不足时的正常退让，关键是把溢出频率降到可接受。另一个误解是 `register allocation` 与 `instruction scheduling` 互不影响——后者会改变生存期，进而改变 `interference graph`。

**记住这一句**：`register allocation` 用 `graph coloring` 给 `interference graph` 染色，颜色就是物理寄存器；不够用时 `spilling` 到内存，再用 `copy coalescing` 省搬运。

</div>
