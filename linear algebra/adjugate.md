---
aliases:
  - adjoint
---
# Adjugate
Explanation
- The matrix produced when you replace every element in a matrix by it's [[cofactor]], then transpose that matrix.
- This is used to find the [[inverse]] of a **square matrix**.
## Using the Adjugate to Find the Matrix [[Inverse]]
$$A^{-1}= \frac {1}{D(A)} \cdot adj(A)$$
1. The matrix:
$$
A
=
\begin{vmatrix}
a & b \\
c & d
\end{vmatrix}
$$
2. Taking the [[determinant]]:
$$D(A)=ad-bc$$
3. Finding the [[cofactor]]:
$$
C_{11} = (-1)^{1+1} \cdot M_{11} = +1 \cdot d
$$
$$...$$
4. Assembling the [[cofactor]] matrix:
$$
A_{C}
=
\begin{vmatrix}
+d & -b \\
-c & +a
\end{vmatrix}
$$
5. Finding the adjugate matrix:
$$
adj(A) 
= 
A_{C}^{T}
=
\begin{vmatrix}
d & -c \\
-b & a
\end{vmatrix}
$$
6. Thus, the matrix [[inverse]]:
$$
A^{-1}
=
\frac {1}{ad-bc}
\cdot
\begin{vmatrix}
d & -c \\
-b & a
\end{vmatrix}
$$