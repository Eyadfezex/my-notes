# Chapter 1

## 1.5 - Matrices

A matrix is an array of numbers arranged in m horizontal rows and n vertical columns.

We say that A is m × n. If m = n, we call it a square matrix.

**Examples**

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}$$

A has 2 rows and 3 columns, so it is a 2 × 3 matrix (not square).

$$B = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$$

B has 2 rows and 2 columns, so m = n and it is a 2 × 2 square matrix.

---

A diagonal matrix is a square matrix in which every entry off the main diagonal is zero (a_ij = 0 for i ≠ j).

**Examples**

$$D = \begin{pmatrix} 5 & 0 & 0 \\ 0 & -2 & 0 \\ 0 & 0 & 7 \end{pmatrix}$$

D is diagonal: only a₁₁, a₂₂, a₃₃ are nonzero.

$$E = \begin{pmatrix} 5 & 1 & 0 \\ 0 & -2 & 0 \\ 0 & 0 & 7 \end{pmatrix}$$

E is NOT diagonal, because a₁₂ = 1 is off the diagonal and nonzero.

---

The sum of A and B is defined only when A and B have the same number of rows and columns. We add corresponding entries.

**Example (defined)**

$$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} + \begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} = \begin{pmatrix} 1+5 & 2+6 \\ 3+7 & 4+8 \end{pmatrix} = \begin{pmatrix} 6 & 8 \\ 10 & 12 \end{pmatrix}$$

**Example (not defined)**

A 2 × 2 matrix plus a 2 × 3 matrix is undefined, because the sizes differ.

---

To multiply A and B, we select row i of A and column j of B, multiply corresponding entries, and add all the products. This gives entry (i, j) of AB.

The product AB is defined only when the number of columns of A equals the number of rows of B.

**Example 1 (2 × 2 times 2 × 2)**

$$\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} \begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} = \begin{pmatrix} 1\cdot5+2\cdot7 & 1\cdot6+2\cdot8 \\ 3\cdot5+4\cdot7 & 3\cdot6+4\cdot8 \end{pmatrix} = \begin{pmatrix} 19 & 22 \\ 43 & 50 \end{pmatrix}$$

**Example 2 (2 × 3 times 3 × 2 gives 2 × 2)**

$$\begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 2 & 1 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 1\cdot1+2\cdot2+3\cdot0 & 1\cdot0+2\cdot1+3\cdot3 \\ 4\cdot1+5\cdot2+6\cdot0 & 4\cdot0+5\cdot1+6\cdot3 \end{pmatrix} = \begin{pmatrix} 5 & 11 \\ 14 & 23 \end{pmatrix}$$

Here the inner sizes match (3 and 3), and the outer sizes (2 and 2) give the size of the result.

**Note: order matters.** In general AB ≠ BA. Using the matrices from Example 1 in reverse order:

$$\begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix} \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix} = \begin{pmatrix} 23 & 34 \\ 31 & 46 \end{pmatrix} \neq \begin{pmatrix} 19 & 22 \\ 43 & 50 \end{pmatrix}$$

**Properties of matrix multiplication**

If A is m × p and B is p × n, then AB is defined and is m × n.

What about BA? B is p × n and A is m × p, so BA is defined only when n = m. There are four cases:

1. **BA is not defined** (when n ≠ m).
2. **BA is defined but has a different size than AB** (when n = m but p ≠ m). Then AB is m × m and BA is p × p, so AB ≠ BA.
3. **AB and BA have the same size but are not equal** (when m = n = p).
4. **AB = BA** (this happens only in special cases).

**Example for case 1** (BA not defined)

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}\ (2 \times 3), \quad B = \begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix}\ (3 \times 1)$$

$$AB = \begin{pmatrix} 1+0+6 \\ 4+0+12 \end{pmatrix} = \begin{pmatrix} 7 \\ 16 \end{pmatrix}\ (2 \times 1)$$

BA would be (3 × 1)(2 × 3). Since 1 ≠ 2, BA is not defined.

**Example for case 2** (different sizes)

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}\ (2 \times 3), \quad B = \begin{pmatrix} 1 & 0 \\ 2 & 1 \\ 0 & 3 \end{pmatrix}\ (3 \times 2)$$

$$AB = \begin{pmatrix} 5 & 11 \\ 14 & 23 \end{pmatrix}\ (2 \times 2), \quad BA = \begin{pmatrix} 1 & 2 & 3 \\ 6 & 9 & 12 \\ 12 & 15 & 18 \end{pmatrix}\ (3 \times 3)$$

AB is 2 × 2 and BA is 3 × 3, so they cannot be equal.

**Example for case 3** (same size, not equal)

$$A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}, \quad B = \begin{pmatrix} 5 & 6 \\ 7 & 8 \end{pmatrix}$$

$$AB = \begin{pmatrix} 19 & 22 \\ 43 & 50 \end{pmatrix}, \quad BA = \begin{pmatrix} 23 & 34 \\ 31 & 46 \end{pmatrix}$$

Both are 2 × 2, but AB ≠ BA.

**Example for case 4** (AB = BA)

$$A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}, \quad B = \begin{pmatrix} 3 & 4 \\ 4 & 3 \end{pmatrix}$$

$$AB = \begin{pmatrix} 11 & 10 \\ 10 & 11 \end{pmatrix} = BA$$

When AB = BA, we say A and B **commute**. Two common examples are any square matrix with the identity matrix (AI = IA = A), and any two diagonal matrices of the same size.
