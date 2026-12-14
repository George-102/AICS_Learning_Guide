# Stanford CS103: Mathematical Foundations of Computing

## 课程简介

- 所属大学：Stanford University
- 课程全称：CS103 *Mathematical Foundations of Computing*（计算数学基础）
- 授课教师：Sean Szumlanski（主讲）、Keith Schwarz（课程设计与前任主讲）
- 先修要求：官方 CS103 要求 CS106B / CS106X 或同等编程背景，可同期修读；本指南的自学适配只要求基础编程与递归能力。数学上只要求高中数学代数，三角函数、复数、微积分、极限一概不涉及
- 编程语言：C++（部分习题需要用 Qt Creator 编写程序）
- 课程难度：🌟🌟🌟🌟
- 预计学时：约 120～150 小时（一学期 10 周，每周 3 次 80 分钟讲座 + 1 次习题课 + 一份习题集）

CS103 是斯坦福计算机专业的"理论入门第一课"，也是很多人第一次真正学会**写数学证明**的地方。它回答的不是"怎么写出一个程序"，而是几个更根本的问题：计算的极限在哪里？是否存在原则上无法被任何算法解决的问题？为什么排序被认为比查找"更难"？而这一切的终点，直指数学与计算机科学中最大的开放问题——**P = NP**。

课程的内容编排非常"正统且严谨"，可以清晰地切成三个阶段。**第一阶段是离散数学与证明**（第 0～13 讲）：从集合论出发，讲直接证明、反证法与逆否证明、命题逻辑、一阶逻辑与量词、函数（单射/满射/双射）、图的表示与遍历、鸽巢原理，最后以两部分数学归纳法收束。这一阶段的核心不是知识点本身，而是**证明写作的规范**——课程为此专门准备了《Guide to Proofs》《Proofwriting Checklist》《Guide to Negation》《Guide to Logic Translations》等一系列讲义，把"怎么想"和"怎么写"分开训练。**第二阶段是自动机与形式语言**（第 14～20 讲）：确定性与非确定性有限自动机（DFA / NFA）、子集构造法、正则表达式、正则语言的泵引理与 Myhill-Nerode 定理（用来证明某些语言**不是**正则的），以及上下文无关文法（CFG）与下推自动机。这一阶段开始把"计算"本身抽象成数学模型。**第三阶段是可计算性与复杂性理论**（第 21～27 讲）：图灵机、可判定性与不可判定性（停机问题）、可归约性，以及 P、NP 与 NP 完全性。官方课程描述明确包含可计算性、复杂性与 P = NP，而不是只讲到前 20 讲就结束。

这门课最值得称道的地方在于它对**证明写作**的极致重视，这与国内绝大多数离散数学课程有着根本差异。国内教材（如 Rosen 的《离散数学及其应用》对应的中文课程）通常把重心放在概念与计算上，证明往往一笔带过；而 CS103 把"写出一份逻辑严密、结构清晰、没有废话的证明"当作一门手艺来教，每份习题集都要求用 LaTeX 排版成 PDF 提交（**不接受手写扫描件**），评分同时考察"直觉"（intuition）与"执行"（execution）：不仅要结论正确，中间每一步都要合法，符号不能晦涩，不能跑题。这种训练对日后读论文、写算法证明、乃至做系统设计论证都有长期回报。

需要预先提醒的是，这门课的难度是**认知负荷**而非数学门槛：知识点本身在高中数学范围内，但从"算"切换到"证"会让很多人初期非常不适应；而且每学期只有一次期中、一次期末，中间还有 10 份习题集，节奏相当紧。课程官方的《How to Succeed in CS103》就是专门为这种不适应写的，强烈建议在开课前读一遍。

## 课程资源

- 课程网站：[https://web.stanford.edu/class/cs103/](https://web.stanford.edu/class/cs103/)（稳定入口，当前链接至 `cs103.1272` 归档，包含 Syllabus、讲义索引、习题集与习题课材料）
- 课程视频：讲座录像通过 Canvas / Panopto 发布（需斯坦福账号）；对自学者而言，**讲座页面上的 PDF 幻灯片（Lecture Slides 与 Condensed Lecture Slides）是公开可下载的**，配合讲义阅读已足以自学
- 核心讲义（全部公开，是本课最精华的免费资料）：
  - [Mathematical Prerequisites](https://web.stanford.edu/class/cs103/prereqs)：明确列出只需要"多项式乘法、等式变形、指数与对数、基本作图"这几项高中数学技能
  - [Guide to Elements and Subsets](https://web.stanford.edu/class/cs103/elements_and_subsets)：集合、元素、子集与集合构造法
  - [Guide to Proofs](https://web.stanford.edu/class/cs103/guide_to_proofs)：直接证明、反证、逆否、存在性与全称命题的证明范式
  - [Guide to Negation](https://web.stanford.edu/class/cs103/guide_to_negation)：量词否定的机械规则（"对所有……存在……"怎么取反）
  - [Guide to Logic Translations](https://web.stanford.edu/class/cs103/guide_to_translation)：把自然语言句子翻译成一阶逻辑公式
  - [Guide to Proofs on Sets](https://web.stanford.edu/class/cs103/guide_to_proofs_on_sets) 与 [Guide to Proofs on Discrete Structures](https://web.stanford.edu/class/cs103/guide_to_proofs_on_discrete_structures)：集合等式与图/函数命题的证明模板
  - [Guide to Induction](https://web.stanford.edu/class/cs103/guide_to_induction)：归纳法（含强归纳与结构性归纳）
  - [Guide to the Subset Construction](https://web.stanford.edu/class/cs103/guide_to_the_subset_construction)、[Guide to Regular Expressions](https://web.stanford.edu/class/cs103/guide_to_regexes)、[Guide to State Elimination](https://web.stanford.edu/class/cs103/guide_to_state_elimination)、[Guide to the Myhill-Nerode Theorem](https://web.stanford.edu/class/cs103/guide_to_myhill_nerode)、[Guide to CFGs](https://web.stanford.edu/class/cs103/guide_to_cfgs)：自动机与形式语言部分的五份专题讲义
  - 四份 **Checklist**（Proofwriting / Discrete Structures / Induction / Logic Translation）：每写完一份证明就照着清单逐条打分，是自学时最有价值的"陪练"
- 课程教材：课程以自编讲义为主，不强制绑定某本教材；经典配套参考书为 Kenneth H. Rosen, *Discrete Mathematics and Its Applications*（第 8 版，中文版《离散数学及其应用》，机械工业出版社），以及 Michael Sipser, *Introduction to the Theory of Computation*（第 3 版，中文版《计算理论导引》），后半程的自动机与可计算性主题与 Sipser 的相关章节高度对应
- 课程作业：每学期 10 份 Problem Set，发布于周五下午、次周五截止；官网 Problem Sets 索引可逐份访问（习题 PDF 通常公开，解答部分需权限）
- 课程考试：[Midterm Exam Logistics](https://web.stanford.edu/class/cs103/exam_logistics)、Midterm Practice Problems 与 Midterm Solutions（解答页需斯坦福账号）
- 配套工具：[Truth Table Tool](https://web.stanford.edu/class/cs103/tools/truth-table-tool/)（真值表自动生成器，用来验证逻辑等价与量词否定）、[Overleaf](https://www.overleaf.com/)（LaTeX 在线编辑器，用于排版作业）
- 历史归档：往期学期的完整站点以版本号形式保留在 `/class/archive/cs/cs103/cs103.<学期编号>/` 下（例如近期的 `cs103.1272`），自学者可以对比不同学期同一主题的讲授顺序差异

## 讲次大纲

以下依据当前课程入口所链接的 `cs103.1272` 归档列出第 0～27 讲，共 28 讲。归档页面也提醒教师可能调整安排，因此下表用于理解主题顺序，不把讲次编号当作永久固定的课程承诺；实际学习以所选归档的 Syllabus 和讲义索引为准。

| 讲次 | 主题 | 核心内容 |
| --- | --- | --- |
| 0 | Introduction, Set Theory | 课程主线介绍；集合的定义、元素、花括号记法与基本运算 |
| 1 | Mathematical Proofs | 蕴含式的直接证明；assume / want-to-show 结构 |
| 2 | Indirect Proofs | 反证法、逆否证明与唯一性证明 |
| 3 | Propositional Logic | 命题、逻辑联结词、真值表、逻辑等价与蕴含 |
| 4 | First-Order Logic Part I | 谓词、量词（∀ / ∃）、量词否定 |
| 5 | First-Order Logic Part II | 多重量词、自然语言到一阶逻辑的翻译 |
| 6 | Functions Part I | 定义域、值域、单射、满射、双射 |
| 7 | Functions Part II | 函数复合、逆函数、函数的性质证明 |
| 8 | Set Theory Revisited | 幂集、笛卡尔积、集合族、集合等式证明 |
| 9 | Graphs Part I | 图的定义、度、路径、连通性 |
| 10 | Graphs Part II | 树、二分图、图着色、欧拉路径 |
| 11 | Graphs Part III (and the Pigeonhole Principle) | 鸽巢原理及其在图论中的应用 |
| 12 | Mathematical Induction Part I | 普通归纳法：基例、归纳假设、归纳步 |
| 13 | Mathematical Induction Part II | 强归纳法、结构性归纳与归纳谬误 |
| 14 | Finite Automata Part I | DFA 的形式定义、状态转移、接受与拒绝 |
| 15 | Finite Automata Part II | NFA、非确定性与 ε 转移 |
| 16 | Finite Automata Part III | 子集构造法：NFA → DFA；DFA 最小化 |
| 17 | Regular Expressions | 正则表达式的语法与语义、与 DFA 的等价性、状态消去法 |
| 18 | Nonregular Languages | 泵引理、Myhill-Nerode 定理：证明语言非正则 |
| 19 | Context-Free Languages | 上下文无关文法、派生树、下推自动机、歧义性 |
| 20 | Turing Machines I | 图灵机的形式定义、带、状态与计算过程 |
| 21 | Turing Machines II | 图灵机编码、通用机与可计算性直觉 |
| 22 | Turing Machines III | 图灵可识别语言、判定器与闭包性质 |
| 23 | Unsolvable Problems I | 不可判定问题的归约与对角化思路 |
| 24 | Unsolvable Problems II | 停机问题及归约证明的规范表达 |
| 25 | Complexity Theory I | 时间复杂度类、P 与 NP 的定义 |
| 26 | Complexity Theory II | NP 完全性、归约与 P = NP 问题 |
| 27 | Future Directions | 计算理论后续方向与课程总结 |

## 学习建议

1. **先读《Mathematical Prerequisites》和《How to Succeed in CS103》再动手**。前者会告诉你所需数学不超过高中代数（连三角函数和微积分都不需要），能有效缓解"我数学不够好"的焦虑；后者是官方对学习节奏的正面建议。
2. **把四份 Checklist 当成硬性验收标准**。学 CS103 最大的坑是"证明写出来了，但读者读不懂"。每写完一份证明，按 Proofwriting Checklist 逐条自查：是否明确写出了 assume 与 want-to-show？是否每个量词都正确实例化？是否用了未定义符号？这套自检流程比多刷十道题更有效。
3. **逻辑与量词部分不要跳**。第 3～5 讲看似只是"符号游戏"，但后面自动机的正确性说明、泵引理的否定式表述、乃至复杂性类的形式定义，全部依赖你能否熟练地把"对所有 ε 存在 N……"这类嵌套量词写清楚。Guide to Negation 建议读三遍。
4. **自动机部分一定要动手画图**。DFA、NFA、子集构造的每一步都在纸上画状态图，比看幻灯片快得多；Truth Table Tool 可以用来验证你翻译的逻辑公式是否与原文语义一致。
5. **用习题集而非考试来检验进度**。官网习题集的 PDF 是公开的，覆盖了每讲的典型证明题型；解答通常需要斯坦福账号，但你可以按 Checklist 自查自己的证明结构，或者对照参考书的标准证明范式来比对。
6. **对照中文教材时注意体系差异**。Rosen 的《离散数学及其应用》覆盖了集合、逻辑、图、归纳，但自动机与可计算性部分远不如 CS103 深入；后半程请直接切换到 Sipser 的《计算理论导引》，并把 CS103 的 Guide to the Subset Construction、State Elimination、Myhill-Nerode 三份讲义当作"Sipser 相关章节的速览"。

## 参考与延伸

- [CS103 官方课程主页](https://web.stanford.edu/class/cs103/)：Syllabus、讲座索引、讲义、习题集与考试材料的总入口
- [Mathematical Prerequisites](https://web.stanford.edu/class/cs103/prereqs)：官方对"这门课需要什么数学"的权威说明
- [Guide to Proofs](https://web.stanford.edu/class/cs103/guide_to_proofs)：本课最核心的证明写作教程，即使不学完整门课也值得单独精读
- Kenneth H. Rosen, *Discrete Mathematics and Its Applications*（第 8 版）：中文版《离散数学及其应用》，覆盖集合、逻辑、图论、归纳与组合计数，适合作为第一阶段的中文对照教材
- Michael Sipser, *Introduction to the Theory of Computation*（第 3 版）：中文版《计算理论导引》，自动机、正则语言、可计算性、复杂性理论的标准教材，与本课后半程高度吻合
- 姊妹课程：[Stanford CS154 Introduction to the Theory of Computation](https://web.stanford.edu/class/cs154/)（在 CS103 基础上深入计算复杂性）与 [Stanford CS161 Design and Analysis of Algorithms](https://web.stanford.edu/class/cs161/)（把 CS103 的证明功夫用到算法分析上），是理论方向最自然的两条后续路线