# Simultaneous Linear Equations
## Explanation
This is a method of breaking down linear equations into an extremely useful matrix form.
$$
a_{11}x_{1} + a_{12}x_{2} = b_{1} 
$$
$$
a_{21}x_{1} + a_{23}x_{2} = b_{2}
$$
$$
\begin{vmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{vmatrix} 
\begin{vmatrix}
x_{1} \\
x{2}
\end{vmatrix} = 
\begin{vmatrix}
b_{1} \\
b_{2}
\end{vmatrix} : 
AX=B
$$
## Linear Equations
Linear equations are lines and not curves. A parabola, for example, is not linear. This means that higher-dimension matrices consist first of lines, then planes, then 3-dimensional objects, and quickly into incomprehensible territory for the human brain.
#### Example of a 3X3 linear matrix
$$
\begin{vmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{vmatrix} 
\begin{vmatrix}
x \\
y \\
z
\end{vmatrix} = 
\begin{vmatrix}
b_{1} \\
b_{2} \\
b_{3}
\end{vmatrix}
:
\begin{aligned}
a_{11}x + a_{12}y + a_{13}z &= b_1 \\
a_{21}x + a_{22}y + a_{23}z &= b_2 \\
a_{31}x + a_{32}y + a_{33}z &= b_3 \\
\end{aligned}
$$
## Rules

|               | $$D(B)=0$$                                              | $$D(B)\neq0$$                                              |
| ------------- | ------------------------------------------------------- | ---------------------------------------------------------- |
| $$D(A)=0$$    | Infinite solutions (overlapping lines/planes/equations) | Infinite solutions or no solution                          |
| $$D(A)\neq0$$ | Trivial solution only (xi = 0)                          | Unique, non-0 solution (all equations intersect somewhere) |
## Cramer's Rule
One can find the solution by using the detriment of the coefficient matrix as the dividend of a sub-matrix created by replacing rows with the constant matrix.
$$
x_{1} = \frac {D(A_{1})} {D(A)}, \space x_{2} = \frac {D(A_{2})} {D(A)}, \space x_{3} = \frac {D(A_{3})} {D(A)}
$$
$$for$$
$$
\begin{vmatrix}
a_{11} & a_{12} & a_{13} \\
a_{21} & a_{22} & a_{23} \\
a_{31} & a_{32} & a_{33}
\end{vmatrix} 
\begin{vmatrix}
x \\
y \\
z
\end{vmatrix} = 
\begin{vmatrix}
b_{1} \\
b_{2} \\
b_{3}
\end{vmatrix}
:
\begin{aligned}
a_{11}x + a_{12}y + a_{13}z &= b_1 \\
a_{21}x + a_{22}y + a_{23}z &= b_2 \\
a_{31}x + a_{32}y + a_{33}z &= b_3 \\
\end{aligned}
$$
$$with$$
$$
A_{1}
=
\begin{vmatrix}
b_{1} & a_{12} & a_{13} \\
b_{2} & a_{22} & a_{23} \\
b_{3} & a_{32} & a_{33}
\end{vmatrix}
, \space
A_{2}
=
\begin{vmatrix}
a_{11} & b_{1} & a_{13} \\
a_{21} & b_{2} & a_{23} \\
a_{31} & b_{3} & a_{33}
\end{vmatrix}
, \space
A_{3}
=
\begin{vmatrix}
a_{11} & a_{12} & b_{1} \\
a_{21} & a_{22} & b_{2} \\
a_{31} & a_{32} & b_{3}
\end{vmatrix}
$$
