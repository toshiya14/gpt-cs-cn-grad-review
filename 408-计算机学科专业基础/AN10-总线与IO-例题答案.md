# AN10｜总线与 I/O

[科目目录](index.md) · [正文](10-总线与IO.md) · [独立练习](EX10-总线与IO-例题.md)

## 练习 1｜2026 年第 22 题

**来源**：2026 年 408 第 22 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)（公开回忆整理版）；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=356)。

> 1. **答案**：题库所附参考答案：C
>
> 2. **解析**：
>
>    **易错点及程度**：★★★★☆ 把硬件响应和服务程序保存现场视为同一步。（本库估评）
>
>    **考查点及频率**：★★★★★ 中断响应与异常处理分工。2022、2023、2024、2025、2026 年（5/5；[五卷逐题分类](考频核对.md)，同年不重复）。
>
>    **来源原解析**：考点：中断响应。 保存断点必须在硬件交接控制权时完成，否则跳到处理程序后会丢失被打断位置。判优可用软件查询，开中断与保存通用寄存器可由处理程序完成。
>
>    **补充解析（本库编写）**：
>
>    - A（不选）：软件能开中断。
>    - B（不选）：可以软件判优。
>    - C（应选）：转入处理程序前必须保存返回位置。
>    - D（不选）：通用寄存器可由软件保存。

-----

## 练习 2｜2024 年第 20 题

**来源**：2024 年 408 第 20 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=325)。

> 1. **答案**：题库所附参考答案：B
>
> 2. **解析**：
>
>    **易错点及程度**：★★★★☆ 把事务平均值当理论峰值。（本库估评）
>
>    **考查点及频率**：★★★☆☆ 总线数据率与传输周期。2023、2024、2025 年（3/5；[五卷逐题分类](考频核对.md)，同年不重复）。
>
>    **来源原解析**：题库只列参考答案，未附逐题解析。
>
>    **补充解析（本库编写）**：
>
>    - A（不选）：这是计入命令等待的均值。
>    - B（应选）：420MHz乘每拍两次乘8字节为6.72GB/s。
>    - C（不选）：平均比特率当字节率。
>    - D（不选）：峰值比特率未除8。

-----

## 练习 3｜2025 年第 21 题

**来源**：2025 年 408 第 21 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=341)。

> 1. **答案**：题库所附参考答案：B
>
> 2. **解析**：
>
>    **易错点及程度**：★★★☆☆ 将所有输入设备视为同一速率。（本库估评）
>
>    **考查点及频率**：★★★★☆ DMA与CPU分工。2022、2023、2024、2025 年（4/5；[五卷逐题分类](考频核对.md)，同年不重复）。
>
>    **来源原解析**：题库只列参考答案，未附逐题解析。
>
>    **补充解析（本库编写）**：
>
>    - A（不选）：键盘慢且零散。
>    - B（应选）：网卡和固态盘适合批量传输。
>    - C（不选）：针式打印机较慢。
>    - D（不选）：缺网卡且含慢速设备。

-----

## 练习 4｜2026 年第 21 题

**来源**：2026 年 408 第 21 题，单项选择题，2 分。[anki-pipeline 408 卡包](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/CS408-Past-Exams-Full-Guide-20261109.apkg)（公开回忆整理版）；[合订本年份入口](https://github.com/CHNragdoll/anki-pipeline/releases/download/cs408-exams/all-cs408-solutions.pdf#page=356)。

> 1. **答案**：题库所附参考答案：D
>
> 2. **解析**：
>
>    **易错点及程度**：★★★☆☆ 误以为进入内核的入口指令本身也只能在内核执行。（本库估评）
>
>    **考查点及频率**：★★★☆☆ 特权与系统调用。2022、2023、2026 年（3/5；[五卷逐题分类](考频核对.md)，同年不重复）。
>
>    **来源原解析**：考点：特权指令。 用户程序必须能执行系统调用指令，以受控方式进入内核。I/O、关中断和中断返回涉及受保护的设备或处理器状态。
>
>    **补充解析（本库编写）**：
>
>    - A（不选）：直接设备访问受保护。
>    - B（不选）：更改中断允许状态受保护。
>    - C（不选）：中断返回恢复受保护状态。
>    - D（应选）：用户程序可发起受控陷入。

-----
