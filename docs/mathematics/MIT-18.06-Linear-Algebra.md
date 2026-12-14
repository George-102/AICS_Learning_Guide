# MIT 18.06 Linear Algebra

## 课程简介

- 所属大学：MIT
- 授课教师：Gilbert Strang（吉尔伯特·斯特朗）
- 先修要求：高中数学中的方程与向量基础即可，无需预修微积分（部分章节如微分方程、最小二乘的应用会用到一点微积分直觉）
- 课程难度：🌟🌟🌟
- 预计学时：约 80～100 小时（34 讲视频约 40 小时 + 习题与考试 40～60 小时）

18.06 是 MIT 最经典、传播最广的一门线性代数公开课，被誉为"线性代数的入门圣经"。Strang 教授的核心教学理念是**从"解方程"走向"看空间"**：传统教材往往把线性代数讲成一堆行列式与矩阵运算的技巧，而 Strang 坚持先让你理解矩阵是"对向量的变换"或"一组列向量的线性组合"，再让你理解求逆、消元、秩、特征值这些操作背后的几何含义。这套讲法是把线性代数与 AI 连接起来的关键：神经网络的每一层就是一个线性变换加一个非线性激活，词向量是嵌入空间中的向量，注意力机制是 Query/Key/Value 矩阵的乘法与相似度计算，主成分分析（PCA）就是协方差矩阵的特征分解，而推荐系统里的矩阵分解、图像压缩中的 SVD（奇异值分解），全都是 18.06 后半程的内容。

课程的结构非常清晰，可以分成四大板块。第一板块是**求解线性方程组**：从线性组合与线性变换的几何图像出发，讲高斯消元、矩阵乘法与求逆、`A = LU` 分解、转置与置换矩阵，引出列空间与零空间这两个核心概念，最后归纳出"四个基本子空间"这张贯穿全课的地图，并顺势给出秩、基与维数的定义。第二板块是**正交性与最小二乘**：讲正交向量与正交子空间、到子空间上的投影、投影矩阵与最小二乘拟合、Gram-Schmidt 正交化与 QR 分解，这一块是数据拟合与回归分析的数学基础。第三板块是**行列式与特征值**：行列式的性质与代数余子式、克拉默法则，然后是特征值与特征向量、对角化与矩阵幂、微分方程组与矩阵指数 `exp(At)`、马尔可夫矩阵与傅里叶级数。第四板块是**对称矩阵与矩阵分解**：对称矩阵与正定性、复矩阵与快速傅里叶变换（FFT）、相似矩阵与若尔当标准形、奇异值分解 SVD、线性变换与基变换、左右逆与伪逆，最后以一次全景式课程复习收尾。

Strang 的讲授风格极具个人魅力：几乎每一讲都是从具体的小矩阵出发，用"为什么这么算"来驱动"怎么算"，把抽象定义压在最后，让几何图像先建立起来。他反复强调四个基本子空间之间的正交关系、`Ax = b` 有解的条件、秩与维度之间的联系，这些"骨架式"的洞见比记住任何公式都更有价值。需要注意的是，这门课的节奏不算慢但内容密度很高，某些讲（如 FFT、若尔当形）属于"点到为止"，真正吃透需要配合教材章节精读与习题。

## 课程资源

- 课程网站：[MIT 18.06 官方主页](https://web.mit.edu/18.06/www/)（包含按讲次组织的视频链接、历年习题与考试归档）
- 课程视频：Gilbert Strang 2005 年春季学期的 34 讲视频，可在 [OpenCourseWare](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) 页面或 YouTube 上观看；官方主页按知识点对每一讲做了索引，可按主题直接跳转
- 课程教材：Gilbert Strang, *Introduction to Linear Algebra*（第 5 版，Wellesley-Cambridge Press），与视频讲次高度对应；配套的 *Linear Algebra and Its Applications*（第 4 版）内容更深，适合需要补充应用案例的读者。国内读者可搭配中文教材（如同济版《线性代数》）对照术语，但建议以 Strang 的书为主线，因为视频里的记号与叙述顺序与它严格一致
- 课程作业：官方主页的 "Archived Psets/Exams" 提供多个学期的习题与考试（含解答）；每学期还有 3 次小测（Quiz 1～3）和一次期末，视频中的 Quiz Review 讲次正好对应复习
- 计算实践：[mitmath/1806](https://github.com/mitmath/1806) 是与课程同步维护的 GitHub 仓库，包含讲义笔记（notes）与用 Julia 语言实现的计算示例（配合 [julia-mit](https://github.com/mitmath/julia-mit) 学习资源），适合想"边算边看"的读者
- 中文辅助资源：Bilibili 上有整套搬运与中文字幕版本，以及大量基于 Strang 教材的中文笔记与习题讲解，适合在英文理解卡壳时对照

## 学习建议

1. **按"四板块"而非"按讲次"来规划**。34 讲不必逐讲平均用力，先把板块一（第 1～12 讲，消元与四个基本子空间）打通，这是全课的地基；地基不牢，后面的正交投影与特征值都会变成公式记忆。
2. **每一讲都动手算一遍**。Strang 课上讲的都是小到 2×2、3×3 的矩阵，务必暂停视频、自己在纸上把消元过程、零空间的特殊解、投影矩阵的推导完整写一遍，再和视频对照。线性代数的最大陷阱是"看懂了但算不对"。
3. **抓住"四个基本子空间"这张地图**。行空间、列空间、零空间、左零空间各自的维度、彼此的正交关系、以及它们与秩的关系，是整门课最高频的考点，也是理解 SVD 与最小二乘的钥匙，建议单独做一页总结。
4. **把 Quiz Review 讲次当成阶段考核**。第 13、24b、32 讲是三次小测的复习，学完相应板块后先做一遍历年考题再听课，效果远好于顺序刷完视频再看。
5. **与 AI 应用做对应**。学完最小二乘可以去看线性回归的正规方程 `(Aᵀ A)x = Aᵀ b`；学完特征分解可以去找 PCA 的推导；学完 SVD 可以去看图像压缩与 LoRA 等低秩近似的思路，这样后半程的内容会立刻"活"起来。

## 讲次大纲

| 讲次 | 主题 |
| --- | --- |
| 1 | 线性方程的几何（The Geometry of Linear Equations） |
| 2 | 用矩阵做消元（Elimination with Matrices） |
| 3 | 矩阵乘法与逆矩阵（Multiplication and Inverse Matrices） |
| 4 | 分解为 `A = LU`（Factorization into A = LU） |
| 5 | 转置、置换与 `R^n` 空间（Transposes, Permutations, Spaces R^n） |
| 6 | 列空间与零空间（Column Space and Nullspace） |
| 7 | 求解 `Ax = 0`：主变量、自由变量与特殊解 |
| 8 | 求解 `Ax = b`：行最简形 `R` |
| 9 | 线性无关、基与维数（Independence, Basis and Dimension） |
| 10 | 四个基本子空间（The Four Fundamental Subspaces） |
| 11 | 矩阵空间、秩 1 矩阵与小世界图 |
| 12 | 图与网络、关联矩阵（Graphs, Networks, Incidence Matrices） |
| 13 | 第一次小测复习（Quiz 1 Review） |
| 14 | 正交向量与正交子空间 |
| 15 | 到子空间上的投影（Projections onto Subspaces） |
| 16 | 投影矩阵与最小二乘（Projection Matrices and Least Squares） |
| 17 | 正交矩阵与 Gram-Schmidt 正交化 |
| 18 | 行列式的性质（Properties of Determinants） |
| 19 | 行列式公式与代数余子式 |
| 20 | 克拉默法则、逆矩阵与体积 |
| 21 | 特征值与特征向量（Eigenvalues and Eigenvectors） |
| 22 | 对角化与矩阵的幂（Diagonalization and Powers of A） |
| 23 | 微分方程与 `exp(At)` |
| 24 | 马尔可夫矩阵与傅里叶级数 |
| 24b | 第二次小测复习（Quiz 2 Review） |
| 25 | 对称矩阵与正定性（Symmetric Matrices and Positive Definiteness） |
| 26 | 复矩阵与快速傅里叶变换（FFT） |
| 27 | 正定矩阵与极小值（Positive Definite Matrices and Minima） |
| 28 | 相似矩阵与若尔当标准形（Similar Matrices and Jordan Form） |
| 29 | 奇异值分解（Singular Value Decomposition, SVD） |
| 30 | 线性变换及其矩阵（Linear Transformations and Their Matrices） |
| 31 | 基变换与图像压缩（Change of Basis; Image Compression） |
| 32 | 第三次小测复习（Quiz 3 Review） |
| 33 | 左逆、右逆与伪逆（Left and Right Inverses; Pseudoinverse） |
| 34 | 课程总复习（Final Course Review） |

## 参考与延伸

- [MIT 18.06 OpenCourseWare](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/)：完整视频、讲义、习题与考试
- [mitmath/1806](https://github.com/mitmath/1806)：课程讲义笔记与 Julia 计算示例
- [MIT 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/)：Strang 为 18.06 写的"进阶续集"，把 SVD、低秩逼近、随机化算法与机器学习中的矩阵方法讲透，学完 18.06 后强烈推荐
- 姊妹课程 [MIT 18.085 Computational Science and Engineering](https://ocw.mit.edu/courses/18-085-computational-science-and-engineering-i-fall-2008/)，以及国内高校的国家精品课程《线性代数》，可用于对照中文术语与证明体系