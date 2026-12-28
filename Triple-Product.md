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


## Vector Triple Product

The **vector triple product** is **the cross product of one vector with the cross product of two other vectors**,
written as $`\mathbf{a} \times (\mathbf{b} \times \mathbf{c})`$ or $`(\mathbf{a} \times \mathbf{b}) \times \mathbf{c}`$. Unlike the **scalar triple product** $`\mathbf{a} \cdot (\mathbf{b} \times \mathbf{c})`$, which 
**outputs a single number** (volume), the **vector triple product** outputs a **3D vector**. 

### Key Properties

- **Resulting Direction**: The output vector $`\mathbf{a} \times (\mathbf{b} \times \mathbf{c})`$ always lies
  in the plane spanned by $`\mathbf{b}\]⁠ and \[\mathbf{c}`$⁠. Because $`\mathbf{b} \times \mathbf{c}`$ is
  perpendicular to that plane, taking another cross product rotates the result back into the plane.
- **Non-Associativity**: Parentheses are essential because changing the grouping changes the plane the result
  lies in: <br>
  $`\mathbf{a}\times (\mathbf{b}\times \mathbf{c})\ne (\mathbf{a}\times \mathbf{b})\times \mathbf{c}`$
- **Expansion** (**BAC-CAB Rule**): It simplifies into a linear combination of the vectors inside the
  parentheses: <br>
  $`\mathbf{a}\times (\mathbf{b}\times \mathbf{c})=\mathbf{b}(\mathbf{a}\cdot \mathbf{c})-\mathbf{c}(\mathbf{a}\cdot \mathbf{b})`$



### A 3D visual diagram showing how $`\mathbf{a} \times (\mathbf{b} \times \mathbf{c})`$ projects back into the $`\mathbf{b}`$⁠-$`\mathbf{c}`$ plane

<img width="1134" height="1185" alt="image" src="https://github.com/user-attachments/assets/93afa393-c6bd-497a-a3d2-53da00a49aa0" />

#### How the Two-Step Projection Works

##### Step 1 — Leave the Plane ($`\mathbf{b} \times \mathbf{c}`$):

Vectors $`\mathbf{b} = (2, 0, 0)`$ and $`\mathbf{c} = (1, 2, 0)`$ both have $`z = 0`$, so they define the horizontal 
$`xy`$-plane. Taking their cross product produces a normal vector strictly perpendicular to that plane: <br>

$`\mathbf{b}\times \mathbf{c}=(0,0,4)`$

##### Step 2 — Return to the Plane ($`\mathbf{a} \times (\mathbf{b} \times \mathbf{c})`$):

Any vector crossed with the normal vector $`(0, 0, 4)`$ must be perpendicular to the $`z`$⁠-axis, forcing its 
$`z`$⁠-component back to $`0`$⁠. Crossing $`\mathbf{a} = (1, 1, 2)`$ with $`(0, 0, 4)`$ gives: <br>

$`\mathbf{a}\times (\mathbf{b}\times \mathbf{c})=(1,1,2)\times (0,0,4)=(4,-4,0)`$

##### Verification via BAC-CAB:

The result $`(4, -4, 0)`$ is a direct linear combination of $`\mathbf{b}`$ and $`\mathbf{c}`$⁠ within 
the $`z = 0`$ plane: <br>

$`\mathbf{b}(\mathbf{a}\cdot \mathbf{c})-\mathbf{c}(\mathbf{a}\cdot \mathbf{b})=(2,0,0)(3)-(1,2,0)(2)=(6,0,0)-(2,4,0)=(4,-4,0)`$











## Proof: $`(a \cdot (b \times c)) a = (a \times b) \times (a \times c)`$

To prove $`(a \cdot (b \times c)) a = (a \times b) \times (a \times c)`$, apply the **vector triple product** <br>
("BAC-CAB") rule to the right-hand side.

### Algebraic Proof

- Recall the **vector triple product identity**(): <br>
  For any three vectors $`u, v, w \in \mathbb{R}^3`$: <br>
  $`u\times (v\times w)=v(u\cdot w)-w(u\cdot v)`$
- **Group the right-hand side to match this pattern**: <br>
  Let $`u = (a \times b)`$, $`v = a`$, and $`w = c`$: <br>
  $`(a\times b)\times (a\times c)=u\times (v\times w)`$
- **Apply the BAC-CAB expansion**: <br>
  $`(a\times b)\times (a\times c)=a\big((a\times b)\cdot c\big)-c\big((a\times b)\cdot a\big)`$
- **Simplify the second term to zero**: <br>
  Because the cross product $`a \times b`$ is perpendicular to $`a`$⁠, their dot product is zero: <br>
  $`(a\times b)\cdot a=0 \implies c\big((a\times b)\cdot a\big)=0`$
- **Apply the scalar triple product identity to the first term**: <br>
  Using the cyclic shift rule $`(a \times b) \cdot c = a \cdot (b \times c)`$ and rearranging the <br>
  scalar multiplier to the front: <br>
  $`a\big((a\times b)\cdot c\big)=\big(a\cdot (b\times c)\big)a`$

Combining these steps gives: $`(a\times b)\times (a\times c)=\big(a\cdot (b\times c)\big)a`$

### Geometric Intuition

- The vector $`a \times b`$ is perpendicular to the plane containing $`a`$⁠ and $`b`$⁠.
- The vector \(a \times c\) is perpendicular to the plane containing $`a`$ and $`c`$.
- Taking the cross product $`(a \times b) \times (a \times c)`$ produces a vector perpendicular to both normal
  vectors, forcing it to lie along the line of intersection of the two planes—which is the direction of vector $`a`$⁠.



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
     acceleration: $`a_c = \omega \times (\omega \times r)`$. Applying the [**BAC-CAB rule**](#vector-triple-product-identity) expands this <br>
     to $`\omega(\omega \cdot r) - r(\omega \cdot \omega)`$, which simplifies to $`-\Vert\omega\Vert^2 r`$ <br>
     when $`\omega \perp r`$. 


## Vector Triple Product Identity

The **vector triple product identity** (commonly known as the **BAC-CAB rule**) expresses the cross product <br>
of a vector with the cross product of two other vectors as a linear combination of the vectors inside <br>
the parentheses:

<img width="275" height="32" alt="" src="https://github.com/user-attachments/assets/639189df-7470-43c3-82c5-e125fe81608f" />


### Key Forms & Properties

- **Standard Form (BAC-CAB)**: <br>
  <img width="275" height="30" alt="" src="https://github.com/user-attachments/assets/d0791c24-3762-4710-a531-ba35d32a0738" />
- **Left-Associated Form**: Because the cross product is **not associative**, parentheses matter: <br>
  <img width="279" height="30" alt="" src="https://github.com/user-attachments/assets/d20a0288-f535-4056-a495-d13a6d016ac8" /> <br>
- **Geometric Meaning**: The resulting vector lies entirely within the plane spanned by $`\mathbf{b}`$⁠ and <br>
  $`\mathbf{c}`$⁠ (since it is perpendicular to $`\mathbf{b} \times \mathbf{c}`$, which is normal to that plane).
- [**Skew-Symmetric Matrix Equivalent**](#proof-of-skew-symmetric-matrix-equivalent): For any unit vector $`\hat{\omega }`$⁠ and vector $`\mathbf{v}`$⁠ in <br>
  $`\mathbb{R}^{3}`$⁠, applying this identity yields the matrix operator relationship: <br>
  <img width="302" height="30" alt="" src="https://github.com/user-attachments/assets/50360a13-bc21-4468-b5fb-591d90520ab9" />

### Proof of Skew-Symmetric Matrix Equivalent

You can prove the matrix operator relationship $`[\hat{\omega}]^2 \mathbf{v} = \hat{\omega} \times (\hat{\omega} \times \mathbf{v}) = (\hat{\omega}\hat{\omega}^T - I)\mathbf{v}`$ in two ways: <br>
directly via the **vector triple product (BAC-CAB rule)** or through explicit $`3 \times 3`$ matrix multiplication.

#### Method 1: Using the Vector Triple Product (Conceptual Proof)

- 1. **Connect the skew-symmetric matrix $`[\hat{\omega}]`$ to the cross product**: <br>
     For any vector $`\hat{\omega} = (\omega_1, \omega_2, \omega_3)^T \in \mathbb{R}^3`$, its skew-symmetric matrix representation $`[\hat{\omega}] \in \mathfrak{so}(3)`$ is defined so that matrix-vector multiplication <br>
     equals the cross product: <br>

     <img width="271" height="30" alt="" src="https://github.com/user-attachments/assets/d08db6de-37f1-499f-b05c-28d7c0663927" />
- 2. **Apply the operator twice**: <br>
     Apply $`\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = \mathbf{b}(\mathbf{a} \cdot \mathbf{c}) - \mathbf{c}(\mathbf{a} \cdot \mathbf{b})`$ with $`\mathbf{a} = \hat{\omega}`$, $`\mathbf{b} = \hat{\omega}`$, and $`\mathbf{c} = \mathbf{v}`$: <br>

     <img width="286" height="36" alt="" src="https://github.com/user-attachments/assets/1dcf1d8c-d90c-4b71-ad53-788cb87e5c74" />
- 3. **Expand using the BAC-CAB rule**: <br>
     Apply $`\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = \mathbf{b}(\mathbf{a} \cdot \mathbf{c}) - \mathbf{c}(\mathbf{a} \cdot \mathbf{b})`$ with $`\mathbf{a} = \hat{\omega}\), \(\mathbf{b} = \hat{\omega}\), and \(\mathbf{c} = \mathbf{v}`$: <br>
     <img width="292" height="32" alt="Screen Shot 2026-12-28 at 14 48 30" src="https://github.com/user-attachments/assets/775998c8-2de8-4911-9a5c-65ec2a96d673" />

- 4. **Convert dot products into matrix transposes**: <br>
  - Since $`\hat{\omega }`$⁠ is a unit vector, $`\hat{\omega} \cdot \hat{\omega} = \Vert\hat{\omega}\Vert^2 = 1`$.
  - In **column-vector notation**, the **scalar dot product** $`\hat{\omega} \cdot \mathbf{v}`$ is written as <br>
    $`\hat{\omega}^T \mathbf{v}`$. Because $`\hat{\omega}^T \mathbf{v}`$ is a scalar, you can move it to the <br>
    right of the vector $`\hat{\omega }`$: <br>
    <img width="392" height="32" alt="" src="https://github.com/user-attachments/assets/b6981952-f764-4ec8-a0bb-f8626514a1f0" />

Since this holds for every vector $`\mathbf{v} \in \mathbb{R}^3`$, the matrices themselves are equal: <br>
$`[\hat{\omega}]^2 = \hat{\omega}\hat{\omega}^T - I`$. 

#### Method 2: Direct $`3 \times 3`$ Matrix Multiplication (Component Proof) 


### Proof of Vector Triple Product Identity



















## Reference
1. [Triple product](https://en.wikipedia.org/wiki/Triple_product)
2. [Scalar Triple Product](https://mathworld.wolfram.com/ScalarTripleProduct.html)
