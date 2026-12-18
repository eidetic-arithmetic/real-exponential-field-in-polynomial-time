# A sharp degree bound for partial differential observations

Research draft, 13 December 2026. This strengthens the partial observation theorem in [the companion manuscript](primitive.tex). The argument is algebraic and does not use any period or transcendence conjecture.

## The result

Let $k$ be algebraically closed of characteristic zero and let $D$ be a $k$-derivation on an extension field. For a finite tuple $v=(v_1,\ldots,v_m)$ write

$$
L=k\langle v\rangle=k(D^jv_i:1\le i\le m,\ j\ge0).
$$

Assume $Dv\ne0$ and $t=\operatorname{trdeg}_k L<\infty$. Here $t$ is intrinsic to the observed tuple and can be less than the dimension of an ambient dynamical system.

**Theorem.** For generic polynomials $P$ in $m$ variables of any fixed degree bound $d\ge t+1$ one has

$$
L=k\big(P(v),DP(v),\ldots,D^tP(v)\big).
$$

Generic means a nonempty Zariski open set in the whole coefficient space, so rational choices suffice. For $t\ge2$ the bound $t+1$ is sharp uniformly for generic polynomials. For $t=1$ generic linear observations already suffice.

The point is that the coordinates $v$ need not generate $L$ as a field, and can have arbitrarily complicated fibers on a model of $L$. Interpolating two unrestricted jets in one variable would use degree $2t+1$. To reduce that cost, we count the pairs where the interpolation equations lose rank, retaining the entire projective space of row relations in the count. At the final order the count has exactly one dimension too many. A truncated change of time and a Wronskian recover that dimension.

## 1. Reduction to pairs

Put $L_l=k(v,Dv,\ldots,D^lv)$. If $L_j$ is algebraic over $L_{j-1}$ for $j\ge1$, differentiate the separable minimal polynomial of each order-$j$ generator. The derivatives of the coefficients belong to $L_j$, so $D^{j+1}v$ belongs to $L_j$. Thus $L_j=L$. Since $Dv\ne0$, the initial transcendence degree is positive. In particular $L$ is finitely generated, $L_t=L$, and

$$
r_l:=\operatorname{trdeg}_k L_l\ge\min(l+1,t).
$$

Take a smooth irreducible model $X$ of $L$ and shrink it so the vector field and all readings through order $t$ are regular. Fix a coordinate $s$ of $v$ with $Ds\ne0$ and impose $Ds\ne0$ throughout. Shrink further so the morphisms $J_l=(v,Dv,\ldots,D^lv)$ have fibers of dimension at most $t-r_l$ for $0\le l\le t$. This is possible by the generic fiber dimension theorem. All these restrictions discard only proper closed subsets.

Let $p$ be a generic point of $X$. Work over an algebraic closure of $k(p)$ when counting possible partners $q\in X$ with $v(q)\ne v(p)$. For a polynomial $P$ in the coefficient space $\mathcal P$ of dimension $N$, define

$$
M_{p,q} P=\big(D^jP(v)(p)-D^jP(v)(q)\big)_{0\le j\le t}.
$$

All matrices and evaluations are taken first over $k$, then extended by scalars. Coefficients chosen using $p,q$ in a rank calculation are **frozen** during differentiation.

We will prove

$$
\dim\{(q,[\lambda]): v(q)\ne v(p),\quad
[\lambda]\in\mathbb P^t,\quad \lambda M_{p,q}=0\}\le t-1. \tag{1}
$$

Indeed, granting (1), if the row defect is $e>0$, the fiber in (1) over $q$ is $\mathbb P^{e-1}$, so that stratum of partners has dimension at most $t-e$. The same bound for $e=0$ is immediate. The incidence of $(q,P)$ with $M_{p,q}P=0$ therefore has dimension at most

$$
t-e + N-(t+1-e)=N-1.
$$

Consequently the incidence of bad $(p,P)$ is not dense in $X\times\mathcal P$. For generic $P$, a general $p$ has no partner with different $v$. To see the field consequence, map $X$ to the joint image of the readings and $v$, and the latter to the image of the readings alone, taking closures. The first image contains a dense open of its closure. If the second projection had positive generic fiber dimension or generic degree greater than one, a general fiber would contain two distinct joint points in that open, by generic dimension or separability. This contradicts the absence of partners. Thus $v$ is rational over the reading field. That field is already stable under $D$: among the readings some $D^jP(v)$, $j\le t$, is algebraic over its predecessors, and the same minimal-polynomial differentiation applies (also for $j=0$). Hence it equals $L$.

## 2. Row relations below the final order

Stratify (1) by the highest order $l$ with $\lambda_l\ne0$, setting later entries to zero. Order zero is impossible because the two values of $v$ differ.

First, the chord $v(q)-v(p)$ must be parallel to each of $Dv(p)$ and $Dv(q)$. Otherwise, interchanging points as needed, there are affine forms $A,B$ on the observed space with

$$
A(v(p))=A(v(q))=0,\quad DA(v)(p)\ne0,\qquad
B(v(p))=1,\quad B(v(q))=0.
$$

Then $BA^l$ has zero differences up to order $l-1$ and nonzero difference at order $l$, contradicting the row relation. Thus $b=s(q)$ differs from $a=s(p)$, and $b$ determines $v(q)$ by the chord through $v(p)$ parallel to $Dv(p)$.

For formal time $h$ write $u_p(h)=\sum_{i\ge0} D^iu(p)h^i/i!$ for a regular rational function on the chosen open (or use only the required finite jets). This is multiplicative by Leibniz's rule. Use the same time for $p$ and $q$. Reparametrize both by

$$
x=\frac{s_p(h)-a}{b-a},\qquad
g(x)=\frac{s_q(h(x))-a}{b-a}=1+c_1x+\cdots+c_lx^l\pmod{x^{l+1}} .
$$

Here $h(x)$ is the formal inverse and $c_1\ne0$. The row relation becomes a functional $\Lambda$ on $k[x]/(x^{l+1})$ after scalar extension. The change is triangular and invertible since $Ds(p)\ne0$. Normalize $\Lambda(x^l)=1$. The scalar readings give the identities

$$
\Lambda((x-1)^j)=\Lambda((g-1)^j),\qquad 1\le j\le l+1. \tag{2}
$$

For fixed $b$ the equation with $j=l+1$ is one nontrivial linear condition on the $l$ remaining coordinates of $\Lambda$, since the right side vanishes and the left side has nonzero constant coefficient as a polynomial in $x$. The equation with $j=l$ then determines $c_1^l$. Descending through $j=l-1,\ldots,1$ determines $c_{l-j+1}$ successively, since its coefficient is $j c_1^{j-1}$ and all remaining terms use earlier $c_i$.

Even when the other observed coordinates are not functions of $s$, their jets at $q$ are now determined. Apply the same functional to the differences for

$$
(v_i-v_i(q))\left(\frac{s-b}{b-a}\right)^j,\qquad j=l-1,\ldots,0 .
$$

In the order shown the right side determines the coefficient of $x^{l-j}$ of $(v_i)_q(h(x))$ with multiplier $c_1^j$. The left side is known. Converting back to $h$ yields $J_l(q)$. The degrees of every test used so far are at most $l+1$.

Thus the dimension over $p$ of the order-$l$ incidence is bounded by

$$
1+(l-1)+(t-r_l)=l+t-r_l .
$$

For $l<t$ this proves (1) on the indicated stratum. At $l=t$ it gives only $t$.

## 3. The last row

Assume $t\ge2$. In the space of normalized pairs $(g,\Lambda)$ of order $t$ with $c_1\ne0$, let $Z$ be defined by (2) for $l=t$. Two facts about $Z$ will be used.

**First, $Z$ is irreducible of dimension $t-1$.** Choose $c_1\ne0$ and $\Lambda(x^2),\ldots,\Lambda(x^{t-1})$ freely, the latter list empty for $t=2$. The two equations $j=t+1,t$ solve for $\Lambda(1),\Lambda(x)$, since the corresponding constant and linear coefficient rows of $(x-1)^{t+1},(x-1)^t$ are independent. The right sides are $0,c_1^t$. All other coefficients of $g$ follow by the triangular calculation above with divisions only by nonzero constants and powers of $c_1$. These formulas give an isomorphism with a product of a punctured line and affine space.

**Second, at a generic point of $Z$ the following $t$ columns are independent modulo $x^{t+1}$**

$$
(x-1)^j-(g-1)^j,\qquad 2\le j\le t+1. \tag{3}
$$

This is a determinantal open condition. To prove nonemptiness, let

$$
f_\epsilon(X)=X^t(X-1)+\epsilon X(X-1).
$$

Take the branch $g_\epsilon(0)=1$ with $f_\epsilon(g_\epsilon(x))=f_\epsilon(x)$. Its truncated coefficients are regular in $\epsilon$ near zero because $f'_\epsilon(1)=1+\epsilon$. At zero parameter,

$$
g_0(x)=1-x^t\pmod{x^{t+1}} .
$$

Consequently (3) there reduces to the residues of $(x-1)^j$ for $2\le j\le t+1$. They are independent, since a linear combination divisible by $x^{t+1}$ would be a scalar multiple of $x^{t+1}$ and also vanish at $1$. Their annihilator has a generator with nonzero value on $x^t$. Indeed on polynomials of degree at most $t+1$ the functional $Q\mapsto Q'(1)-(t+1)Q(1)$ kills $x^{t+1}$ and the displayed powers, and sends $x^t$ to $-1$. Thus the unique normalized annihilator exists also for general $\epsilon$. It kills the column $j=1$ as well, by expanding $f_\epsilon$ at $1$ and using its nonzero linear coefficient there. Finally $g'_\epsilon(0)=-\epsilon/(1+\epsilon)$ is nonzero for general $\epsilon$. We have exhibited points of $Z$ with the required independent columns. The zero-parameter specialization itself was only a rank test and is outside $Z$.

Now suppose the order-$t$ incidence over $p$ has a component of dimension $t$. Its map to

$$
(b,g,\Lambda)\in (\mathbb A^1\setminus\{a\})\times Z
$$

has finite fibers by the recovery of $J_t(q)$ in §2 and $r_t=t$. It must dominate this irreducible target of dimension $t$. By (3), at a general point of that component the normalized row is uniquely determined by $g$, hence the original projective row by $p,q$. Its projection to $q$ therefore has dimension $t$. In particular $q$ can be generic independently of $p$.

This is impossible. For independent generic points the square difference matrix of the polynomials $s,s^2,\ldots,s^{t+1}$ through order $t$ has nonzero determinant. To check the claimed nonidentity, specialize $q$ to the formal flow of $p$ at time $h$, that is, evaluate its rational functions by the Taylor homomorphism used in §2. This substitution is defined on the chosen affine open since the constant terms of all inverted denominators are nonzero. The coefficient of $h^{t+1}$ in the determinant is

$$
(-1)^{t+1}\det\big(D^i(s^j)(p)\big)_{1\le i,j\le t+1}
=(-1)^{t+1}(Ds(p))^{(t+1)(t+2)/2}\prod_{j=1}^{t+1}j!\ne0 .
$$

The equality follows by triangular change from $D^i$ to the ordinary derivatives in the scalar variable $s$, with diagonal factors $(Ds)^i$. A row relation would make this determinant zero. This contradiction proves (1) also in the last case.

## 4. Dimension one and sharpness

For $t=1$ take the affine locus of the observed tuple, an irreducible curve. If it is a line, a generic linear observation recovers the tuple directly. Otherwise the difference rows for linear readings are the chord and the difference of velocities. They are independent for general pairs. Indeed, if they were everywhere proportional for distinct observed values, any triple with noncollinear images would have the same proportionality constant on all three chords, by adding two of them. Fixing two initial points and varying the third gives

$$
Dv=A v+B
$$

for a constant scalar $A\in k$ and vector $B\in k^m$. The constants of $L$ are $k$: a transcendental constant would make $L$ algebraic over a constant field and force $D=0$. If $A=0$, linear forms killing $B$ are constant on $v$, forcing a line. Otherwise the ratios of coordinates of $v+B/A$ to any nonzero coordinate are constant, again forcing a line. Thus for a generic $p$ the exceptional partners are at most zero-dimensional, and the chord row still has rank one there. The same pair count as in §1 proves the assertion in every degree bound at least one.

For sharpness in higher dimension take $v=(s,u_1,\ldots,u_{t-1})$ algebraically independent and $D=\partial_s$. At degree at most $t$ the order-$t$ reading is constant. For a generic degree-$t$ polynomial the first $t$ readings give a map of degree $t!$. Indeed their leading forms are $H,\partial_sH,\ldots,\partial_s^{t-1}H$ for one homogeneous form $H$ of degree $t$. Off $u=0$, simultaneous vanishing at a fixed projective point imposes $t$ independent linear conditions on $H$, by testing the monomials $s^j u_i^{t-j}$ for $0\le j<t$ with $u_i\ne0$. The point varies in dimension $t-1$. At $u=0$ it suffices that the coefficient of $s^t$ be nonzero. Hence generic leading forms have no common projective zero. The readings have degrees $t,t-1,\ldots,1$ and the projective fiber equations have no points at infinity. Their fibers are zero-dimensional and have length $t!$ by Bézout, so the field extension degree is $t!>1$. Lower degrees give fewer than $t$ nonconstant readings. This concerns generic polynomials. A specially chosen reading can behave differently.

## 5. Boundaries of the argument

* The passage from an initial rank estimate to the bound in (1) requires **all** projective row relations. Counting a single chosen dependence per pair would miss the dimension of the rank defect.
* In the last order, uniqueness of the row for a general point of the normalized incidence does not assert uniqueness for all dynamical pairs. It is used only after the hypothetical excessive component has been shown to dominate that incidence.
* The normal form fixes a clock at $p$ and uses the same clock at $q$. Independently reparametrizing the two flows would change the difference equations.
* A generic coefficient assertion prescribes no preferred polynomial. The resulting rational reconstruction identities work simultaneously against all competitor fields satisfying the derivation stability hypothesis of the companion manuscript. Absent that hypothesis, a scalar can belong to a small field which contains no further derivatives.
