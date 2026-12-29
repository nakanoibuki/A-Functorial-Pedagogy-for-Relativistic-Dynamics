# A Functorial Pedagogy for Relativistic Dynamics: Uniting Kinematics, Symmetry, and Symplectic Mechanics

> **Status:** Preprint / Manuscript Draft (targeted at *European Journal of Physics*)
>
> **Scope:** Free spin-0 massive ($m > 0$) particle on flat spacetime

## Overview

In advanced undergraduate physics courses, inertial-frame kinematics, spacetime symmetry groups, and Hamiltonian mechanics are typically taught in separate silos, leaving the transition from Newtonian momentum $\mathbf{p} = m\mathbf{v}$ to relativistic momentum $\mathbf{p} = \gamma m\mathbf{v}$ dependent on collision thought experiments or "velocity-dependent mass."

This repository contains a pedagogical paper draft and companion mathematical notes that organize these three pillars around a single **lifting square** connecting four categories:

1. **Kinematics (**$\mathcal{K}$**):** The pair groupoid on the left $G_{\mathrm{kin}}$-torsor $\mathcal{O}$ of inertial coordinate charts (and its velocity-only quotient model $\mathcal{K}_{\mathrm{kin}}$).

2. **Kinematic Symmetry (**$\mathbf{B}G_{\mathrm{kin}}$**):** The 10-dimensional spacetime symmetry group ($\mathrm{Gal}(3)$ or $\mathrm{ISO}^+(1,3)$).

3. **Dynamical Symmetry (**$\mathbf{B}G_{\mathrm{dyn}}$**):** The 11-dimensional Bargmann group $\mathrm{Barg}(3)$ in non-relativistic mechanics versus $\mathrm{ISO}^+(1,3)$ in special relativity.

4. **Dynamics (**$\mathbf{Quant} \xrightarrow{U} \mathbf{Symp}$**):** The prequantum circle-bundle category $\mathbf{Quant}$ and its classical forgetful projection to the symplectic category $\mathbf{Symp}$.

Key results:

* **Structural divide:** Non-relativistic mechanics requires a non-trivial central extension $p: \mathrm{Barg}(3) \to \mathrm{Gal}(3)$ ($H^2(\mathfrak{gal}(3);\mathbb{R}) \cong \mathbb{R}$), detected in $\mathbf{Quant}$ via the fiber phase rotation $e^{-im\zeta/\hbar}$ for $m > 0$ (forming a genuine square). In special relativity, $H^2(\mathfrak{poin}(3);\mathbb{R}) = 0$ eliminates real Lie-algebra central extensions, allowing $G_{\mathrm{dyn}} = G_{\mathrm{kin}} = \mathrm{ISO}^+(1,3)$ for spin-0 particles ($p = \mathrm{id}$, collapsing the square into a triangle).

* **Uniqueness &** $\mathbf{p} = \gamma m\mathbf{v}$**:** Under standard translations and rotations on $T^*\mathbb{R}^3$ (positive-energy branch, fixed $m > 0$), the Poincaré realization $\rho: \mathbf{B}\mathrm{ISO}^+(1,3) \to \mathbf{Symp}$ is unique up to natural isomorphism, yielding $H = \sqrt{\mathbf{p}^2 c^2 + m^2 c^4}$ and $\mathbf{p} = \gamma m\mathbf{v}$ directly from Lie-bracket equivariance.

* **Non-relativistic limit (**$c \to \infty$**):** Separates the 11-dimensional Inönü–Wigner Lie-algebra contraction from the compact-uniform convergence of the induced 10-dimensional classical action maps in $\mathbf{Symp}$.

## 概要（日本語）

本リポジトリは、平坦時空上の自由スピン0有質量粒子（$m > 0$）を題材に、「慣性座標系の運動学（pair groupoid $\mathcal{K}$）」「時空対称性（$\mathbf{B}G_{\mathrm{kin}}$）」「力学的対称性（$\mathbf{B}G_{\mathrm{dyn}}$）」「前量子化／シンプレクティック力学（$\mathbf{Quant} \xrightarrow{U} \mathbf{Symp}$）」の4領域を1枚の持ち上げ四角形（Lifting Diagram）として統一的に記述する教育的論文ドラフトおよび厳密数学ノート、学部生向け導入プリントを収録しています。

## Contents / 収録ファイル

| File | Language | Pages | Description | 
| ----- | ----- | ----- | ----- | 
| `ejp_functorial_relativity_draft.pdf` / `.tex` | English | 12 | Main manuscript draft (12pt, includes worked Example 3.1) | 
| `functorial_relativity_rigorous_notes.pdf` / `.tex` | Japanese | 15 | Full rigorous mathematical companion notes (proofs, completeness, equivariance, $c \to \infty$ hierarchy) | 
| `functorial_relativity_pre_reading_ja.pdf` / `.tex` | Japanese | 2 | A4 double-sided pre-reading handout for physics undergraduates (glossary, lifting diagram, sign conventions, 3 warm-up exercises with solutions) | 

## Recommended Reading Order / おすすめの読み方

For undergraduate readers or first-time readers, the following order keeps the physical motivation front and center:

1. **Warm-up:** Work through Exercises 1–3 in `functorial_relativity_pre_reading_ja.pdf`.

2. **Concrete boost flow:** Read **Example 3.1** in `ejp_functorial_relativity_draft.pdf`.

3. **Uniqueness &** $\mathbf{p} = \gamma m\mathbf{v}$**:** Read **Section 4** (EJP draft) / **Section 5** (Japanese notes).

4. **Lifting Square &** $\mathbf{Quant}$**:** Read **Sections 1–3** (both versions).

5. **Non-relativistic limit (**$c \to \infty$**):** Read **Section 5** (EJP draft) / **Section 6** (Japanese notes).

## Building from Source / ビルド方法

### English Manuscript Draft (`pdflatex`)

```
pdflatex ejp_functorial_relativity_draft.tex
pdflatex ejp_functorial_relativity_draft.tex

```

### Japanese Companion Notes & Pre-Reading Handout (`lualatex` or `xelatex`)

Requires `Noto Serif CJK JP` and `Noto Sans CJK JP` installed on the system.

```
# Rigorous mathematical notes (Japanese)
lualatex functorial_relativity_rigorous_notes.tex
lualatex functorial_relativity_rigorous_notes.tex

# Undergraduate pre-reading handout (Japanese)
lualatex functorial_relativity_pre_reading_ja.tex
lualatex functorial_relativity_pre_reading_ja.tex

```

*(You may substitute `xelatex` for `lualatex` in local TeX Live environments.)*

## Key References

* L. M. Gaio and B. F. Rizzuti, *"A Categorical View on the Principle of Relativity"*, *Reports on Mathematical Physics* **92**, 291–307 (2023), [doi:10.1016/S0034-4877(23)00081-2](https://doi.org/10.1016/S0034-4877\(23\)00081-2) / [arXiv:2205.15408](https://arxiv.org/abs/2205.15408).

* J.-M. Souriau, *Structure of Dynamical Systems: A Symplectic View of Physics*, Progress in Mathematics Vol. 149, Birkhäuser Boston (1997).

* E. Inönü and E. P. Wigner, *"On the Contraction of Groups and Their Representations"*, *Proc. Natl. Acad. Sci. U.S.A.* **39**(6), 510–524 (1953), [doi:10.1073/pnas.39.6.510](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1073%2Fpnas.39.6.510).

* R. S. Palais, *A Global Formulation of the Lie Theory of Transformation Groups*, Memoirs of the AMS, No. 22 (1957).

* G. de Saxcé and C.-M. Marle, *"Presentation of Jean-Marie Souriau's book Structure des systèmes dynamiques"*, *Comptes Rendus. Mécanique* **354**, 735–759 (2026), [doi:10.5802/crmeca.368](https://doi.org/10.5802/crmeca.368).

* T. F. Jordan, *"Bracket relations for relativity groups"*, *Am. J. Phys.* **84**(11), 869–879 (2016), [doi:10.1119/1.4962234](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1119%2F1.4962234).

## Citation & License

```
@misc{functorial_relativity_preprint,
  author       = {[Author Name]},
  title        = {A Functorial Pedagogy for Relativistic Dynamics: Uniting Kinematics, Symmetry, and Symplectic Mechanics},
  year         = {2026},
  howpublished = {Preprint, \url{[Repository URL]}}
}

```

* **License:** \[Specify license, e.g., CC BY 4.0 for manuscripts and notes\]