## 序：为什么读这本编译原理与解释器

一段程序从你敲下的字符，到机器上真正跑起来的动作，中间隔着一条很长的链。编译原理讲的正是这条链：字符怎样切成记号，记号怎样长成树，树怎样被检查含义，又怎样被压成中间表示、映射到机器指令；解释器讲的则是同一条链的另一种切法——把转换摊到运行时，边读边执行。

本书的语料全部来自网络一手材料：Wikipedia 官方词条的逐字原文、LLVM 官方文档、Crafting Interpreters 官方在线书章节，外加一份综合报告。一手原词（如 `compiler`、`interpreter`、`abstract syntax tree`、`register allocation`）逐字对照语料；凡涉及取舍、判断、归纳与学习建议，一律标明「综合报告口径」，以区别于一手陈述。

**分工**：这本书与《Python核心编程精读》《Go语言设计与实现精读》《C++对象模型精读》不同。那几本讲语言运行时与对象模型——调度、垃圾回收、多态与对象生命周期；这本讲编译前端到后端与解释器本身——一条源码怎样被系统地降级，又怎样在低级表示之上重建语义。

**明确不写**：不写具体语言的对象模型与运行时实现，不写构建系统与链接器的完整流程，不写并行编译的工程细节，不写算法题，不写与源码到执行主线无关的语言特性清单。这些内容要么语料里没有，要么属于另外几本书。

全书 12 章，外加一张全景链路图、12 章速查表、症状→章节对照、20 个自测问题，以及每章末的「容易误解的地方 → 记住这一句」。

## 一、链路速查（一张图看完主线）

从一段源码，到可执行或可解释执行，这条链是这样被切开的：

```text
  源码 source code
        │
        ▼
  [词法] lexical analysis -> lexeme / lexical token
        │
        ▼
  [语法] parsing -> context-free grammar -> AST
        │
        ▼
  [语义] semantic analysis -> type checking -> symbol table
        │
        ▼
  [中端] intermediate representation (IR) -> data-flow analysis
        │         dead-code elimination / constant propagation
        ▼
  [后端] instruction selection -> register allocation -> machine code
        │
        ├──> target code / assembly language   (编译路径)
        │
        ▼
  [解释] bytecode -> virtual machine -> call stack / stack frame
        │
        ▼
  [混合] hot -> just-in-time compilation -> machine code
```

记住这条线：前端负责「看懂源程序」，中端负责「与机器无关的变换」，后端负责「落到目标机」；解释器把前端的产出直接跑起来，即时编译再把热点路径补成机器码。卡在哪一段，就翻哪一段。

## 二、12 章速查表

| 章 | 主题 | 一句话 |
|---|---|---|
| 1 | 编译与解释的分工 | `compiler` 先翻译后执行，`interpreter` 边读边执行 |
| 2 | 词法分析 | `lexical analysis` 把字符流切成 `lexeme` 与 `lexical token` |
| 3 | 正则与有限自动机 | `regular expression` 描述规则，`finite-state automaton` 负责识别 |
| 4 | 语法分析：文法与 AST | `context-free grammar` 生成结构，`abstract syntax tree` 留下本质 |
| 5 | LL 与 LR | `LL parser` 自顶向下预测，`LR parser` 自底向上移进归约 |
| 6 | 语义分析 | `semantic analysis` 用 `symbol table` 完成 `type checking` 与 `binding` |
| 7 | 中间代码 | `intermediate representation` 让优化与机器解耦 |
| 8 | 代码生成 | `instruction selection` 把 `IR` 落到 `machine code` |
| 9 | 寄存器分配 | `graph coloring` 把虚拟寄存器映射到物理寄存器 |
| 10 | 解释器 | `bytecode` 由 `virtual machine` 执行，`call stack` 支撑调用 |
| 11 | JIT | `hot` 路径触发 `just-in-time compilation` |
| 12 | 完整链路复盘 | 从 `source code` 到执行，串起所有阶段 |

## 三、症状 → 章节（遇到问题翻哪章）

| 你遇到的情况 | 翻 |
|---|---|
| 分不清编译、解释、即时编译的边界 | 第 1、11 章 |
| 想知道 `keyword` 和 `identifier` 怎么被分开 | 第 2 章 |
| 不确定该用 DFA 还是 NFA 写词法规则 | 第 3 章 |
| `parse tree` 与 `abstract syntax tree` 傻傻分不清 | 第 4 章 |
| 手写递归下降遇到左递归就死循环 | 第 5 章 |
| 语法对了但类型不对，谁来处理 | 第 6 章 |
| 同一份优化要换目标平台复用 | 第 7 章 |
| 不知道指令是怎么从 `IR` 选出来的 | 第 8 章 |
| 变量太多、寄存器太少，谁来溢出 | 第 9 章 |
| 想搞懂 `bytecode` 和 `stack frame` 的关系 | 第 10 章 |
| 为什么短脚本未必得益于即时编译 | 第 11 章 |
| 想把整条链讲给别人听 | 第 12 章 |

## 四、20 个自测问题

1. `compiler` 与 `interpreter` 的根本差别是「是否分析源码」吗？
2. 三段式划分里，`front end`、`middle end`、`back end` 各自只关心什么？
3. `lexeme` 与 `lexical token` 是不是同一个东西？
4. 一个 `lexical token` 由哪两部分组成？
5. `regular expression` 与 `finite-state automaton` 为什么能一一对应？
6. `nondeterministic finite automaton` 怎样变成 `deterministic finite automaton`？
7. `state minimization` 解决的是什么问题？
8. `context-free grammar` 里的 `production`、`terminals`、`nonterminals` 各是什么？
9. `concrete syntax tree` 与 `abstract syntax tree` 的差别在哪？
10. `LL parser` 与 `LR parser` 分别对应哪种推导？
11. 为什么 `left recursion` 会卡住自顶向下分析？
12. `FIRST` 与 `FOLLOW` 集合用来构造什么？
13. `type checking` 与 `binding` 分别由谁承载信息？
14. 为什么说 `symbol table` 连接了源码名字与运行时存储？
15. `intermediate representation` 为什么同时要「接近源语言」和「接近机器」？
16. `static single assignment` 与 `three-address code` 各是什么形态？
17. `instruction selection` 与 `addressing modes` 在后端各管什么？
18. `interference graph` 上一条边意味着什么？
19. `call stack` 与 `stack frame` 如何支撑递归？
20. `hot` 路径的判定为什么决定即时编译是否划算？

## 五、一个提醒（看之前先知道的事）

这本书讲「源码到执行」这条链本身，不假设你在写某一门具体语言的运行时。如果你更关心堆上的对象怎么被回收、goroutine 怎么被调度，那应该去读那几本运行时与对象模型的书；这里只关心源码怎样被逐层降级，以及解释器怎样在低级表示上重建语义。

语料是 Wikipedia 官方词条、LLVM 官方文档、Crafting Interpreters 官方在线书的逐字原文，加一份综合报告。凡涉及取舍、判断与学习顺序的段落，正文都写明「综合报告口径」；行内代码标识符只取语料原词，不替一手材料补事实、不替它调和异体写法。

**延伸，非语料原文**：章序、全景链路图、速查表、症状索引、自测题与三张速查表都是编排者设定的叙事线索与整理方式，不是任何一手资料的目录分类；这些行不带行内技术标识符。