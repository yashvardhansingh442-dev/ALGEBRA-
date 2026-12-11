# Gaussian Elimination Is Not Optimal, Revisited: Study Notes

**Author:** Hugo Daniel Macedo (DTU Compute, Technical University of Denmark; PUC-Rio, Brazil)
**Published in:** Journal of Logical and Algebraic Methods in Programming, Vol. 85, No. 5 (Part 2), 2016, pp. 999-1010
**DOI:** 10.1016/j.jlamp.2016.06.003
**Keywords:** tensor product, matrix multiplication, category theory

> **Note on the file name:** the PDF you uploaded was named `straseen1969.pdf`, but it is **not** Strassen's 1969 paper. It is a 2016 paper that reinterprets Strassen's one (*Gaussian elimination is not optimal*, Numerische Mathematik 13, 1969, pp. 354-356). If you want notes on the original, they should go in a separate file.

**Where it fits in your reading list:** This is a companion to item 12 of the first list (Strassen, 1969). Strassen's paper gives the algorithm; this one asks *what matrix multiplication looks like as a single matrix equation* and then re-derives both the naive algorithm and Strassen's from it. It sits between **linear algebra**, **category theory** and **algorithm design**, so it connects to your linear algebra and symbolic-engine work more than to numerical code.

> These notes are my own explanation, not a copy or section-by-section walkthrough of the paper. For exact statements, numbering of equations and the long lists of elementary operations, read the original.

---

## 0. One-Paragraph Summary

Matrix multiplication is a bilinear map, and the universal property of the tensor product says every bilinear map factors through a **linear** map. A linear map between finite-dimensional spaces is a matrix, so Macedo asks: *what is that matrix?* After vectorizing the inputs (turning matrices into long vectors) he gets a clean formula: the vectorized product equals a fixed matrix **σ** times the **tensor (Kronecker) product** of the two vectorized inputs. Once multiplication is written as a product of two matrices, you can rewrite it using ordinary linear algebra. Inserting elementary row/column operations (the building blocks of **Gaussian elimination**) into this product turns it into the **naive algorithm**, and a different choice of operations gives **Strassen's algorithm**. That is the paper's explanation of the old title: the naive algorithm literally *is* a Gaussian elimination step sequence, and since the naive algorithm isn't optimal, "Gaussian elimination is not optimal."

---

## 1. The Core Question

### 1.1 The setup
- **Matrix-matrix multiplication (MMM)** takes `A` (m×q) and `B` (q×n) to `C = AB` (m×n).
- It is **bilinear**: linear in `A` for fixed `B`, and linear in `B` for fixed `A`.
- **Universal property of the tensor product:** every bilinear map `β: V × W → X` equals a unique linear map `σ: V ⊗ W → X` applied after the standard embedding `ρ: V × W → V ⊗ W`.

### 1.2 The question the paper asks
If `σ` is linear, it has a matrix. **What is the matrix involved in matrix multiplication?** And, by analogy with a function that composes functions, **is there a matrix that multiplies matrices?**

### 1.3 Why it's not immediate
A matrix on the left can change the number of **rows** of what it multiplies but never the number of **columns**. Multiplying `m×n` by `n×p` must produce `m×p`, so a single left-multiplication can't do it directly on the matrices themselves. The fix is to first **vectorize** the inputs (flatten each matrix into one column vector), which removes the column problem.

---

## 2. The Main Formula

After vectorizing (row by row) and using the tensor/Kronecker product, the paper factors MMM as:

> **vec(A · B) = σ · ( vec A ⊗ vec B )**

- `vec A ⊗ vec B` contains **every product `a_ij · b_kl`** of an entry of `A` with an entry of `B`. It needs only element-wise multiplications, no matrix multiplication.
- `σ` is a fixed **0/1 matrix** that just **adds up the right products**. For `2×2` matrices it is `4 × 16`.
- So the formula moves all the "real" multiplication into the right factor and leaves `σ` as a simple selector/adder.

The paper then stresses a limit: this `σ` doesn't behave like a generic "multiply matrices" operation, because the tensor embedding on the right depends on the inputs themselves.

---

## 3. Background Machinery (Brief)

| Concept | Role in the paper |
|---|---|
| **Category of matrices (Mat_K)** | Objects are natural numbers, morphisms are matrices; composition is matrix product |
| **Biproducts** | Projections `π` and injections `i` with `π₁i₁ = id`, `π₂i₂ = id`, `i₁π₁ + i₂π₂ = id`; they express **blocked matrices** (stacking and juxtaposition) |
| **Converse** | Transpose in matrix form; projections and injections are converses of each other |
| **Vectorization** | `vec` and `unvec` form an isomorphism between m×n matrices and vectors of length m·n |
| **Not closed** | With the direct sum `⊕` as the monoidal structure, the category has **no exponentials**, so it is not Cartesian closed (and not a model of λ-calculus); the tensor with vectorization is needed to get "function-like" behavior |

### 3.1 Why no exponential with ⊕ (short version)
Partially applying a matrix to its first block of input would give a map of the form "`R₁N₁` + `R₂N₂`", with the first term constant in `N₂`. That is **affine, not linear**, unless `R₁ = 0`. So the construction can't stay inside linear maps.

---

## 4. Gaussian Elimination as Biproduct Algebra

### 4.1 Elementary matrices
Gaussian elimination can be written as multiplying by **elementary matrices**:

| Operation | Elementary matrix |
|---|---|
| **Row switching** | Built from the injections `i₁`, `i₂` in swapped order |
| **Row addition** (add a multiple of one row to another) | Built from a *different* biproduct, using vectors like `(1, α)` and `(0, 1)` |

Their invertibility can be proved purely by rewriting with the biproduct identities, and for row switching the inverse is simply the **converse**.

### 4.2 Elimination on columns and on rows
- A sequence `⋈` of elementary operations followed by the reversed sequence gives the **identity**.
- Applying the sequence **on the right** of a matrix performs elimination on its **columns**.
- Applying it **on the left** performs elimination on its **rows**.

This is the trick: insert `(sequence) · (reversed sequence) = id` between `σ` and `vec A ⊗ vec B`. Then eliminate columns of `σ` and rows of the tensor, without changing the product.

---

## 5. Two Derivations

### 5.1 The naive algorithm
Starting from `σ · (vec A ⊗ vec B)`, insert a particular sequence of elementary operations. Afterwards:

- `σ`, after column elimination, becomes a **plain projection** (it only selects entries, no arithmetic).
- The tensor vector, after row elimination, holds the **naive computation** (the sums of products) in the part that the projection picks out.

So the naive algorithm for `2×2` is `π₁ · (vec A ⊗ vec B)` after row-eliminating the tensor. That's the sense in which **GE "is" the naive algorithm**, which uses 8 multiplications for `2×2`.

### 5.2 Strassen's algorithm
Strassen's algorithm needs only **7 multiplications** for `2×2`:

| Quantity | Formula |
|---|---|
| M1 | (A11 + A22)(B11 + B22) |
| M2 | (A21 + A22) B11 |
| M3 | A11 (B12 − B22) |
| M4 | A22 (B21 − B11) |
| M5 | (A11 + A12) B22 |
| M6 | (A21 − A11)(B11 + B12) |
| M7 | (A12 − A22)(B21 + B22) |

and then `C11 = M1 + M4 − M5 + M7`, `C12 = M3 + M5`, `C21 = M2 + M4`, `C22 = M1 − M2 + M3 + M6`.

In Macedo's encoding it has the **same shape** as the naive derivation but with a **different** sequence of elementary operations, split into a "divide" phase (computing the `M_j`) and a "conquer" phase (summing them). He notes two oddities of his formulation: the **order** in which the `M_j` are computed matters, and one of the rearrangement steps is **redundant**.

---

## 6. How to Read the Paper's Claim (and Its Limits)

- **What it supports:** the naive algorithm can be obtained by elimination on `σ` and the tensor, so there is a real, explicit link between the two ideas.
- **What it admits:** Strassen's original paper doesn't actually explain its own title, and the connection here is an **interpretation**, not something Strassen stated.
- **Interpretive, not a theorem:** the sentence "GE is not optimal" is best read as a **neat reading** of the derivation, not as a formal result about Gaussian elimination as a linear-system solver. GE for solving `Ax = b` is a different use.
- **Future work it proposes:** use the same setting to study other algorithms and possibly to search for optimal algorithms or lower bounds (it mentions the belief that MMM is in Ω(n²)).

---

## 7. Code: Checking the Key Facts Yourself

This is my own illustration (tested) of the paper's main formula and of Strassen's algorithm in matrix form.

```python
import numpy as np
rng = np.random.default_rng(0)
A, B = rng.integers(-5, 6, (2, 2)), rng.integers(-5, 6, (2, 2))
m = n = p = 2

# --- sigma: 4 x 16, with vec(AB) = sigma @ kron(vec A, vec B) (row-major vec) ---
sigma = np.zeros((m * p, (m * n) * (n * p)), dtype=int)
for i in range(m):
    for k in range(p):
        for j in range(n):
            a_idx, b_idx = i * n + j, j * p + k
            sigma[i * p + k, a_idx * (n * p) + b_idx] = 1

vecA, vecB = A.reshape(-1), B.reshape(-1)
print(np.array_equal(sigma @ np.kron(vecA, vecB), (A @ B).reshape(-1)))   # True

# --- Strassen as three matrices: vec C = W @ ((U vecA) * (V vecB)) ---
# vec order: [11, 12, 21, 22]
U = np.array([[1,0,0,1],[0,0,1,1],[1,0,0,0],[0,0,0,1],[1,1,0,0],[-1,0,1,0],[0,1,0,-1]])
V = np.array([[1,0,0,1],[1,0,0,0],[0,1,0,-1],[-1,0,1,0],[0,0,0,1],[1,1,0,0],[0,0,1,1]])
W = np.array([[1,0,0,1,-1,0,1],[0,0,1,0,1,0,0],[0,1,0,1,0,0,0],[1,-1,1,0,0,1,0]])
print(np.array_equal(W @ ((U @ vecA) * (V @ vecB)), (A @ B).reshape(-1)))  # True
```

The second block is a standard **bilinear-algorithm view** of Strassen (7 products, `U` and `V` form the sums fed to each product, `W` combines them). It is my own illustration and is not the exact elementary-matrix sequence from the paper.

**Suggested exercises:**
1. Build `σ` for `3×3` matrices (it will be `9 × 81`) and check the formula on random inputs.
2. Count how many nonzero entries each row of `σ` has and relate it to the number of multiplications in the naive algorithm.
3. Write the elementary matrices `E_{i,j}(α)` for a `4×4` case and verify that a sequence times its reverse-inverse sequence is the identity.
4. Use Strassen recursively on `4×4` and `8×8` matrices (blocks instead of numbers) and count multiplications; compare with `n^2.807`.

---

## 8. Reading Order for the Background

| Order | Topic | You learn |
|---|---|---|
| 1 | Linear algebra: Kronecker product and vectorization | The `vec A ⊗ vec B` object |
| 2 | Strassen (1969) | The 7-multiplication algorithm itself |
| 3 | Elementary matrices and Gaussian elimination | The operations the paper inserts |
| 4 | Basic category theory (objects, morphisms, universal properties) | The language of the derivation |
| 5 | Macedo and Oliveira, *Typing linear algebra* (2013) | The biproduct framework the paper builds on |
| 6 | **Macedo (2016)** | **MMM as σ · (vec A ⊗ vec B), and GE inside it** |

**Natural next papers:** Strassen's original; then work on tensor rank and fast matrix multiplication (Coppersmith-Winograd and later improvements).

---

*Notes prepared from H. D. Macedo, "Gaussian elimination is not optimal, revisited," J. Log. Algebr. Methods Program. 85(5, Part 2), 2016, 999-1010 (DTU Orbit peer-reviewed version). The paper is protected by copyright; these notes are an original summary and explanation, and the code in Section 7 is my own illustration, not code from the paper. Check exact statements and equation numbers against the original before citing.*
