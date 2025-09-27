# Inverse
## Explanation
The inverse is the matrix that, when multiplied against the matrix of which we've taken the inverse, produces the [[identity matrix]].
$$AA^{-1}=A^{-1}A=I$$
## Finding the Inverse Matrix
### Method 1
$$
A
=
\begin{vmatrix}
a_{11} & ... & a_{1n} \\
... & \cdot & ... \\
a_{n1} & ... & a_{nn}
\end{vmatrix}
$$
1. 
$$
if 
\space
D(A) \neq 0
\space
then
:
$$
2. Compute the [[adjugate]] matrix
3. Multiply the [[adjugate]] matrix by:
$$
\frac {1} {D(A)}
$$
$$A^{-1} = \frac {1} {D(A)} adj(A)$$
### Method 2
1. Augment the matrix with the [[identity matrix]]:
$$[A|I]$$
2. Perform row operations to turn the left side into the identity matrix
3. The right side becomes the inverse matrix
