# EX09｜408 独立练习

[科目目录](index.md) · [正文](09-指令系统与CPU.md) · [答案与解析](AN09-指令系统与CPU-例题答案.md)

## 练习 1｜2026 年第 43 题

**来源**：2026 年 408 第 43 题，综合应用题，10 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)（公开回忆整理版）；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=356)。

43．某 16 位计算机 C 按字节编址，通用寄存器 R0～R15 的编号为 0～15，存储器地址为 16 位，采用定长指令字，指令格式有 R、I 和 M 型，如下所示。

![2026 年第 43 题图 1](assets/408-2026-43-q1.svg)

其中，op1 为 0001、0010 分别表示加、左移指令，op2 为 0100 表示加立即数指令，op3 为 1110、1111 分别表示取数、存数指令，R[r] 表示寄存器 r 中的内容，num 为移位位数，M[addr] 表示存储器地址 addr 中的内容。请回答下列问题。

（1）主存单元和通用寄存器的宽度各是多少位？（2 分）

（2）op1 和 op2 的编码是否可以相同？op2 和 op3 的编码是否可以相同？（2 分）

（3）若 R[2] = ABCDH，R[9] = F001H，则指令 0000 0010 1001 0001 执行后，R2 和 R9 中内容分别是多少（用十六进制表示）？（2 分）

（4）若变量 x、y 均为 16 位带符号整数，在存储器中依次从低地址向高地址连续存放，x 的地址在 R15 中，实现“`y = 16 * x - 5;`”的 4 条指令 I1～I4 如题 43 表所示，写出①～④处的内容。（4 分）

题 43 表

![2026 年第 43 题图 2](assets/408-2026-43-q2.svg)

-----

## 练习 2｜2026 年第 44 题

**来源**：2026 年 408 第 44 题，综合应用题，13 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)（公开回忆整理版）；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=356)。

44．假定题 43 中计算机 C 的部分数据通路如题 44 图所示。

![2026 年第 44 题图 1](assets/408-2026-44-q1.svg)

图中带箭头虚线表示控制信号，IR.rt、IR.rs 分别表示 IR 中的 rt、rs 字段，IR<sub>11∼ 0</sub> 为 IR 中低 12 位。要求取指令周期内完成 PC 增量操作。请回答下列问题。

（1）题 44 图中①和②是同一类部件，其名称是什么？（1 分）

（2）已知 I 型指令中 imm8 可以是带符号整数或无符号整数，M 型指令中 offset 是带符号整数，控制信号 ExtOp 至少有几位？为什么？（2 分）

（3）取指周期中，MARsrc、ALUAsrc、ALUBsrc、RegWr 的取值各是什么？（4 分）

（4）左移指令执行周期中，ALUBsrc、RegWsrc、RegDst、RegWr 的取值各是什么？ExtOp 是否可以与 M 型指令的 ExtOp 取值相同？为什么？（6 分）

-----

## 练习 3｜2022 年第 19 题

**来源**：2022 年 408 第 19 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=285)。

19．设计某指令系统时，假设采用16 位定长指令字格式，操作码使用扩展编码方式，地址码为6 位，包含零地址、一地址和二地址3 种格式的指令。若二地址指令有12 条，一地址指令有254 条，则零地址指令的条数最多为\_\_\_\_\_\_。

- A. 0
- B. 2
- C. 64
- D. 128

-----

## 练习 4｜2024 年第 13 题

**来源**：2024 年 408 第 13 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=325)。

13．通常情况下，将汇编语言程序中实现特定功能的指令序列定义成一条伪指令（pseudoinstruction）。 下列选项中，CPU 能理解并直接执行的是\_\_\_\_\_\_。 I. 伪指令 II. 微指令 III. 机器指令 IV. 汇编指令

- A. 仅I 和IV
- B. 仅II 和III
- C. 仅III 和IV
- D. 仅I、II 和IV

-----

## 练习 5｜2025 年第 16 题

**来源**：2025 年 408 第 16 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=341)。

16．下列选项中，由指令集体系结构（ISA）规定的是\_\_\_\_\_\_。

- A. 是否采用阵列乘法器
- B. 是否采用定长指令字格式
- C. 是否采用微程序控制器
- D. 是否采用单总线数据通路

-----

## 练习 6｜2023 年第 17 题

**来源**：2023 年 408 第 17 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=305)。

17．某运算类型指令中有一个地址码为通用寄存器编号，对应通用寄存器中存放的是操作数或操作数的地址，CPU 区分两者的依据是\_\_\_\_\_\_。

- A. 操作数的寻址方式
- B. 操作数的编码方式
- C. 通用寄存器的编号
- D. 通用寄存器的内容

-----

## 练习 7｜2026 年第 16 题

**来源**：2026 年 408 第 16 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)（公开回忆整理版）；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=356)。

16．对于下列选项中给出的相关内容，不是由指令集体系结构规定的是

- A.  指令集中是否包含输入和输出指令
- B.  采用向量中断还是非向量中断方式
- C.  采用段式还是页式虚拟存储管理方式
- D.  指令流水线是否采用超级流水线技术

-----

## 练习 8｜2024 年第 19 题

**来源**：2024 年 408 第 19 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=325)。

19．对于采用“取指、译码/取数、执行、访存、写回”5 段流水线的RISC 数据通路，下列关于指令流水线数据冒险处理的叙述中，错误的是\_\_\_\_\_\_。

- A. 相邻两条指令中的操作数相关可能引起数据冒险
- B. 在数据相关的指令间插入“气泡”能避免数据冒险
- C. 所有数据冒险都可以通过加入转发（旁路）电路解决
- D. 所有数据冒险都能通过调整指令顺序和插入 nop 指令解决

-----

## 练习 9｜2025 年第 19 题

**来源**：2025 年 408 第 19 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=341)。

19．下列关于CPU 中的数据通路和控制器的叙述中，错误的是：

- A. 通用寄存器组中应该包含程序计数器
- B. 控制器中一定包含指令操作码的译码电路
- C. 单周期CPU 中的控制器比多周期CPU 中的更简单
- D. 流水线CPU 需解决数据相关和控制相关等冒险问题

-----
