# 期末复习手册

先花 10 分钟做一道题，再决定今天复习哪一页。

[自测题集](practice.md)收录 9 道原创练习，另有按单门课安排的 7 天复习计划和一张可以反复复制的错题记录表。只用纸笔就能开始。学期末想估算成绩时，文末有一份从学分算到目标分数的完整示例。

| 现在想做什么 | 从哪里开始 |
| --- | --- |
| 先找本校的课 | [按学校找期末资料](#按学校找期末资料) |
| 试一下自己还记得多少 | [按知识点选一道自测题](practice.md) |
| 给未来一周排任务 | [复制复习清单](checklist.md) |
| 算清最后一门课的目标 | [GPA 与加权平均分示例](#成绩怎么算) |

## 线代消元时漏掉了哪一种情况？

**原创例题**　方程组 `x + 2y = 3`、`2x + ay = 7` 在什么条件下无解？把第二式右侧的 7 改成 6，结论会变吗？

<details>
<summary>展开推导，看看能不能直接除以 a − 4</summary>

用第二式减去第一式的 2 倍，得到 `(a − 4)y = 1`。如果 a = 4，左边为 0，方程矛盾，所以无解。其余情况下可以先解出 y，再求 x，解唯一。

把 7 改成 6 后，消元得到 `(a − 4)y = 0`。当 a = 4 时，两式只剩一个独立约束，解有无穷多组，可写为 `(3 − 2t, t)`，其中 t 为任意实数。当 a ≠ 4 时，唯一解是 `(3, 0)`。

**检查动作**　看到含参数的系数，先把它等于零的情况代回，看看等号两边是否相等。

</details>

再试一道[西安交通大学线性代数导读里的自编练习](https://by.baoyanyun.com/finals/s/xjtu/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0/?utm_source=github&utm_campaign=course_guide_01)，看看能否独立找出需要单独讨论的参数值。

[按学校选课，查看 9 个导读和自测方法](skills/finals-study-guide/SKILL.md) · 可直接阅读，也可把 `skills/finals-study-guide` 文件夹交给支持技能的助手，试着问“西电信号与系统明天考，想练离散卷积，今天先做哪道题？”

## 先做一次 10 分钟诊断

1. **前 1 分钟**，从自测题里选一个在本学期范围内的知识点。只看题面，合上讲义。
2. **接下来 6 分钟**，写下已知条件、要用的关系式和计算过程。卡住时圈出第一处写不下去的地方。
3. **最后 3 分钟**，展开解析，在自己的解答中找到第一处分歧。只给这一处写一句纠正动作，再约好复测时间。

例如，做完上面的线代例题，可以在错题表里写下「明天把第一式右侧改成 4，重新判断 a = 4 时有没有解」。

## 一门课的 7 天计划

每天按约 45 分钟设计。先对照本学期课程范围，选一章最容易失分的内容。自测题覆盖多个学科，做与本门课相关的题即可。需要补充练习时，优先用课堂例题、作业和自己有权使用的试卷。

| 天数 | 怎么安排 | 当天留下什么 |
| --- | --- | --- |
| 第 1 天 | 10 分钟核对大纲，15 分钟闭卷试做，20 分钟对照解答 | 一页考试范围，标出最先卡住的两处 |
| 第 2 天 | 10 分钟默写定义，20 分钟回看对应例题，15 分钟合上书重写 | 每个易错点各写一条适用条件 |
| 第 3 天 | 拿两道同类题各做 15 分钟，剩下 15 分钟比较解法 | 圈出决定选用哪种方法的题目条件 |
| 第 4 天 | 不看答案重做第 1 天的题，再换一道同知识点的作业题 | 两次用时和第一处分歧的对照记录 |
| 第 5 天 | 从两章各选一道题，打乱顺序限时做 30 分钟，留 15 分钟检查 | 一张自己的检查顺序表，如条件、符号、单位、结论 |
| 第 6 天 | 选一份范围相符的材料，截取能在 35 分钟内完成的部分，留 10 分钟判卷 | 一份标出超时题和漏答题的答卷 |
| 第 7 天 | 20 分钟闭卷复测，15 分钟复盘，10 分钟核对考试安排 | 一页考前速查表和仍需请教的问题 |

**只剩两晚时**，第一晚完成诊断，针对第一处错误重做一道课堂例题。第二晚先闭卷复测，再限时做一组混合题。最后核实考场、时间和允许携带的物品。

先核对学期、教材版次和考试范围。可以在[期末资料目录](https://by.baoyanyun.com/finals/?utm_source=github&utm_campaign=study_guide_01)按学校和课程找复习清单。课程导读可以直接阅读，登录后可勾选复习任务。

## 成绩怎么算

以下是为演算设计的假设数据，不对应任何学生或高校的实际成绩与规定。假设三门课全部计入，按学分加权，90 分及以上记 4.0，85 至 89 分记 3.7，80 至 84 分记 3.3。这里只列出例子用到的整数分档。

| 课程 | 学分 | 百分成绩 | 单科绩点 | 学分 × 成绩 | 学分 × 绩点 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 甲 | 4 | 88 | 3.7 | 352 | 14.8 |
| 乙 | 3 | 82 | 3.3 | 246 | 9.9 |
| 丙 | 2 | 93 | 4.0 | 186 | 8.0 |
| 合计 | 9 | | | 784 | 32.7 |

- **加权平均分**为 784 ÷ 9，约为 **87.11 分**。
- **平均绩点**为 32.7 ÷ 9，约为 **3.63**。先把每门课换成绩点，再分别乘学分。直接把 87.11 分换成绩点会得到另一个结果。

### 还剩一门 3 学分的课

想让最终加权平均分达到 88 分，最后一门课至少需要多少分？

总学分会变成 12。目标加权总分为 88 × 12 = 1,056，已有 784，还差 272。最后一门课至少要考 272 ÷ 3 ≈ 90.67 分。如果只记录整数成绩，目标就是 **91 分**。

如果目标换成平均绩点 3.70，最后一门需要的绩点为 (3.70 × 12 − 32.7) ÷ 3 = 3.90。按示例分档，下一档可取得的绩点为 4.0，所以 **90 分**就够了。此时平均绩点为 (32.7 + 3 × 4.0) ÷ 12 = 3.725，加权平均分却只有约 87.83 分。

这两个目标相差 1 分。安排复习前，先确认考核看的是哪一个指标。代入自己的成绩时，核对计入课程、重修处理、分档边界和舍入规则。若要多试几种剩余学分组合，可用[学分绩计算器](https://by.baoyanyun.com/gpa/?utm_source=github&utm_campaign=study_guide_01)交叉检查。

## 考完一门课，怎样把作业变成面试素材？

挑一份你亲手改过两版的课程作业。先遮住分数和评语，给两版各写一句话，说明自己改了什么、为什么改。再找一张图、一行计算或者一组测试结果，看看它能不能支撑这个解释。

以程序设计课为例，第一版逐个查找重复项，第二版改用集合。面试时可以先演示输入 `[2, 2, 1]` 的处理结果。接着请同学追问“如果输出要保留原来的顺序呢？”这时要讲清楚集合负责判重，输出顺序由遍历原列表的顺序决定。最后再试一个空列表，说明如何处理边界。

| 准备阶段 | 当天能完成的一件事 |
| --- | --- |
| 整理申请材料 | 打开[申请材料清单](https://by.baoyanyun.com/preparation/checklist/?utm_source=github&utm_campaign=prep_check_01)，核对这项成果要附哪一份证明 |
| 练习自我介绍 | 对照[自我介绍提纲](https://by.baoyanyun.com/preparation/self-introduction/?utm_source=github&utm_campaign=prep_intro_01)，把这次修改讲成一段 30 秒的经历 |
| 模拟追问 | 用[面试问题与复盘](https://by.baoyanyun.com/preparation/interview-questions/?utm_source=github&utm_campaign=prep_interview_01)记录一个答不好的问题，第二天重答 |
| 跟进截止日期 | 将网申、推荐信和复试时间分别记到[申请日历](https://by.baoyanyun.com/applications/?utm_source=github&utm_campaign=prep_calendar_01)里 |

## 按学校找期末资料

**先核对课程，再确定复习任务。** 例如，长安大学的「液压传动」和「液压与气压传动」分列在两个目录中。先对照培养方案中的课程代码和教材目录，再选与本学期范围相符的练习。

| 学校目录 | 课程数 | 可查课程举例 |
| --- | ---: | --- |
| [长安大学](https://by.baoyanyun.com/finals/s/chd/?utm_source=github&utm_campaign=school_index_01) | 146 | 工程热力学、线性代数、高等数学 |
| [西安交通大学](https://by.baoyanyun.com/finals/s/xjtu/?utm_source=github&utm_campaign=school_index_01) | 127 | 高等数学、线性代数、大学物理 |
| [西安电子科技大学](https://by.baoyanyun.com/finals/s/xdu/?utm_source=github&utm_campaign=school_index_01) | 67 | Python语言、通信原理、信号与系统 |
| [安徽大学](https://by.baoyanyun.com/finals/s/ahu/?utm_source=github&utm_campaign=school_index_01) | 12 | 高等数学 A（一）、大学物理 A（上）、线性代数 A |
| [复旦大学](https://by.baoyanyun.com/finals/s/fdu/?utm_source=github&utm_campaign=school_index_01) | 6 | 高等数学 A（下）、高等数学 C（下）、高等数学 A（上） |
| [电子科技大学](https://by.baoyanyun.com/finals/s/uestc/?utm_source=github&utm_campaign=school_index_01) | 8 | 半导体物理 A、信号与系统、信息论与编码 |
| [浙江大学](https://by.baoyanyun.com/finals/s/zju/?utm_source=github&utm_campaign=school_index_01) | 3 | C 程序设计专题、程序设计基础、计算机组成与设计 |
| [西北工业大学](https://by.baoyanyun.com/finals/s/npu/?utm_source=github&utm_campaign=school_index_01) | 6 | 离散数学、组合数学（研究生）、计算机网络原理 |
| [华中科技大学](https://by.baoyanyun.com/finals/s/hust/?utm_source=github&utm_campaign=school_index_01) | 3 | 编译原理、微积分（一）上、微积分（一）下 |
| [西安邮电大学](https://by.baoyanyun.com/finals/s/xupt/?utm_source=github&utm_campaign=school_index_01) | 4 | 概率论与数理统计 B、计算机组成与设计、数字电路与逻辑设计 D |
| [华东师范大学](https://by.baoyanyun.com/finals/s/ecnu/?utm_source=github&utm_campaign=school_index_01) | 4 | 高等数学 A（下）、高等数学 B、高等数学 C（二） |
| [长春大学](https://by.baoyanyun.com/finals/s/ccu/?utm_source=github&utm_campaign=school_index_01) | 3 | 交通工程概论、交通规划、交通运输行政管理 |
| [苏州科技大学](https://by.baoyanyun.com/finals/s/sust/?utm_source=github&utm_campaign=school_index_01) | 2 | 普通物理（一）上、普通物理（二）下 |
| [西安科技大学](https://by.baoyanyun.com/finals/s/xust/?utm_source=github&utm_campaign=school_index_01) | 2 | 人工智能导论、人工智能概论 |
| [长江大学](https://by.baoyanyun.com/finals/s/yangtze/?utm_source=github&utm_campaign=school_index_01) | 2 | 知识产权法、经济法 |
| [北京邮电大学](https://by.baoyanyun.com/finals/s/bupt/?utm_source=github&utm_campaign=school_index_01) | 1 | 离散数学 |
| [西南大学](https://by.baoyanyun.com/finals/s/swu/?utm_source=github&utm_campaign=school_index_01) | 1 | 弹性力学 |
| [西南交通大学](https://by.baoyanyun.com/finals/s/swjtu/?utm_source=github&utm_campaign=school_index_01) | 1 | Java程序设计 |

2026 年 12 月 26 日核对，共 18 所学校、398 个校内课程目录。同名课程在不同学校分别计数，学校名称仅用于检索。课程数按复习清单统计。

## 关于这份资料

由**保研云导航站点团队**维护。自测题按站内课程目录整理，学校名称用于说明条目归属。题目由团队编写，与所列高校无官方隶属或授权关系，不作为历年真题或考试范围承诺。

若发现计算或表述问题，欢迎在仓库的 Issues 中写明题号、有疑问的步骤和建议改法。请勿附带学号、完整成绩单或未获授权的试卷。手册和导读中的站内链接包含来源和活动标识，用于统计这份手册的访问情况。
