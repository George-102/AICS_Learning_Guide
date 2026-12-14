# MIT 18.06 Linear Algebra

## Course Overview

- **University:** MIT
- **Instructor:** Gilbert Strang
- **Prerequisites:** Equations and vectors from high-school mathematics are sufficient; prior calculus is not required, although a few sections on differential equations and least-squares applications use elementary calculus intuition
- **Difficulty:** 🌟🌟🌟
- **Estimated effort:** About 80–100 hours (roughly 40 hours for 34 lecture videos plus 40–60 hours for exercises and exams)

MIT 18.06 is one of the university's most classic and widely used public linear algebra courses, often described as a foundational introduction to the subject. Strang's central teaching idea is to move **from solving equations to seeing spaces**. Traditional textbooks often present linear algebra as a collection of determinant and matrix-manipulation tricks, whereas Strang first asks you to understand a matrix as a transformation of vectors or as a linear combination of columns, and only then explains the geometry behind inversion, elimination, rank, and eigenvalues. This approach is crucial for connecting linear algebra to AI: each neural-network layer combines a linear transformation with a nonlinear activation, word embeddings are vectors in an embedding space, attention uses Query/Key/Value matrix multiplications and similarity computations, principal component analysis (PCA) diagonalizes the covariance matrix, and matrix factorization in recommender systems and SVD-based image compression all draw on the second half of 18.06.

The course divides clearly into four parts. The first, **solving systems of linear equations**, begins with geometric pictures of linear combinations and linear transformations, then covers Gaussian elimination, matrix multiplication and inversion, `A = LU` factorization, transposes, and permutation matrices. It introduces column spaces and nullspaces, maps out the four fundamental subspaces that recur throughout the course, and develops rank, basis, and dimension. The second part, **orthogonality and least squares**, covers orthogonal vectors and subspaces, projections onto subspaces, projection matrices and least-squares fitting, Gram-Schmidt orthogonalization, and QR factorization. This is the mathematical foundation of data fitting and regression. The third part, **determinants and eigenvalues**, covers determinant properties and cofactors, Cramer's rule, eigenvalues and eigenvectors, diagonalization and matrix powers, systems of differential equations and the matrix exponential `exp(At)`, Markov matrices, and Fourier series. The fourth part, **symmetric matrices and factorizations**, covers symmetric matrices and positive definiteness, complex matrices and the fast Fourier transform (FFT), similar matrices and Jordan normal form, singular value decomposition (SVD), linear transformations and changes of basis, left and right inverses, and the pseudoinverse, ending with a whole-course review.

Strang's lecturing style is unusually engaging. Nearly every lecture starts with a small concrete matrix and uses the question of why a calculation works to motivate how to perform it, postponing abstract definitions until geometric pictures are established. He repeatedly emphasizes the orthogonal relationships among the four fundamental subspaces, the conditions for solving `Ax = b`, and the relationship between rank and dimension. These structural insights are more valuable than memorizing any formula. The pace is not slow and the material is dense, however; some lectures, such as those on FFT and Jordan form, only touch their subjects. Thorough mastery requires close reading of the corresponding textbook chapters and sustained exercise work.

## Course Resources

- **Course website:** [Official MIT 18.06 homepage](https://web.mit.edu/18.06/www/), with lecture-indexed video links and archives of problem sets and exams from multiple terms
- **Lecture videos:** Gilbert Strang's 34 lectures from Spring 2005, available through [OpenCourseWare](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) or YouTube; the official site indexes each lecture by topic for direct navigation
- **Textbooks:** Gilbert Strang, *Introduction to Linear Algebra*, 5th edition, Wellesley-Cambridge Press, closely aligned with the video lectures; the companion *Linear Algebra and Its Applications*, 4th edition, goes deeper and is useful for additional applications. Chinese textbooks such as Tongji's *Linear Algebra* can help readers compare terminology, but Strang's book should remain the primary text because its notation and sequence closely match the videos
- **Assignments:** The official site's Archived Psets/Exams section provides problem sets and exams with solutions from multiple terms; each term also has three quizzes (Quiz 1–3) and a final exam, with corresponding Quiz Review lectures
- **Computational practice:** [mitmath/1806](https://github.com/mitmath/1806) is a GitHub repository maintained alongside the course, containing lecture notes and computational examples in Julia together with the [julia-mit](https://github.com/mitmath/julia-mit) learning resource; it suits learners who want to calculate while they study
- **Chinese support:** Bilibili hosts complete reuploads and subtitled versions, along with many Chinese notes and exercise explanations based on Strang's textbook, useful when an English explanation stalls

## Learning Recommendations

1. **Plan by the four parts rather than treating every lecture equally.** There is no need to distribute effort evenly across 34 lectures. First master Part One, lectures 1–12 on elimination and the four fundamental subspaces; without that foundation, later projection and eigenvalue work becomes formula memorization.
2. **Redo every calculation yourself.** Strang uses small 2×2 and 3×3 matrices. Pause the video and write out the elimination process, special solutions for the nullspace, or the derivation of a projection matrix on paper before comparing with the lecture. The biggest trap in linear algebra is understanding a demonstration while being unable to reproduce the calculation.
3. **Master the map of the four fundamental subspaces.** On a single summary page, record the dimensions of the row space, column space, nullspace, and left nullspace, their orthogonal relationships, and their connections to rank. These are the course's most frequently tested ideas and the key to least squares and SVD.
4. **Treat Quiz Review lectures as stage assessments.** Lectures 13, 24b, and 32 review the three quizzes. After each corresponding part, try an earlier exam before watching the review; this is much more effective than finishing the videos in sequence and only then reviewing.
5. **Connect the material to AI applications.** After least squares, inspect the normal equations for linear regression, `(Aᵀ A)x = Aᵀ b`; after eigendecomposition, work through a derivation of PCA; after SVD, examine image compression and low-rank approximation methods such as LoRA. These connections make the second half of the course immediately useful.

## Lecture Outline

| Lecture | Topic |
| --- | --- |
| 1 | The geometry of linear equations |
| 2 | Elimination with matrices |
| 3 | Multiplication and inverse matrices |
| 4 | Factorization into `A = LU` |
| 5 | Transposes, permutations, and spaces `R^n` |
| 6 | Column space and nullspace |
| 7 | Solving `Ax = 0`: pivot variables, free variables, and special solutions |
| 8 | Solving `Ax = b`: reduced row echelon form `R` |
| 9 | Linear independence, basis, and dimension |
| 10 | The four fundamental subspaces |
| 11 | Matrix spaces, rank-1 matrices, and small-world graphs |
| 12 | Graphs, networks, and incidence matrices |
| 13 | Quiz 1 review |
| 14 | Orthogonal vectors and orthogonal subspaces |
| 15 | Projections onto subspaces |
| 16 | Projection matrices and least squares |
| 17 | Orthogonal matrices and Gram-Schmidt orthogonalization |
| 18 | Properties of determinants |
| 19 | Determinant formulas and cofactors |
| 20 | Cramer's rule, inverse matrices, and volume |
| 21 | Eigenvalues and eigenvectors |
| 22 | Diagonalization and powers of a matrix |
| 23 | Differential equations and `exp(At)` |
| 24 | Markov matrices and Fourier series |
| 24b | Quiz 2 review |
| 25 | Symmetric matrices and positive definiteness |
| 26 | Complex matrices and the fast Fourier transform (FFT) |
| 27 | Positive definite matrices and minima |
| 28 | Similar matrices and Jordan form |
| 29 | Singular value decomposition (SVD) |
| 30 | Linear transformations and their matrices |
| 31 | Change of basis and image compression |
| 32 | Quiz 3 review |
| 33 | Left and right inverses and the pseudoinverse |
| 34 | Final course review |

## References and Further Study

- [MIT 18.06 OpenCourseWare](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/): Complete videos, notes, problem sets, and exams
- [mitmath/1806](https://github.com/mitmath/1806): Course notes and Julia computational examples
- [MIT 18.065 Matrix Methods in Data Analysis, Signal Processing, and Machine Learning](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/): Strang's advanced follow-up to 18.06, thoroughly covering SVD, low-rank approximation, randomized algorithms, and matrix methods in machine learning; highly recommended after 18.06
- Companion course [MIT 18.085 Computational Science and Engineering](https://ocw.mit.edu/courses/18-085-computational-science-and-engineering-i-fall-2008/), together with Chinese national-quality undergraduate linear algebra courses, for comparing Chinese terminology and proof conventions
