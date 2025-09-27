# Determinant
## Explanation
The determinant is a single value composed of all the elements in a matrix. The determinant tells you got the matrix *scales space* (selon chatGPT), meaning the rate of growth of the matrix transformation (from the scalar) and it's direction (from the sign).

It is useful for:
1. [[simultaneous linear equations#Rules|Solving systems of linear equations]]
2. [[adjugate#Using the Adjugate to Find the Matrix Inverse|Finding the inverse of a matrix]]
3. Area and volume calculations
4. Geometry transformations
5. Eigenvalues and eigenvectors
6. Differential equations and Control systems
## Finding the Determinant
### Of a 2x2 Matrix
$$
A
=
\begin{vmatrix}
a_{1} & a_{2} \\
b_{1} & b_{2}
\end{vmatrix}
$$
$$D(A)=a_{1}b_{2} - a_{2}b_{1}$$
### Of a 3x3 Matrix
$$
A
=
\begin{vmatrix}
a_{1} & a_{2} & a_{3} \\
b_{1} & b_{2} & b_{3} \\
c_{1} & c_{2} & c_{3}
\end{vmatrix}
$$
$$
\begin{vmatrix}
a_{1} & - & - \\
- & b_{2} & b_{3} \\
- & c_{2} & c_{3}
\end{vmatrix}
:
A_{1}
=
\begin{vmatrix}
b_{2} & b_{3} \\
c_{2} & c_{3}
\end{vmatrix}
$$
$$
\begin{vmatrix}
- & a_{2} & a_{3} \\
b_{1} & - & - \\
- & c_{2} & c_{3}
\end{vmatrix}
:
A_{2}
=
\begin{vmatrix}
a_{2} & a_{3} \\
c_{2} & c_{3}
\end{vmatrix}
$$
$$
\begin{vmatrix}
- & a_{2} & a_{3} \\
- & b_{2} & b_{3} \\
c_{1} & - & -
\end{vmatrix}
:
A_{3}
=
\begin{vmatrix}
a_{2} & a_{3} \\
b_{2} & b_{3}
\end{vmatrix}
$$
$$D(A)=a_{1}D(A_{1})-b_{1}D(A_{2})+c_{1}D(A_{3})$$
### In Higher Dimensions
You have to repeat this process, reducing the matrix to be smaller dimensions with each iteration until you reach 2x2 matrices that you can actually compute. Pray that you never have to do this by hand.
## Convenient rules to remember:
1. If every element in the *i*th or *j*th column is equal to 0, then:
$$D(A)=|A|=0$$
2. if one row or column in a matrix is equal to another row or column in a matrix, then:
$$D(A)=|A|=0$$

## Communicability
$$|AB|=|A||B|$$
