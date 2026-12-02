# 第2章 词法分析：字符流到 token

**一句话**：`lexical analysis` 把 `source code` 看成字符序列，按构词规则切成有意义的最小单位 `lexeme`，再包装成带类别的 `lexical token`。

**为什么需要它**：编译器面对的第一份输入是没有任何结构的字符流。要判断一个词是 `identifier` 还是 `keyword`、一个符号是 `operator` 还是 `separator`，必须先把字符切分并归类。Wikipedia 的 lexical analysis 词条指出，这一步把字符序列变成记号序列，供后续 `parsing` 使用；没有它，语法分析就得在同一层同时处理字符与结构。

**核心结构**：词素（`lexeme`）是字符流中被识别出的最小单位；记号（`lexical token`）是它的带类别表示，通常由 `token name` 与可选的 `token value` 组成。常见类别包括 `identifier`、`keyword`、`separator`、`operator`、`literal` 与 `comment`。`lexical analyzer` 既可以手工编写，也可以由生成器根据规则自动产出。

**关键设计**：词法分析常分两步——`scanning` 把输入切成词素并赋予类别，`lexing` 中的求值步骤把词素转成加工后的值。综合报告口径：这一阶段丢弃空白与 `comment` 等无关信息，却保留字符在源文件中的位置，以便后续阶段报出准确错误位置——「丢什么、留什么」在这里第一次显形。

**拆解**：

### 词素与记号
`lexeme` 是原文里的一段字符，`lexical token` 是对它的抽象。同一个 `lexeme` 在不同上下文可能归到不同类别，类别由 `token name` 承载；`token value` 则保存字面值或指向符号表的引用。区分二者是读懂词法输出的第一步。

### 记号名与记号值
`token name` 回答「这是什么」，`token value` 回答「它具体是什么」。对 `keyword` 而言值常可省略，对 `literal` 而言值就是字面内容。Wikipedia 的词条把这种二分作为记号的标准结构。

### 扫描与求值
`tokenization` 先按规则切分，再把词素转成值。两步分开的好处是：切分规则可以用统一的机器模型描述，求值则可以按类别定制——这正是第 3 章自动机模型能发挥作用的前提。

### 丢弃与保留
空白和 `comment` 被丢掉，位置信息被保留。综合报告口径：这是编译链上第一次信息压缩——去掉对人类排版有意义、对语义无贡献的部分，同时为报错保留定位能力。

**今天怎么做**：写词法器时先列清 `keyword` 与 `identifier` 的边界规则，再决定 `literal` 要不要带 `token value`。**延伸，非语料原文**：今天的词法器常由生成器从正则规则自动产出，也有把词法并入语法的免扫描方案；语料中只提到 `lexical analyzer` 与 `scannerless parsing` 两个概念名，不含这些工具的具体用法。

<div class="chapend" markdown="1">

**容易误解的地方**：有人把 `lexeme` 和 `lexical token` 当成同义词。前者是源文本片段，后者是带类别的抽象；一段字符要经 `tokenization` 才成为记号。另一个坑是以为 `comment` 完全消失——它通常被丢弃，但位置信息要留下来给错误报告用。

**记住这一句**：词法分析做两件事——把字符切成 `lexeme`，再给它贴上 `token name` 和 `token value`；丢掉空白与注释，留下位置。

</div>
