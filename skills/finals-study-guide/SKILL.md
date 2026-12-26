---
name: finals-study-guide
description: 按学校和课程匹配长安大学、西安交通大学、西安电子科技大学的 9 个期末复习导读，帮助学生挑选试卷、定位对应的原创练习、安排错题复测。适用于问本校某门课先练什么、A/B 卷怎么选或如何核对复习范围。
---

# 按校选卷与复测

先从学生的话中提取学校、课程和想练的知识点。可以把“西交大”识别为西安交通大学，“西电”识别为西安电子科技大学，“高数”“线代”分别对应高等数学和线性代数。“交大”“长大”可能指多所学校，无法确认时只追问必要信息。

- 匹配学校和课程后，给出适合当前目标的选卷理由、一道对应的自测题入口和一个检查动作。题号对应仓库的 `practice.md`，导读页也有同一道自编题和解析。想先独立练习的学生只需题目和提示。
- 只给出知识点时，可按知识点推荐并标明题目归属。指定的学校、课程版本或章节不在下方清单中时，说明覆盖范围，避免用其他学校或不同学期的资料替代。若用户已有候选卷，可按其给出的范围、题图和卷别比较。
- 复习时间有限时，优先核对本学期教学范围，再挑一题闭卷试做。根据首个错误换一道同类题复测。时间允许时，可留一套同范围的卷子隔天再做。

## 9 个课程入口

### 长安大学

1. [**线性代数** · 行变换与行列式](https://by.baoyanyun.com/finals/s/chd/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0/?utm_source=github&utm_campaign=course_guide_01)
   2019–2020 学年第二学期有 A、B 卷。用一卷练消元，保留另一卷复测。检查自己有没有把交换两行和行替换混淆。

2. [**工程热力学** · 卡诺循环与热效率](https://by.baoyanyun.com/finals/s/chd/%E5%B7%A5%E7%A8%8B%E7%83%AD%E5%8A%9B%E5%AD%A6/?utm_source=github&utm_campaign=course_guide_01)
   先分开教材题解和期末卷。复习循环时找卡诺或朗肯循环标签，列式前把热源温度换成开尔文。

3. [**高等数学** · 三角形区域上的二重积分](https://by.baoyanyun.com/finals/s/chd/%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6/?utm_source=github&utm_campaign=course_guide_01)
   练多元积分可先查 2023–2024 学年的积分条目。先画边界，再交换积分顺序，检查两个算式是否覆盖同一区域。

### 西安交通大学

4. [**高等数学** · 指数函数的极限](https://by.baoyanyun.com/finals/s/xjtu/%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6/?utm_source=github&utm_campaign=course_guide_01)
   先试 2022–2023 学年第一学期标注“选择与计算”的条目。泰勒展开前先判断分母的阶数，再决定分子保留到哪一项。

5. [**线性代数** · 含参数方程组的解](https://by.baoyanyun.com/finals/s/xjtu/%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0/?utm_source=github&utm_campaign=course_guide_01)
   2019–2020 和 2020–2021 学年第二学期均有 A、B 卷。选同学年同学期的一对卷，第一轮专查什么情况下消元会除以零。

6. [**大学物理** · 斜面运动与能量守恒](https://by.baoyanyun.com/finals/s/xjtu/%E5%A4%A7%E5%AD%A6%E7%89%A9%E7%90%86/?utm_source=github&utm_campaign=course_guide_01)
   2019–2020 学年 A 卷第 3 题有缺图提示，2022–2023 学年有学期标注冲突。限时模拟先核卷首和图示，做斜面题可用能量法验算末速度。

### 西安电子科技大学

7. [**Python 语言** · 列表引用与切片](https://by.baoyanyun.com/finals/s/xdu/Python%E8%AF%AD%E8%A8%80/?utm_source=github&utm_campaign=course_guide_01)
   从不同学年的第一学期卷中选两组输出预测题。画出每个变量指向的列表，逐行更新内容，再拿另一组复测。

8. [**通信原理** · 符号速率与比特率](https://by.baoyanyun.com/finals/s/xdu/%E9%80%9A%E4%BF%A1%E5%8E%9F%E7%90%86/?utm_source=github&utm_campaign=course_guide_01)
   2021–2022 学年的条目标为第二学期。先查调制方式是否在本学期范围内，再把每符号比特数、Bd 和 bit/s 分栏写。

9. [**信号与系统** · 离散线性卷积](https://by.baoyanyun.com/finals/s/xdu/%E4%BF%A1%E5%8F%B7%E4%B8%8E%E7%B3%BB%E7%BB%9F/?utm_source=github&utm_campaign=course_guide_01)
   2021–2022 学年第一学期 A 卷标为闭卷。先写出两序列的起点和终点，算完后用输出长度与各项之和验算。

课程目录核对日期为 2026 年 12 月 26 日。题目均为手册作者自编，历史卷别和目录标记只用于选题，当前考试要求以任课教师通知为准。导读链接带 GitHub 来源和活动标记。离线时可直接使用上面的选卷建议，若手边有完整仓库，也可按题号查阅 `practice.md`。无需登录、运行脚本、上传资料或代为领取试卷。
