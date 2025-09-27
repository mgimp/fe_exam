# Cofactor 
## Explanation
- The cofactor is the [[#Signed]] [[#Minor]] of a matrix [[#Element]].
- It's used in computing the [[determinant]] of a matrix and in finding its [[inverse]].
$$
C_{ij}=(-1)^{i+j}\cdot M_{ij}
$$
## Element
This simply refers to a particular value in the matrix.
## Signed
Meaning positive or negative according to the following equation:
$$
(-1)^{i+j}
$$
for the *ij*th element, or, more easily pictured, according to the elements position in the following matrix:
$$
\begin{vmatrix}
+1 & -1 & +1 \\
-1 & +1 & -1 \\
+1 & -1 & +1
\end{vmatrix}
$$
## Sub-matrix
The *ij* sub-matrix is created by removing the *i*th row and *j*th column from the original matrix. 
ex: 
$$
A
=
\begin{vmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{vmatrix}
$$
$$
A_{12}
=
\begin{vmatrix}
a_{21} & a_{23} \\
a_{31} & a_{33}
\end{vmatrix}
$$
with the 1st (*i*th) row removed as well as the 2nd (*j*th) column.
## Minor
Meaning the *detriment of the ij [[#Sub-matrix]]*.
$$
M_{ij}=D(A_{ij})
$$
