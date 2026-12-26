---
title: Soluzioni
source: content/A6-modules/05-tensor-modules/solutions.md
source_hash: "b06f385c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tnsm-balanced
1. No. Variare $a$ di $4$ varia $ab$ di $4b$, che non è necessariamente un multiplo di $3$. Per $b = 1$, i rappresentanti $a = 1$ e $a = 5$ della stessa classe danno $1$ e $5 \equiv 2$ modulo $3$.
2. Un'applicazione bilanciata ha $\beta(0, n) = 0$, ma $0 + 1 = 1 \neq 0$. L'applicazione $5mn$ è additiva in ciascuna variabile, e su $\mathbb{Z}$ questo basta (caso 3 dell'@ex:tnsm-balanced).
3. Il prodotto $xy$ è additivo in $x$ e in $y$, e $(xB)y = x(By)$ per la proprietà associativa del prodotto tra matrici.
4. Poniamo $g = \beta(1, 1)$, così che $\beta(a, b) = ab\, g$. Allora $2g = \beta(2, 1) = \beta(0, 1) = 0$ e $3g = \beta(1, 3) = \beta(1, 0) = 0$, quindi $g = 3g - 2g = 0$.
:::

::: answer chk:tnsm-construction
1. La relazione di secondo tipo per $m = 1$ e $n = n' = 0$ è $[1, 0 + 0] - [1, 0] - [1, 0] = -[1, 0]$. Quindi $[1, 0] = -\bigl([1, 0 + 0] - [1, 0] - [1, 0]\bigr)$.
2. Le relazioni danno $(-m) \otimes n' = -(m \otimes n')$ e $m \otimes (-n) = -(m \otimes n)$. Quindi $(-m) \otimes (-n) = -(m \otimes (-n)) = -(-(m \otimes n)) = m \otimes n$.
3. Ogni tensore puro è $a \otimes b = ab\,(1 \otimes 1)$. Qui $3(1 \otimes 1) = 3 \otimes 1 = 0$ e $5(1 \otimes 1) = 1 \otimes 5 = 0$, quindi $1 \otimes 1 = 2 \cdot 3(1 \otimes 1) - 5(1 \otimes 1) = 0$.
4. $4 \otimes 5 \mapsto 4 \cdot 5 = 20 \equiv 2$ in $\mathbb{Z}/6$.
:::

::: answer chk:tnsm-over-z
1. $\mathbb{Z}/6 \otimes \mathbb{Z}/15 \cong \mathbb{Z}/3$, e $2 \otimes 5 \mapsto 10 \equiv 1$, che ha ordine $3$.
2. $\mathbb{Q} \otimes \mathbb{Z} \cong \mathbb{Q}$ per la @prop:tnsm-unit. Con la @prop:tnsm-direct-sums e la @prop:tnsm-q-torsion, $\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5) \cong \mathbb{Q} \oplus 0 = \mathbb{Q}$.
3. Prendiamo $R = \mathbb{Z}[x]$, $I = (x)$ e $M = \mathbb{Z}[x]/(x - 2)$. La valutazione in $2$ dà $M \cong \mathbb{Z}$, e $x$ agisce su $M$ come moltiplicazione per $2$. Quindi $IM = xM$ va in $2\mathbb{Z}$, e $M/IM \cong \mathbb{Z}/2$. Allo stesso modo, $R/(I + J) = \mathbb{Z}[x]/(x, x - 2) = \mathbb{Z}[x]/(x, 2) \cong \mathbb{Z}/2$.
4. $\gcd(2, 6) = 2$ e $\gcd(4, 6) = 2$, quindi i fattori invarianti sono $2, 2$.
:::

::: answer chk:tnsm-right-exact
1. Per la @prop:tnsm-unit e la @prop:tnsm-cyclic-groups la successione diventa $\mathbb{Z}/3 \xrightarrow{3} \mathbb{Z}/3 \to \mathbb{Z}/3 \to 0$. La moltiplicazione per $3$ su $\mathbb{Z}/3$ è l'applicazione nulla, e la seconda applicazione è un isomorfismo. La successione è esatta, ma con $0 \to$ davanti non lo è più nel primo termine, poiché l'applicazione nulla non è iniettiva.
2. Diventa $\mathbb{Z}/2 \xrightarrow{3} \mathbb{Z}/2 \to \mathbb{Z}/3 \otimes \mathbb{Z}/2 = 0 \to 0$. La moltiplicazione per $3$ su $\mathbb{Z}/2$ è l'identità, quindi $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0 \to 0$ è esatta.
3. $(1, 2) \otimes (3, 1) = 3\, e_1 \otimes f_1 + e_1 \otimes f_2 + 6\, e_2 \otimes f_1 + 2\, e_2 \otimes f_2$.
4. $\mathbb{Z} \otimes \mathbb{Z}/6 \oplus \mathbb{Z}/3 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$.
:::

::: answer chk:tnsm-scalars
1. Su $\mathbb{Q}$: $0 \oplus \mathbb{Q} = \mathbb{Q}$, per la @prop:tnsm-q-torsion. Su $\mathbb{F}_3$: $\mathbb{Z}/\gcd(3, 6) \oplus \mathbb{F}_3 \cong \mathbb{F}_3^2$.
2. Il determinante è $4 - 6 = -2$, quindi il cambiamento di base è invertibile esattamente quando $p \neq 2$.
3. Con $a + bi \mapsto (a + 2b, a - 2b)$, $2 + i \mapsto (4, 0)$ e $2 - i \mapsto (0, 4)$. Il loro prodotto è $(0, 0)$, e infatti $(2 + i)(2 - i) = 5 = 0$ in $\mathbb{Z}[i]/(5)$.
:::

::: answer chk:tnsm-algebras
1. Le inclusioni $\mathbb{Q} \to \mathbb{Q}[x]$ e $\mathbb{Z}[x] \to \mathbb{Q}[x]$ danno, per il punto 3 del @thm:tnsm-algebra, un omomorfismo di anelli $h$ con $h(q \otimes p) = qp$. Gli elementi $1 \otimes x^j$ sono una base di $\mathbb{Q} \otimes \mathbb{Z}[x]$ su $\mathbb{Q}$ (@thm:tnsm-free), e vanno nella base $x^j$ di $\mathbb{Q}[x]$. Quindi $h$ è un isomorfismo, come nell'ultima osservazione dell'@ex:tnsm-polynomials.
2. La riga è $(2 - 1) \cdot 2 + 1 = 3$ e la colonna è $(1 - 1) \cdot 2 + 2 = 2$, quindi $\kappa(E_{21} \otimes E_{12}) = E_{32}$.
3. $\psi(i \otimes 1 - 1 \otimes i) = (i, i) - (i, -i) = (0, 2i)$ e $\psi(i \otimes 1 + 1 \otimes i) = (2i, 0)$. Il prodotto è $(0 \cdot 2i, 2i \cdot 0) = (0, 0)$.
:::

::: answer chk:tnsm-fields
1. Qui $f = x^2 + 1$ non ha radici reali, quindi è irriducibile su $\mathbb{R}$, e $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$, un campo.
2. Se $(a + b\sqrt 3)^2 = 2$ con $a$ e $b$ razionali, allora $2ab = 0$ e $a^2 + 3b^2 = 2$, ma né $a = 0$ né $b = 0$ dà una soluzione. Quindi $x^2 - 2$ è irriducibile su $\mathbb{Q}(\sqrt 3)$, e il prodotto tensoriale è un campo per il @thm:tnsm-fields. In un campo, $e^2 = e$ dà $e(e - 1) = 0$, quindi $e = 0$ oppure $e = 1$.
3. Con $s = -1$ le radici sono $\gamma_{ij} = \alpha_i - \alpha_j$, e $\gamma_{ii} = 0$ per ciascuno dei $m \geq 2$ valori di $i$. Quindi $0$ è una radice multipla di $h$.
:::

## Esercizi

::: solution exr:tnsm-cyclic-pairs
1. Per la @prop:tnsm-cyclic-groups: $\mathbb{Z}/4$, $0$ e $\mathbb{Z}/5$.
2. $3 \otimes 5 \mapsto 15 \equiv 3$ in $\mathbb{Z}/4$, di ordine $4$.
3. Il tensore $a \otimes b$ è $0$ quando $4 \mid ab$. Se $a \in \{0, 4\}$, vanno bene tutti i $12$ valori di $b$; se $a \in \{2, 6\}$, vanno bene i $6$ valori pari di $b$; se $a$ è dispari, vanno bene i $3$ multipli di $4$. Quindi $2 \cdot 12 + 2 \cdot 6 + 4 \cdot 3 = 48$ tensori sono $0$.
:::

::: solution exr:tnsm-q-qz
1. Ciascun elemento $c/n + \mathbb{Z}$ di $\mathbb{Q}/\mathbb{Z}$ soddisfa $n(c/n + \mathbb{Z}) = 0$, quindi $\mathbb{Q}/\mathbb{Z}$ è un gruppo di torsione, e la @prop:tnsm-q-torsion dà $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$.
2. $\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7) \cong \mathbb{Q}^2$. Ciascun elemento di $\mathbb{Q}/\mathbb{Z}$ è $7$ volte un elemento, quindi la dimostrazione della @prop:tnsm-q-torsion dà $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7 = 0$.
:::

::: solution exr:tnsm-reals
1. Per il lemma di Zorn, $\mathbb{R}$ ha una base $(b_\lambda)$ su $\mathbb{Q}$, ed è infinita, poiché $\mathbb{Q}^n$ è numerabile. Allora $\mathbb{R} = \bigoplus_\lambda \mathbb{Q} b_\lambda$, quindi la @prop:tnsm-direct-sums e la @prop:tnsm-unit danno $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R} \cong \bigoplus_\lambda \mathbb{R}$, di dimensione infinita.
2. Poiché $\sqrt 2$ è irrazionale, possiamo scegliere $b_1 = 1$ e $b_2 = \sqrt 2$. I tensori $b_\lambda \otimes b_\mu$ sono una base su $\mathbb{Q}$ (@thm:tnsm-free), e $\sqrt 2 \otimes 1 = b_2 \otimes b_1$ e $1 \otimes \sqrt 2 = b_1 \otimes b_2$ sono due elementi di base diversi. Lo scalare $2$ sta in $\mathbb{Q}$, quindi $2 \otimes 1 = 1 \otimes 2$.
:::

::: solution exr:tnsm-pure-tensor
1. La matrice dei coefficienti è $\begin{pmatrix} 2 & 3 \\ 4 & 6 \end{pmatrix} = \begin{pmatrix} 1 \\ 2 \end{pmatrix} \begin{pmatrix} 2 & 3 \end{pmatrix}$, quindi il tensore è $(1, 2) \otimes (2, 3)$.
2. La matrice dei coefficienti di $x \otimes y$ è $xy^{\mathsf T}$, di determinante $0$. La matrice $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ha determinante $-1$.
3. La matrice $2I_2$ ha determinante $4 \neq 0$, quindi il tensore non è puro. La sua immagine in $(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$ è $0 = 0 \otimes 0$.
:::

::: solution exr:tnsm-base-change-group
Su $\mathbb{Q}$ la torsione scompare, quindi la dimensione è $2$. Su $\mathbb{F}_p$, $\mathbb{Z}/a$ dà $\mathbb{Z}/\gcd(p, a)$ e $\mathbb{Z}$ dà $\mathbb{F}_p$. Quindi le dimensioni sono $1 + 1 + 2 = 4$ per $p = 2$, $0 + 1 + 2 = 3$ per $p = 3$ e $2$ per $p = 5$.
:::

::: solution exr:tnsm-poly-mod-n
1. Per il @thm:tnsm-quotient con $R = \mathbb{Z}$ e $I = n\mathbb{Z}$, $\mathbb{Z}/n \otimes \mathbb{Z}[x] \cong \mathbb{Z}[x]/n\mathbb{Z}[x]$, e ridurre i coefficienti dà $\mathbb{Z}[x]/n\mathbb{Z}[x] \cong (\mathbb{Z}/n)[x]$. L'applicazione composta $\bar r \otimes p \mapsto r\bar p$ è moltiplicativa sui tensori puri, quindi è un isomorfismo di anelli. Scambiamo i fattori con $a \otimes b \mapsto b \otimes a$.
2. Come nell'@ex:tnsm-gaussian-mod-p, $A \otimes \mathbb{F}_p \cong \mathbb{F}_p[x]/(x^2 + x + 1)$. Per $p = 2$ il polinomio non ha radici, quindi l'anello è un campo con $4$ elementi. Per $p = 3$, $x^2 + x + 1 = (x - 1)^2$, e la classe di $x - 1$ è un nilpotente non nullo. Per $p = 7$, $x^2 + x + 1 = (x - 2)(x - 4)$, e l'anello è $\mathbb{F}_7 \times \mathbb{F}_7$ tramite $a + b\bar x \mapsto (a + 2b, a + 4b)$. Gli idempotenti sono $e = 2 + 3\bar x \mapsto (1, 0)$ e $1 - e = 6 + 4\bar x \mapsto (0, 1)$.
:::

::: solution exr:tnsm-groups-two
1. Gli MCD sono $\gcd(6, 4) = 2$, $\gcd(6, 24) = 6$, $\gcd(36, 4) = 4$ e $\gcd(36, 24) = 12$. Gli esponenti di $2$ sono $2, 2, 1, 1$ e quelli di $3$ sono $1, 1$, quindi i fattori invarianti sono $2, 2, 12, 12$ e l'ordine è $2 \cdot 6 \cdot 4 \cdot 12 = 576$. Il test `TestExercises` di `examples/A6/tensor` controlla questi numeri.
2. Se un primo $p$ divide $|A|$ e $|B|$, allora divide i fattori invarianti più grandi, $a_s$ e $b_t$, e $\mathbb{Z}/\gcd(a_s, b_t) \neq 0$ è un addendo diretto. Se gli ordini sono coprimi, ogni $\gcd(a_i, b_j)$ è $1$.
3. $\mathbb{Z}/n \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$. Per $A = \mathbb{Z}/2 \oplus \mathbb{Z}/2$, $A \otimes A \cong (\mathbb{Z}/2)^4$.
:::

::: solution exr:tnsm-qi-qi
1. Su $\mathbb{Q}(i)$, $x^2 + 1 = (x - i)(x + i)$, quindi il @thm:tnsm-fields dà $\mathbb{Q}(i) \otimes \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$ tramite $a \otimes b \mapsto (ab, \bar a b)$, come nell'@ex:tnsm-sqrt2. Allora $1 \otimes 1 \mapsto (1, 1)$ e $i \otimes i \mapsto (-1, 1)$, quindi gli idempotenti sono $\frac12(1 \otimes 1 - i \otimes i) \mapsto (1, 0)$ e $\frac12(1 \otimes 1 + i \otimes i) \mapsto (0, 1)$.
2. $\mathbb{Q}(\sqrt 2) \subseteq \mathbb{R}$, quindi $x^2 + 1$ è irriducibile su di esso, e il prodotto tensoriale è il campo $\mathbb{Q}(\sqrt 2)[x]/(x^2 + 1)$, di grado $4$. L'@alg:tnsm-fields trova il polinomio irriducibile $h = t^4 - 2t^2 + 9$ con $s = 1$.
3. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$, e $\mathbb{C}[x]/((x - i)(x + i)) \cong \mathbb{C} \times \mathbb{C}$.
:::

::: solution exr:tnsm-compute
`FieldFactors` dà quanto segue, e il test `TestExercises` verifica i gradi.

1. Con $s = 2$, $h = (t^4 - 2)(t^4 - 162)(t^8 + 28t^4 + 2500)$, quindi $K \otimes K \cong K \times K \times F$ con $[F : \mathbb{Q}] = 8$. Le radici $\alpha_i + 2\alpha_j$ spiegano il risultato: $\alpha_j = \alpha_i$ dà $3\alpha_i$, le radici di $t^4 - 162$; $\alpha_j = -\alpha_i$ dà $-\alpha_i$; e $\alpha_j = \pm i\alpha_i$ dà $(1 \pm 2i)\alpha_i$, che generano il campo di spezzamento $F$ di $x^4 - 2$.
2. Con $s = 2$, $h = (t^4 + 1)(t^4 + 81)(t^4 - 8t^2 + 25)(t^4 + 8t^2 + 25)$, quindi $K \otimes K \cong K^4$.
3. Con $s = 1$, $h = t^6 + 9t^4 - 4t^3 + 27t^2 + 36t + 31$ è irriducibile, quindi $\mathbb{Q}(\sqrt[3]{2}) \otimes \mathbb{Q}(\sqrt{-3})$ è un campo di grado $6$. Con $s = 1$, $h = t^8 + 4t^6 + 2t^4 + 28t^2 + 1$ è irriducibile, quindi $\mathbb{Q}(i) \otimes \mathbb{Q}(\sqrt[4]{2})$ è un campo di grado $8$.
4. Entrambi i prodotti del punto 3 sono campi. Il punto 2 dà quattro copie di $K$. Il punto 1 dà due copie di $K$ e un campo più grande, come nell'@ex:tnsm-cube-root.
:::

::: solution exr:tnsm-lean
La prima applicazione è `TensorProduct.lid` con $R = \mathbb{Z}$, e il secondo enunciato è `TensorProduct.lid_tmul` con $m$ e $r = 3$.

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  TensorProduct.lid ℤ M

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  TensorProduct.lid_tmul m 3
```
:::

::: solution exr:tnsm-quaternions
1. $\rho$ è $\mathbb{R}$-lineare e $\rho(1) = I_2$. Calcoliamo $\rho(i)^2 = \rho(j)^2 = -I_2$, $\rho(k) = \rho(i)\rho(j) = \begin{pmatrix} 0 & -i \\ -i & 0 \end{pmatrix}$ e $\rho(j)\rho(i) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix} = -\rho(k)$. I prodotti di $1, i, j, k$ seguono da $i^2 = j^2 = -1$, $k = ij = -ji$ e dalla proprietà associativa, e le immagini obbediscono alle stesse regole. Quindi $\rho(qq') = \rho(q)\rho(q')$ sugli elementi di base, e per bilinearità ovunque.
2. L'applicazione $(z, q) \mapsto z\rho(q)$ è $\mathbb{R}$-bilineare, quindi il @thm:tnsm-universal dà un'applicazione $\mathbb{R}$-lineare $h$. Una matrice scalare $z'I_2$ commuta con ogni matrice, quindi
$$ h\bigl((z \otimes q)(z' \otimes q')\bigr) = zz'\rho(q)\rho(q') = z\rho(q)\, z'\rho(q') = h(z \otimes q)\, h(z' \otimes q') . $$
Entrambi i membri di $h(ww') = h(w)h(w')$ sono bilineari, quindi la regola vale per tutti $w, w'$. Inoltre $h(1 \otimes 1) = I_2$.
3. Per $a, b \in \mathbb{C}$, $a\rho(1) + b\rho(i) = \operatorname{diag}(a + bi, a - bi)$, cioè una matrice diagonale qualsiasi, e $c\rho(j) + d\rho(k) = \begin{pmatrix} 0 & -c - di \\ c - di & 0 \end{pmatrix}$, cioè una matrice qualsiasi con diagonale nulla. Quindi $h$ è suriettiva. Entrambi i membri hanno dimensione $2 \cdot 4 = 8$ su $\mathbb{R}$ (@thm:tp-basis), quindi $h$ è un isomorfismo.
:::

::: solution exr:tnsm-number-fields-reals
1. Per il @thm:tnsm-fields, $K \otimes \mathbb{R} \cong \mathbb{R}[x]/(f)$. Su $\mathbb{R}$, $f$ è un prodotto di $r$ fattori lineari e $c$ fattori irriducibili di secondo grado, uno per ogni coppia di radici coniugate. I fattori sono distinti, poiché $f$ è irriducibile su $\mathbb{Q}$ e quindi coprimo con $f'$. Il punto 3 del @thm:tnsm-fields e $\mathbb{R}[x]/(q) \cong \mathbb{C}$ danno $\mathbb{R}^r \times \mathbb{C}^c$.
2. $x^3 - 2$: $r = 1$, $c = 1$. $x^4 - 2$: $r = 2$, $c = 1$. $x^4 + 1$: $r = 0$, $c = 2$.
:::

::: solution exr:tnsm-whitney1938
1. Per il @cor:snf-abelian-groups, $A \cong \mathbb{Z}^r \oplus A_t$ e $B \cong \mathbb{Z}^s \oplus B_t$. Sviluppiamo con la @prop:tnsm-direct-sums, e usiamo $\mathbb{Z}^r \otimes \mathbb{Z}^s \cong \mathbb{Z}^{rs}$, $\mathbb{Z}^r \otimes B_t \cong B_t^r$ e $A_t \otimes \mathbb{Z}^s \cong A_t^s$ (@thm:tnsm-free).
2. Scriviamo $x = \sum_i a_i \otimes b_i$, e siano $A'$ e $B'$ generati dagli $a_i$ e dai $b_i$. Per la seconda affermazione, sia $y'$ un elemento del gruppo libero su $A' \times B'$ che rappresenta $x'$. Nel gruppo libero su $A \times B$, $y'$ appartiene a $K$, quindi è una combinazione finita dei generatori nell'@eq:tnsm-relations. Questi coinvolgono solo un numero finito di elementi di $A$ e $B$. Siano $A''$ e $B''$ generati da $A'$, $B'$ e da tali elementi. Gli stessi generatori appartengono al sottogruppo $K''$ per $A'' \otimes B''$, quindi $y' \in K''$.
3. Sia $nx = 0$ con $n \geq 1$. Scegliamo $x' \in A' \otimes B'$ come nel punto 2. Allora $nx'$ va in $0$ in $A \otimes B$, quindi va in $0$ in qualche $A'' \otimes B''$. Lì $A''$ e $B''$ sono finitamente generati e privi di torsione, quindi liberi, e $A'' \otimes B''$ è libero per il punto 1. Quindi l'immagine $x''$ di $x'$, con $nx'' = 0$, è $0$, e lo è anche la sua immagine $x$.
:::

::: solution exr:tnsm-lam1999
1. Scriviamo $\sum_i q_i \otimes y_i$ con $q_i = c_i/n$ con un denominatore comune. Allora $q_i \otimes y_i = \frac1n \otimes c_iy_i$, e la somma è $\frac1n \otimes \sum_i c_i y_i$.
2. Se $ky = 0$, allora $\frac1n \otimes y = \frac{k}{kn} \otimes y = \frac{1}{kn} \otimes ky = 0$, come nella @prop:tnsm-q-torsion. Viceversa, sia $N_{\mathbb{Q}}$ l'insieme delle coppie $y/n$ con $n \geq 1$, dove $y/n = y'/n'$ quando $k(n'y - ny') = 0$ per un certo $k \geq 1$, e $y/n + y'/n' = (n'y + ny')/(nn')$. Le verifiche sono quelle delle frazioni, con il fattore aggiuntivo $k$. L'applicazione $(c/e, y) \mapsto cy/e$ è ben definita e additiva in ciascuna variabile, e manda $(\frac1n, y)$ in $y/n$. Quindi $\frac1n \otimes y = 0$ dà $y/n = 0/1$, cioè $ky = 0$ per un certo $k \geq 1$.
3. Per il punto 1, un elemento di $\mathbb{Q} \otimes M$ è $\frac1n \otimes m$. Se $(1 \otimes f)(\frac1n \otimes m) = \frac1n \otimes f(m) = 0$, allora $k f(m) = f(km) = 0$ per un certo $k \geq 1$ per il punto 2. Poiché $f$ è iniettiva, $km = 0$, e il punto 2 dà $\frac1n \otimes m = 0$.
:::
