# Triple Product



## Scalar Triple Product

The **scalar triple product** (also called the **mixed product**, **box product**, <br>
or **triple scalar product**) is defined as the **dot product** of one of the vectors with <br>
the **cross product** of the other two.

Let $`a`$, $`b`$, $`c`$ are vectors, then $`\mathbf{a}\cdot(\mathbf{b}\times \mathbf{c})`$ is **scalar triple product**.

### Property

#### $`a \cdot (b \times c) = b \cdot (c \times a) = c \cdot (a \times b)`$ 
The scalar triple product is unchanged under a **circular shift** of its three operands $`(a, b, c)`$:
$`a \cdot (b \times c) = b \cdot (c \times a) = c \cdot (a \times b)`$

#### $`a \cdot (b \times c) = (a \times b) \cdot c`$
Swapping the positions of the operators without re-ordering the operands leaves <br>
the triple product unchanged. 

#### Swapping any two of the three operands negates the triple product. 
$`a \cdot (b \times c) = -a \cdot (c \times b) = -b \cdot (a \times c) = -c \cdot (b \times a)`$

#### If $`a \cdot (b \times c) = 0`$, then $`a`$, $`b`$, and $`c`$ coplanar
If the scalar triple product is equal to zero, then the three vectors a, b, and c are **coplanar**, <br>
since the parallelepiped defined by them would be flat and have no volume.

#### Any two vectors in the scalar triple product are equal, then its value is zero:

$`{\displaystyle \mathbf {a} \cdot (\mathbf {a} \times \mathbf {b} )=\mathbf {a} \cdot (\mathbf {b} \times \mathbf {a} )=\mathbf {a} \cdot (\mathbf {b} \times \mathbf {b} )=\mathbf {b} \cdot (\mathbf {a} \times \mathbf {a} )=0}`$

#### ????

$`{\displaystyle (\mathbf {a} \cdot (\mathbf {b} \times \mathbf {c} ))\,\mathbf {a} =(\mathbf {a} \times \mathbf {b} )\times (\mathbf {a} \times \mathbf {c} )}`$

#### The ratio of the triple product and the product of the three vector norms is known as a **polar sine**:


## Vector triple product


## Difference between Vector Triple Product and Scalar Triple Product

The main difference is their output: the scalar triple product produces a **single number** (a scalar), <br>
while the vector triple product produces a **new 3D vector**.

### Side-by-Side Comparison 

|Feature|Scalar Triple Product|Vector Triple Product|
|-|-|-|
|Formula|$`a \cdot (b \times c)`$ |$`a \times (b \times c)`$|
|Operations Used|One dot product and one cross product|Two cross products|
|Output Type|Scalar (real number)|Vector (in $`\mathbb{R}^{3}`$⁠)|
|Geometric Meaning|Signed volume of the parallelepiped formed by $`a`$⁠, $`b`$⁠, and $`c`$|⁠A vector lying in the plane of $`b`$⁠ and $`c`$⁠, perpendicular to $`a`$|
|⁠Computation Rule|Determinant of a $`3 \times 3`$ matrix: $`\det \begin{bmatrix} a & b & c \end{bmatrix}`$|BAC-CAB rule: $`b(a \cdot c) - c(a \cdot b)`$|
|Order & Grouping|Cyclic shifts leave it unchanged: $`a \cdot (b \times c) = b \cdot (c \times a)`$|Not associative: $`a \times (b \times c) \neq (a \times b) \times c`$|

### Key Takeaways

- When it equals zero:
   - **The scalar triple product** is $`0`$⁠ when all three vectors lie on the same flat plane (coplanar), <br>
     making the volume of the box zero.
   - **The vector triple product** is $`0`$⁠ when $`b`$⁠ and $`c`$⁠ are parallel ($`b \times c = 0`$), or <br>
     when $`a`$⁠ is perpendicular to the plane containing $`b`$⁠ and $`c`$⁠.
- Robotics & Physics Example:
   - You see the **vector triple product** in rigid-body kinematics when computing **centripetal**(向心的) <br>
     acceleration: $`a_c = \omega \times (\omega \times r)`$. Applying the **BAC-CAB rule** expands this <br>
     to $`\omega(\omega \cdot r) - r(\omega \cdot \omega)`$, which simplifies to $`-\Vert\omega\Vert^2 r`$ <br>
     when $`\omega \perp r`$. 











## Reference
1. [Triple product](https://en.wikipedia.org/wiki/Triple_product)
2. [Scalar Triple Product](https://mathworld.wolfram.com/ScalarTripleProduct.html)
