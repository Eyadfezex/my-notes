# Chapter 1

## 1.5 - Matrices

A **matrix** is an array of numbers in $m$ rows and $n$ columns. We say $A$ is $m \times n$. If $m = n$, it is a **square** matrix.

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}\ (2 \times 3), \qquad B = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}\ (2 \times 2,\ \text{square})$$

---

**Diagonal matrix:** a square matrix with $a_{ij} = 0$ for $i \neq j$.

$$\begin{pmatrix} 5 & 0 & 0 \\ 0 & -2 & 0 \\ 0 & 0 & 7 \end{pmatrix} \text{ is diagonal}, \qquad \begin{pmatrix} 5 & 1 & 0 \\ 0 & -2 & 0 \\ 0 & 0 & 7 \end{pmatrix} \text{ is not } (a_{12} = 1).$$

---

**Sum:** $A + B$ is defined only if $A$ and $B$ have the same size. Add corresponding entries.

$$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} + \begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} = \begin{pmatrix} 6 & 8 \\ 10 & 12 \end{pmatrix}$$

---

**Product:** entry $(i, j)$ of $AB$ is row $i$ of $A$ times column $j$ of $B$ (multiply matching entries, then add).

$AB$ is defined only if (columns of $A$) = (rows of $B$). If $A$ is $m \times p$ and $B$ is $p \times n$, then $AB$ is $m \times n$.

$$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} \begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} = \begin{pmatrix} 1\cdot5+2\cdot7 & 1\cdot6+2\cdot8 \\ 3\cdot5+4\cdot7 & 3\cdot6+4\cdot8 \end{pmatrix} = \begin{pmatrix} 19 & 22 \\ 43 & 50 \end{pmatrix}$$

**What about $BA$?** In general $AB \neq BA$. There are four cases:

1. $BA$ is not defined (when $n \neq m$).
2. $BA$ is defined but has a different size, so $AB \neq BA$ (when $n = m$, $p \neq m$).
3. Same size but not equal. Example: with the matrices above, $BA = \begin{pmatrix} 23 & 34 \\ 31 & 46 \end{pmatrix} \neq AB$.
4. $AB = BA$ (special cases). We say $A$ and $B$ **commute**. Examples: any square matrix with $I$, or two diagonal matrices of the same size.

---

**Identity matrix** $I_n$: the $n \times n$ diagonal matrix with all diagonal entries 1.

$$I_3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad I_m A = A I_n = A \quad (A \text{ is } m \times n)$$

---

**Matrix powers** (square matrices only): $A^p = \underbrace{A \cdots A}_{p \text{ factors}}$ and $A^0 = I_n$.

Laws: $A^q A^p = A^{q+p}$ and $(A^q)^p = A^{pq}$.

Example: for $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, we get $A^x = \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$ (special to this matrix).

**Warning:** $(AB)^p = A^p B^p$ fails in general, since $ABAB \neq AABB$. It holds only when $AB = BA$.

---

**Transpose:** if $A = [a_{ij}]$ is $m \times n$, then $A^T = [a^T_{ij}]$ is $n \times m$, where $a^T_{ij} = a_{ji}$. It is $A$ with rows and columns interchanged.

$$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}^T = \begin{pmatrix} 1 & 4 \\ 2 & 5 \\ 3 & 6 \end{pmatrix}$$

---

$(A^T)^T=A$, $(A+B)^T=A^T+B^T$,$(AB)^T=B^T \times A^T$

and if matrix $A = [a_{ij}]$ and $A^T=A$ it's called a symmetric matrix, and it's must be a square matrix and it's must be $a_{ij}=a_{ji}$

---

**Multiplicative inverse**

If A and B are $n \times n$ matrices, B is an inverse of A if $AB = I_n$ and $BA = I_n$. We write $B = A^{-1}$.

**Test for a 2×2 matrix**

Let $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$.

- If $ad - bc \neq 0$, A is invertible and

$$A^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix} $$

- If $ad - bc = 0$, A has no inverse.

**Example:** $\begin{pmatrix} 2 & 1 \\ 5 & 3 \end{pmatrix}$ has $ad - bc = 1 \neq 0$, so $A^{-1} = \begin{pmatrix} 3 & -1 \\ -5 & 2 \end{pmatrix}$.

---

**Boolean matrices**

A Boolean (bit) matrix is an $m \times n$ matrix whose entries are all 0 or 1.

**Join and meet** (A and B must be the same size)

- Join $A \vee B = [c_{ij}]$: $c_{ij} = 1$ if $a_{ij} = 1$ **or** $b_{ij} = 1$, otherwise 0.
- Meet $A \wedge B = [d_{ij}]$: $d_{ij} = 1$ if $a_{ij} = 1$ **and** $b_{ij} = 1$, otherwise 0.

These compare entries instead of adding them.

**Example:** $A = \begin{pmatrix} 1&0&1 \\ 0&1&1 \\ 1&1&0 \\ 0&0&0 \end{pmatrix}$, $B = \begin{pmatrix} 1&1&0 \\ 1&0&1 \\ 0&0&1 \\ 1&1&0 \end{pmatrix}$

$A \vee B = \begin{pmatrix} 1&1&1 \\ 1&1&1 \\ 1&1&1 \\ 1&1&0 \end{pmatrix}$, $A \wedge B = \begin{pmatrix} 1&0&0 \\ 0&0&1 \\ 0&0&0 \\ 0&0&0 \end{pmatrix}$

**Boolean product** ($A$ is $m \times p$, $B$ is $p \times n$, result is $m \times n$)

$c_{ij} = 1$ if $a_{ik} = 1$ and $b_{kj} = 1$ for **some** $k$, otherwise 0.

To find $c_{ij}$, put row $i$ of A beside column $j$ of B. If any pair of corresponding entries is (1, 1), then $c_{ij} = 1$. Otherwise $c_{ij} = 0$.

**Example:** $A = \begin{pmatrix} 1&1&0 \\ 0&1&0 \\ 1&1&0 \\ 0&0&1 \end{pmatrix}$, $B = \begin{pmatrix} 1&0&0&0 \\ 0&1&1&0 \\ 1&0&1&1 \end{pmatrix}$

$A \odot B = \begin{pmatrix} 1&1&1&0 \\ 0&1&1&0 \\ 1&1&1&0 \\ 1&0&1&1 \end{pmatrix}$

**Theorem 5** (properties)

1. Commutative: $A \vee B = B \vee A$, $A \wedge B = B \wedge A$
2. Associative: $(A \vee B) \vee C = A \vee (B \vee C)$, and likewise for $\wedge$
3. Distributive: $A \wedge (B \vee C) = (A \wedge B) \vee (A \wedge C)$, and $A \vee (B \wedge C) = (A \vee B) \wedge (A \vee C)$
4. The Boolean product is associative: $(A \odot B) \odot C = A \odot (B \odot C)$
