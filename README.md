# Matrices (Week 8 L1)

## 1. Lecture Transcription

### Matrix Algebra

This chapter covers **Matrix Algebra**: matrices as the fundamental "things" of linear algebra, their use in displaying information and solving systems of linear equations (SLE), and the core operations of matrix multiplication, determinants, and inverses.

### Learning Outcomes

After studying this chapter, you should:

1. Be able to conduct the basic operations of matrices
2. Be able to compute 2 × 2 determinant
3. Be able to expand 3 × 3 determinant
4. Be able to compute inverse matrix

### Definition of a System of Linear Equations

Generally, a system of linear equations has the form:

$$
a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n = b_1
$$
$$
a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n = b_2
$$
$$
\vdots
$$
$$
a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n = b_m
$$

where there are **m equations** with **n unknown variables**, $x_1$ to $x_n$. The $a_{ij}$ are constant coefficients and the $b_i$ are constants of the system.

### Examples of Systems of Linear Equations

- **System with 2 variables (x & y):**
  $$2x + 3y = 1$$
  $$x - 7y = -14$$

- **System with 3 variables (x, y & z):**
  $$2x + y - z = 1$$
  $$2x - 5y - z = 7$$
  $$x + y + z = 1$$

- **System with 4 variables ($x_1$, $x_2$, $x_3$ & $x_4$):**
  $$w_{11}x_1 + w_{12}x_2 + w_{13}x_3 + w_{14}x_4 = b_1$$
  $$w_{21}x_1 + w_{22}x_2 + w_{23}x_3 + w_{24}x_4 = b_2$$
  $$w_{31}x_1 + w_{32}x_2 + w_{33}x_3 + w_{34}x_4 = b_3$$

### Matrix Definition and Representation

A **matrix** is a rectangular array of numbers, symbols, or expressions, arranged in rows and columns.

**Example — table of numbers:**

| 5 | 1 | 0 |
|---|---|---|
| 5 | 1 | 0 |
| 4 | 1 | 1 |

Can be represented by a matrix:

$$
\begin{bmatrix}
5 & 1 & 0 \\
5 & 1 & 0 \\
4 & 1 & 1
\end{bmatrix}
$$

Excel, tables and many data or database structures are in matrix form.

### System of Linear Equations (SLE) and Matrices

- Matrices (the plural of matrix) may be used to display information and to solve systems of linear equations.
- The numbers (or symbols, expressions) in the rows and columns of a matrix are called the **elements** of the matrix.
- The **dimension** of a matrix is determined by the number of its rows and the number of its columns.

A general matrix $A$ with $m$ rows and $n$ columns is an **m × n** matrix:

$$
A = \begin{pmatrix}
a_{11} & a_{12} & a_{13} & \dots & a_{1n} \\
a_{21} & a_{22} & a_{23} & \dots & a_{2n} \\
a_{31} & a_{32} & a_{33} & \dots & a_{3n} \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
a_{m1} & a_{m2} & a_{m3} & \dots & a_{mn}
\end{pmatrix}
$$

### Matrices — The "Things" of Linear Algebra

Generally, a matrix is just a group (or array) of elements. A matrix with **m rows** and **n columns** is read as an **m by n** matrix (or $m \times n$ matrix).

$$
A = \begin{bmatrix}
a_{11} & a_{12} & a_{13} & \cdots & a_{1n} \\
a_{21} & a_{22} & a_{23} & \cdots & a_{2n} \\
a_{31} & a_{32} & a_{33} & \cdots & a_{3n} \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
a_{m1} & a_{m2} & a_{m3} & \cdots & a_{mn}
\end{bmatrix}
$$

where the $a_{ij}$ are the elements. A matrix that is $m \times 1$ is also called a **vector**.

### Matrix Multiplication

If **A** is an $m \times p$ matrix with elements $a_{ij}$ and **B** is a $p \times n$ matrix with elements $b_{ij}$, then we define the product **C = AB** as the $m \times n$ matrix with components:

$$
C_{ij} = \sum_{k=1}^{p} a_{ik}b_{kj} = a_{i1}b_{1j} + \cdots + a_{ip}b_{pj}
$$

for $i = 1, \dots, m$ and $j = 1, \dots, n$.

**Example 7:** Multiply a $(2 \times 3)$ matrix by a $(3 \times 2)$ matrix.

$$
\begin{pmatrix}
2 & 3 & 1 \\
-1 & 2 & 4
\end{pmatrix}_{2 \times 3}
\begin{pmatrix}
5 & 3 \\
4 & 0 \\
3 & 1
\end{pmatrix}_{3 \times 2}
= \begin{pmatrix}
2 \times 5 + 3 \times 4 + 1 \times 3 & 2 \times 3 + 3 \times 0 + 1 \times 1 \\
-1 \times 5 + 2 \times 4 + 4 \times 3 & -1 \times 3 + 2 \times 0 + 4 \times 1
\end{pmatrix}
= \begin{pmatrix}
25 & 7 \\
15 & 1
\end{pmatrix}_{2 \times 2}
$$

### Determinants

**(iii)** The value of a 3 × 3 determinant is the sum of the products of the elements and their cofactors of **any row or any column** of the corresponding 3 × 3 matrix.

There are six different ways of evaluating a 3 × 3 determinant, and all give the same value.

### Rule of Sarrus (Example 13)

For a 3 × 3 matrix, the Rule of Sarrus gives the determinant by repeating the first two columns to the right, then summing products along the three main diagonals (positive) and the three anti-diagonals (negative).

$$
\begin{vmatrix}
4 & 3 & 2 \\
1 & -1 & 7 \\
-5 & 8 & 0
\end{vmatrix}
= \bigl[4(-1)(0) + 3(7)(-5) + 2(1)(8)\bigr] - \bigl[(-5)(-1)(2) + 8(7)(4) + 0(1)(3)\bigr] = -323
$$

### Adjoint Matrix (Example 14)

Given $A = \begin{pmatrix} 1 & 1 & 2 \\ 2 & 0 & 1 \\ 3 & 1 & 1 \end{pmatrix}$, find $\text{adj}\,A$.

**Solution:** Form the matrix of cofactors (each entry is $(-1)^{i+j}$ times the determinant of the 2 × 2 submatrix obtained by deleting row $i$ and column $j$), then take the transpose.

Cofactor matrix (before transpose):

$$
\begin{pmatrix}
+\begin{vmatrix} 0 & 1 \\ 1 & 1 \end{vmatrix} & -\begin{vmatrix} 2 & 1 \\ 3 & 1 \end{vmatrix} & +\begin{vmatrix} 2 & 0 \\ 3 & 1 \end{vmatrix} \\
-\begin{vmatrix} 1 & 2 \\ 1 & 1 \end{vmatrix} & +\begin{vmatrix} 1 & 2 \\ 3 & 1 \end{vmatrix} & -\begin{vmatrix} 1 & 1 \\ 3 & 1 \end{vmatrix} \\
+\begin{vmatrix} 1 & 2 \\ 0 & 1 \end{vmatrix} & -\begin{vmatrix} 1 & 2 \\ 2 & 1 \end{vmatrix} & +\begin{vmatrix} 1 & 1 \\ 2 & 0 \end{vmatrix}
\end{pmatrix}
= \begin{pmatrix} -1 & 1 & 2 \\ 1 & -5 & 2 \\ 1 & 3 & -2 \end{pmatrix}
$$

Then $\text{adj}\,A$ is the transpose:

$$
\text{adj}\,A = \begin{pmatrix} -1 & 1 & 1 \\ 1 & -5 & 3 \\ 2 & 2 & -2 \end{pmatrix}
$$

### The Inverse Matrix

Let $A$ be an $n \times n$ matrix. If there exists an $n \times n$ matrix $A^{-1}$ (read: "A inverse") such that

$$
AA^{-1} = I_n \quad \text{and} \quad A^{-1}A = I_n
$$

then $A^{-1}$ is the **multiplicative inverse** of $A$.

- If a square matrix has a multiplicative inverse, it is said to be **invertible** or **nonsingular**.
- If a square matrix has no multiplicative inverse, it is called **singular**.

**Computing $A^{-1}$ (example):** For $A = \begin{pmatrix} 3 & 4 & -1 \\ 2 & 0 & 7 \\ 1 & -3 & -2 \end{pmatrix}$:

- $|A| = 3(0 \cdot (-2) - 7 \cdot (-3)) - 4(2 \cdot (-2) - 7 \cdot 1) + (-1)(2 \cdot (-3) - 0 \cdot 1) = 3(21) - 4(-11) - 1(-6) = 63 + 44 + 6 = 113$
- $\text{adj}\,A = \begin{pmatrix} 21 & 11 & 28 \\ 11 & -5 & -23 \\ -6 & 13 & -8 \end{pmatrix}$
- $A^{-1} = \dfrac{\text{adj}\,A}{|A|} = \dfrac{1}{113} \begin{pmatrix} 21 & 11 & 28 \\ 11 & -5 & -23 \\ -6 & 13 & -8 \end{pmatrix}$

### Matrices/Vectors of Weights and Biases in ML

A simple neural network has an input layer (e.g. $x_1, x_2, x_3, x_4$) and an output layer (e.g. $a_1, a_2, a_3$). The main objective of ML is to **learn** the "best" weights and biases.

- **Weight matrix** $W$ (e.g. $3 \times 4$): one row per output neuron.
- **Input vector** $\mathbf{x}$ (e.g. $4 \times 1$).
- **Bias vector** $\mathbf{b}$ (e.g. $3 \times 1$).

The pre-activation output is a **system of linear equations**: $W\mathbf{x} + \mathbf{b}$, which is then passed through an activation function to obtain the output vector $\mathbf{a}$. This illustrates how matrices and vectors are used to represent weights, inputs, and biases in machine learning.

---

## 2. Chapter Summary

This chapter introduces **matrices** as rectangular arrays used to represent data and to solve systems of linear equations. You learn matrix **dimension** ($m \times n$) and **elements** $a_{ij}$, and that an $m \times 1$ matrix is a **vector**. **Matrix multiplication** is defined so that $AB$ exists when the number of columns of $A$ equals the number of rows of $B$; each entry of $AB$ is a dot product of a row of $A$ and a column of $B$. **Determinants** for 2 × 2 and 3 × 3 matrices are covered, including **cofactor expansion** (any row or column) and the **Rule of Sarrus** for 3 × 3. The **adjoint matrix** (transpose of the cofactor matrix) is used to compute the **inverse** $A^{-1} = \text{adj}\,A / |A|$ for invertible (nonsingular) matrices; singular matrices have no inverse. The chapter also links matrices and vectors to a simple neural network (weights, biases, linear equations, activation).

---

## 3. Formulas Used

**General $m \times n$ matrix:**

$$
A = (a_{ij}), \quad i = 1,\dots,m,\; j = 1,\dots,n
$$

*$a_{ij}$ = element in row $i$, column $j$.*

**Matrix multiplication (element of product):**

$$
C_{ij} = \sum_{k=1}^{p} a_{ik}b_{kj}
$$

*$A$ is $m \times p$, $B$ is $p \times n$, $C = AB$ is $m \times n$. $c_{ij}$ is the dot product of row $i$ of $A$ and column $j$ of $B$.*

**2 × 2 determinant:**

$$
\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc
$$

*Scalar value of the 2 × 2 matrix.*

**3 × 3 determinant (cofactor expansion):**

$$
|A| = \sum_{j=1}^{3} a_{ij}(-1)^{i+j} M_{ij} \quad \text{(expand along row } i \text{)}
$$

or similarly along any column. *$M_{ij}$ = minor (determinant of 2 × 2 submatrix after deleting row $i$ and column $j$).*

**Inverse via adjugate:**

$$
A^{-1} = \frac{1}{|A|}\,\text{adj}\,A
$$

*Valid when $|A| \neq 0$. $\text{adj}\,A$ is the transpose of the cofactor matrix.*

**Definition of inverse:**

$$
AA^{-1} = A^{-1}A = I_n
$$

*$I_n$ = $n \times n$ identity matrix.*

---

## 4. Key Things to Remember

- **Dimension:** An $m \times n$ matrix has $m$ rows and $n$ columns; the $(i,j)$ entry is $a_{ij}$.
- **Multiplication compatibility:** $AB$ is defined only when "inner" dimensions match: $A$ is $m \times p$, $B$ is $p \times n$; result is $m \times n$.
- **Non-commutativity:** In general $AB \neq BA$; order matters.
- **Determinant:** For 3 × 3 you can expand along any one row or any one column (six choices); all give the same value. Choosing a row/column with zeros reduces work.
- **Invertibility:** $A$ is invertible (nonsingular) iff $|A| \neq 0$. If $|A| = 0$, $A$ is singular and has no inverse.
- **Inverse formula:** $A^{-1} = \dfrac{\text{adj}\,A}{|A|}$; $\text{adj}\,A$ is the transpose of the cofactor matrix.
- **Cofactor sign pattern (3 × 3):** $\begin{pmatrix} + & - & + \\ - & + & - \\ + & - & + \end{pmatrix}$.

---

## 5. Problem-Solving Steps

### Steps to multiply two matrices $A$ and $B$

1. **Check dimensions:** $A$ is $m \times p$, $B$ is $q \times n$. Require $p = q$; then $AB$ is $m \times n$.
2. **Compute each $(i,j)$ entry of $AB$:** Take row $i$ of $A$ and column $j$ of $B$, multiply corresponding entries and add: $c_{ij} = \sum_{k=1}^{p} a_{ik}b_{kj}$.
3. **Assemble** the matrix $C = AB$.

### Steps to compute the determinant of a 3 × 3 matrix

1. **Choose a row or column** (preferably with zeros).
2. **For each element** in that row/column, find its **minor** $M_{ij}$ (determinant of the 2 × 2 submatrix after deleting row $i$ and column $j$).
3. **Cofactor:** $C_{ij} = (-1)^{i+j} M_{ij}$ (use the sign pattern).
4. **Sum:** $|A| = \sum_{\text{that row or column}} a_{ij} C_{ij}$.

Alternatively for 3 × 3 only: use the **Rule of Sarrus** (copy first two columns, add products along three diagonals, subtract products along three anti-diagonals).

### Steps to compute the inverse of a 3 × 3 matrix $A$

1. **Compute $|A|$** (e.g. by cofactor expansion or Sarrus). If $|A| = 0$, $A$ has no inverse; stop.
2. **Build the cofactor matrix** (each entry $C_{ij} = (-1)^{i+j} M_{ij}$).
3. **Transpose** the cofactor matrix to get $\text{adj}\,A$.
4. **Set** $A^{-1} = \dfrac{1}{|A|}\,\text{adj}\,A$.

---

## 6. Visualization & Intuition Tips

- **Matrix as a grid:** Rows and columns are like a spreadsheet; $a_{ij}$ is the cell in row $i$, column $j$. An $m \times 1$ matrix is a single column — a **vector**.
- **Matrix multiplication:** Each entry of $AB$ is a dot product: "how much" of each row of $A$ aligns with each column of $B$. So $AB$ transforms the columns of $B$ by the rows of $A$.
- **Determinant (2 × 2):** $ad - bc$ is the signed area of the parallelogram spanned by the column vectors (or row vectors). Zero determinant means the columns are linearly dependent (parallel).
- **Determinant (3 × 3):** Represents the signed volume of the parallelepiped spanned by the three column vectors. Zero means the columns lie in a plane (or line) — linear dependence — and the matrix is singular.
- **Inverse:** $A^{-1}$ "undoes" $A$: $A^{-1}A = I$. Only possible when $A$ does not collapse space (i.e. $|A| \neq 0$).
- **ML link:** In $W\mathbf{x} + \mathbf{b}$, $W$ encodes how inputs combine into each output; $\mathbf{b}$ shifts. Learning "best" weights and biases is the core of training.

---

## 7. Exam Practice Questions

1. **Computational:** Given $X = \begin{pmatrix} 1 & 0 \\ 2 & 3 \end{pmatrix}$ and $Y = \begin{pmatrix} -1 & 4 \\ 5 & 0 \end{pmatrix}$, compute $XY$.

2. **Dimensions:** If $M$ is $5 \times 2$ and $N$ is $2 \times 4$, what are the dimensions of $MN$? Is $NM$ defined? If so, give its dimensions; if not, explain why.

3. **Computational:** Let $A = \begin{pmatrix} 3 & -2 & 1 \end{pmatrix}$ and $B = \begin{pmatrix} 4 \\ 0 \\ -5 \end{pmatrix}$. Calculate $AB$ and $BA$. Comment on the difference in dimensions and values.

4. **Conceptual:** Show that for $P = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ and $I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$, $PI = IP = P$. What property of the identity matrix does this illustrate?

5. **Computational:** Find the determinant of $A = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 4 & 1 \\ 5 & 2 & 0 \end{pmatrix}$ using cofactor expansion along the first column.

---

### Answer Key

**1.** $XY = \begin{pmatrix} 1(-1)+0(5) & 1(4)+0(0) \\ 2(-1)+3(5) & 2(4)+3(0) \end{pmatrix} = \begin{pmatrix} -1 & 4 \\ 13 & 8 \end{pmatrix}$.

**2.** $MN$ is $5 \times 4$. $NM$ is not defined: $N$ is $2 \times 4$, $M$ is $5 \times 2$; columns of $N$ (4) ≠ rows of $M$ (5).

**3.** $AB = 3(4)+(-2)(0)+1(-5) = 12-5 = 7$ (a $1 \times 1$ matrix). $BA = \begin{pmatrix} 4(3) & 4(-2) & 4(1) \\ 0(3) & 0(-2) & 0(1) \\ -5(3) & -5(-2) & -5(1) \end{pmatrix} = \begin{pmatrix} 12 & -8 & 4 \\ 0 & 0 & 0 \\ -15 & 10 & -5 \end{pmatrix}$ ($3 \times 3$). So $AB \neq BA$ and dimensions differ; matrix multiplication is not commutative.

**4.** $PI = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} = P$, and $IP = P$ similarly. So $I$ is the multiplicative identity: $PI = IP = P$.

**5.** Expand along column 1:
$|A| = 1 \cdot \begin{vmatrix} 4 & 1 \\ 2 & 0 \end{vmatrix} - 0 \cdot \begin{vmatrix} 2 & 3 \\ 2 & 0 \end{vmatrix} + 5 \cdot \begin{vmatrix} 2 & 3 \\ 4 & 1 \end{vmatrix} = 1(0-2) + 0 + 5(2-12) = -2 + 5(-10) = -52$.
