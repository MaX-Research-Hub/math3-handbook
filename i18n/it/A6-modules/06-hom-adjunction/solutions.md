---
title: Soluzioni
source: content/A6-modules/06-hom-adjunction/solutions.md
source_hash: "218feaf2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hadj-hom
1. $\gcd(6, 9) = 3$, quindi il gruppo è $\mathbb{Z}/3$. Le sue applicazioni sono $x \mapsto 3cx$ per $c = 0, 1, 2$, cioè $0$, $x \mapsto 3x$ e $x \mapsto 6x$.
2. Per il punto 1 della @prop:hadj-sums-products e per l'@ex:hadj-cyclic, si ha $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z}) \times \operatorname{Hom}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$.
3. Ogni elemento $y$ di $\mathbb{Q}/\mathbb{Z}$ soddisfa $ny = 0$ per un certo $n \geq 1$. Allora $nf(y) = 0$ in $\mathbb{Z}$, quindi $f(y) = 0$.
4. Per l'@eq:hadj-hom-groups gli MCD sono $3, 3, 3, 9$, quindi l'ordine è $3 \cdot 3 \cdot 3 \cdot 9 = 243$.
:::

::: answer chk:hadj-left-exact
1. $\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}) = 0$ e $\operatorname{Hom}(\mathbb{Z}/3, \mathbb{Z}/3) \cong \mathbb{Z}/3$. Il risultato è $0 \to 0 \to 0 \to \mathbb{Z}/3 \to 0$. L'esattezza viene meno in $\mathbb{Z}/3$, poiché l'applicazione $0 \to \mathbb{Z}/3$ non è suriettiva.
2. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}) = 0$ e $\operatorname{Hom}(\mathbb{Z}, \mathbb{Q}) \cong \mathbb{Q}$. Il risultato è $0 \to 0 \to \mathbb{Q} \xrightarrow{2} \mathbb{Q}$, e la moltiplicazione per $2$ è iniettiva e suriettiva. Quindi la successione è esatta, anche con $\to 0$ in coda. Il Capitolo 7 spiega questo fatto: $\mathbb{Q}$ è iniettivo.
3. $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$, ma $x \mapsto 2x$ è un'applicazione non nulla $\mathbb{Z}/2 \to \mathbb{Z}/4$.
:::

::: answer chk:hadj-dual
1. Il rango è $2$ per l'@ex:hadj-duals, e il nucleo è la torsione $\mathbb{Z}/5$ per il punto 3 della @prop:hadj-double-dual.
2. $\varphi = 2e_1^* + 3e_2^*$, poiché $\varphi(e_1) = 2$ e $\varphi(e_2) = 3$.
3. Per il punto 1 della @prop:hadj-cyclic-hom con $I = (2)$, $(\mathbb{Z}/2)^*$ è l'insieme degli elementi di $\mathbb{Z}/4$ annullati da $2$, cioè $\{0, 2\} \cong \mathbb{Z}/2$.
4. La matrice manda $(x, y)$ in $(x + 2y)e_1$. Quindi è $\theta\bigl((e_1^* + 2e_2^*) \otimes e_1\bigr)$.
:::

::: answer chk:hadj-adjunction
1. $\gcd(6, 10, 4) = 2$, quindi il gruppo è $\mathbb{Z}/2$.
2. $\Phi(\beta)(e_1)$ è $x \mapsto -x_2$, e $\Phi(\beta)(e_2)$ è $x \mapsto x_1$. Quindi $\Phi(\beta)(e_1) = -e_2^*$ e $\Phi(\beta)(e_2) = e_1^*$, e la matrice è $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$. Questa è $B$ per $\beta(x, y) = x^{\mathsf T} B y$.
3. Per il @thm:hadj-adjunction con $R = S = \mathbb{Z}$, il gruppo è $\operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Z}/n, P))$. Per il punto 1 della @prop:hadj-cyclic-hom, $\operatorname{Hom}(\mathbb{Z}/n, P) \cong P[n]$.
:::

::: answer chk:hadj-scalars
1. Per il @thm:hadj-scalars si ha $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Q}) \cong \mathbb{Q}^2 \oplus 0$, di dimensione $2$.
2. I rappresentanti sono $e$ e $g$, quindi $x_0 = e \otimes 1$ e $x_1 = g \otimes 1$ formano una base. Allora $gx_0 = x_1$ e $gx_1 = g^2 \otimes 1 = e \otimes g^2 \cdot 1 = x_0$. Quindi $g$ scambia i due vettori della base.
3. È $\dim \operatorname{Hom}_{k[H]}(k, k^3)$, la dimensione dello spazio dei vettori fissati da $(1\,2)$. Sono i vettori $(a, a, c)$, quindi la dimensione è $2$.
:::

::: answer chk:hadj-commuting
1. I fattori invarianti sono $x - 3$, $(x - 2)(x - 3)$ e $(x - 2)(x - 3)$, quindi l'@eq:hadj-commutant dà $5 \cdot 1 + 3 \cdot 2 + 1 \cdot 2 = 13$. Direttamente, $X$ commuta con la matrice esattamente quando conserva i due autospazi, quindi $X$ è a blocchi diagonali con blocchi di dimensioni $2$ e $3$: $4 + 9 = 13$.
2. Le matrici $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix} = aI + bN$.
3. I fattori invarianti sono $x^2$ e $x - \lambda$, con MCD $1$ esattamente quando $\lambda \neq 0$.
:::

::: answer chk:hadj-functors
1. Applichiamo il punto 4 della @prop:hadj-left-adjoint al $(S, R)$-bimodulo $M = S$.
2. La dimostrazione usa che $u^*$ è suriettiva per $P = X$, per trovare $v$, e che $u^*$ è iniettiva per $P = Y$.
3. La successione $\mathbb{Z}/4 \xrightarrow{6} \mathbb{Z}/4 \to \mathbb{Z}/4 \otimes \mathbb{Z}/6 \to 0$ è esatta, con $\mathbb{Z}/4 \otimes \mathbb{Z} \cong \mathbb{Z}/4$. L'immagine della moltiplicazione per $6$ è $\{0, 2\}$, quindi $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/2$.
:::

## Esercizi

::: solution exr:hadj-z6-z4
1. $\gcd(6, 4) = 2$, e le applicazioni sono $x \mapsto 2cx$: l'applicazione nulla e $x \mapsto 2x$.
2. L'ordine è $\gcd(12, 18) = 6$, e $x \mapsto 3x$ genera il gruppo.
3. L'applicazione con $1 \mapsto \tfrac16$ (@ex:hadj-cyclic).
:::

::: solution exr:hadj-q-q
1. Per $n \geq 1$, $nf(\tfrac mn) = f(m) = mf(1)$, quindi $f(\tfrac mn) = \tfrac mn f(1)$. La somma di due applicazioni $x \mapsto qx$ e $x \mapsto q'x$ è $x \mapsto (q + q')x$, e la composizione è $x \mapsto qq'x$.
2. Se $f: \mathbb{Z}/n \to \mathbb{Q}$, allora $nf(y) = f(ny) = 0$, quindi $f(y) = 0$. L'applicazione quoziente $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ non è $0$.
:::

::: solution exr:hadj-dual-z3
1. Le forme $(x, y, t) \mapsto x$ e $(x, y, t) \mapsto y$ sono una base di $A^* \cong \mathbb{Z}^2$ (@ex:hadj-duals). Per la @prop:hadj-sums-products e per l'@ex:hadj-cyclic, $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z}) \cong (\mathbb{Q}/\mathbb{Z})^2 \oplus \mathbb{Z}/3$. Solo il secondo gruppo tiene conto di $\mathbb{Z}/3$.
2. Per la @prop:hadj-sums-products, $\operatorname{Hom}(A, \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2 \oplus \mathbb{Z}/3$ ha ordine $27$, e $\operatorname{Hom}(A, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 \oplus 0$ ha ordine $4$.
:::

::: solution exr:hadj-end-zn
1. Per il punto 3 della @prop:hadj-sums-products, un endomorfismo è una matrice $2 \times 2$ di applicazioni $\mathbb{Z}/n \to \mathbb{Z}/n$, e la composizione è il prodotto tra matrici. Ciascuna di tali applicazioni è $x \mapsto cx$ per un $c \in \mathbb{Z}/n$, e comporre $x \mapsto cx$ con $x \mapsto c'x$ dà $x \mapsto cc'x$.
2. Gli automorfismi sono gli elementi invertibili di $M_2(\mathbb{Z}/n)$. Ci sono $6$ matrici invertibili su $\mathbb{F}_2$. Una matrice su $\mathbb{Z}/4$ è invertibile esattamente quando il suo determinante è dispari, cioè quando la sua riduzione modulo $2$ è invertibile. Ciascuna delle $6$ matrici su $\mathbb{F}_2$ ha $2^4$ sollevamenti, quindi ce ne sono $96$.
:::

::: solution exr:hadj-diag-112
1. $d_1 = x - 1$ e $d_2 = (x - 1)(x - 2)$, e l'@eq:hadj-commutant dà $3 \cdot 1 + 1 \cdot 2 = 5$.
2. $XA = AX$ esattamente quando $X$ conserva gli autospazi $\langle e_1, e_2 \rangle$ e $\langle e_3 \rangle$. Quindi $X$ è a blocchi diagonali, con un blocco $2 \times 2$ qualsiasi e un blocco $1 \times 1$ qualsiasi: $4 + 1 = 5$.
3. $p(A) = \operatorname{diag}(p(1), p(1), p(2))$. Sono le matrici $X$ il cui blocco $2 \times 2$ è scalare, uno spazio di dimensione $2 = \deg d_2$.
:::

::: solution exr:hadj-nilpotent
1. I fattori invarianti sono $x^{p_s} \mid \dots \mid x^{p_1}$, e $\gcd(x^a, x^b) = x^{\min(a, b)}$. Applichiamo il @thm:hadj-commuting-dimension.
2. $\min(p_i, p_j)$ è il numero di $l \geq 1$ con $l \leq p_i$ e $l \leq p_j$. Sommando prima su $i$ e $j$ si ottiene $\sum_l q_l^2$.
3. La tabella di $\min(p_i, p_j)$ ha righe $3, 2, 1$; $2, 2, 1$; $1, 1, 1$, con somma $14$. Inoltre $q = (3, 2, 1)$ e $9 + 4 + 1 = 14$.
:::

::: solution exr:hadj-compute
1. Il polinomio minimo ha come radici tutte le radici di $\chi_A$ (@cor:canf-char-min). Con $6$ radici distinte ha grado $6$, quindi $s = 1$ e l'@eq:hadj-commutant dà $6$. Su matrici intere casuali le due funzioni coincidono, e il test `TestExercises` trova $6$ per ciascuna matrice il cui $\chi_A$ non ha radici multiple.
2. Ogni $P$ dà $10$, poiché $X \mapsto PXP^{-1}$ manda il commutante di $J$ su quello di $A$. Per ogni autovalore i blocchi sono $(2, 1)$, con $5$ come nella @fig:hadj-commuting.
3. $d_1 = (x - 1)(x - 2)$, $d_2 = (x - 1)^2(x - 2)^2$, e $e_1 = e_2 = e_3 = (x - 1)(x - 2)$. Ciascuno dei $6$ MCD ha grado $2$, quindi la dimensione è $12$.
:::

::: solution exr:hadj-lean
Il primo enunciato è `TensorProduct.lift.equiv` con $\sigma$ l'identità di $R$. Il secondo è `TensorProduct.lift.equiv_apply`, e vale anche per `rfl`.

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  TensorProduct.lift.equiv (RingHom.id R) M N P

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  TensorProduct.lift.equiv_apply (RingHom.id R) M N P f m n
```
:::

::: solution exr:hadj-finite-rank
1. Scriviamo $t \in V^* \otimes W$ come $\sum_i \varphi_i \otimes w_i$. Esprimiamo ogni $w_i$ in una base del sottospazio generato dai $w_i$ e raccogliamo i termini. Allora $t = \sum_{i=1}^r \varphi_i \otimes w_i$ con $w_1, \dots, w_r$ linearmente indipendenti. Se $\theta(t) = 0$, allora $\sum_i \varphi_i(v) w_i = 0$ per ogni $v$, quindi ogni $\varphi_i = 0$ e $t = 0$. L'immagine di $\theta(t)$ sta nel sottospazio generato dai $w_i$, quindi $\theta(t)$ ha rango finito. Viceversa, sia $f$ un'applicazione la cui immagine ha base $w_1, \dots, w_r$. Scriviamo $f(v) = \sum_i \varphi_i(v) w_i$. Le coordinate $\varphi_i$ sono lineari, quindi $f = \theta\bigl(\sum_i \varphi_i \otimes w_i\bigr)$.
2. Se $V$ o $W$ ha dimensione finita, ogni applicazione $V \to W$ ha rango finito. Se entrambi hanno dimensione infinita, prendiamo infiniti vettori $v_1, v_2, \dots$ di una base di $V$ e vettori linearmente indipendenti $w_1, w_2, \dots$ in $W$. L'applicazione che manda $v_i$ in $w_i$ ed è $0$ sugli altri vettori della base ha rango infinito.
:::

::: solution exr:hadj-right-adjunction
1. $gr$ è $S$-lineare, poiché $(gr)(ns) = g(rns) = g(rn)s$. Inoltre $((gr)r')(n) = (gr)(r'n) = g(rr'n) = (g(rr'))(n)$. Le regole per le somme si verificano nello stesso modo.
2. Come nella dimostrazione del @thm:hadj-adjunction, con i lati scambiati. L'applicazione $n \mapsto f(m \otimes n)$ è $S$-lineare, e $f(mr \otimes n) = f(m \otimes rn)$ dice che $m \mapsto f(m \otimes -)$ è $R$-lineare. Viceversa, per $g$ l'applicazione $\beta(m, n) = g(m)(n)$ è bilanciata, poiché $g(mr)(n) = (g(m)r)(n) = g(m)(rn)$. Quindi il @thm:tnsm-universal dà un'applicazione additiva, che è $S$-lineare poiché $g(m)(ns) = g(m)(n)s$. Le due applicazioni sono inverse l'una dell'altra.
3. Per $u: M' \to M$ e $v: P \to P'$, l'isomorfismo del punto 2 trasforma $v f (u \otimes 1)$ in $v_* \Phi(f) u$, come nel punto 3 del @thm:hadj-adjunction. Ora ripetiamo le dimostrazioni dei punti 3 e 4 della @prop:hadj-left-adjoint, con moduli destri.
:::

::: solution exr:hadj-pontryagin
1. Scriviamo $A \cong \bigoplus_i \mathbb{Z}/n_i$ (@cor:snf-abelian-groups). Per la @prop:hadj-sums-products e per l'@ex:hadj-cyclic, $\widehat{A} \cong \bigoplus_i \operatorname{Hom}(\mathbb{Z}/n_i, \mathbb{Q}/\mathbb{Z}) \cong \bigoplus_i \mathbb{Z}/n_i$.
2. In questa forma $a = (a_i)$ con qualche $a_j \neq 0$, per esempio con $0 < a_j < n_j$. Sia $\chi(x) = x_j/n_j$. Allora $\chi(a) = a_j/n_j \neq 0$ in $\mathbb{Q}/\mathbb{Z}$.
3. $\mathrm{ev}$ è additiva. Se $\mathrm{ev}(a) = 0$, allora $\chi(a) = 0$ per ogni $\chi$, quindi $a = 0$ per il punto 2. Per il punto 1 applicato due volte, $\widehat{\widehat{A}}$ ha lo stesso ordine di $A$, quindi $\mathrm{ev}$ è suriettiva. Infine, $\mathrm{ev}_A(a)(\widehat{f}(\chi)) = \chi(f(a)) = \mathrm{ev}_B(f(a))(\chi)$.
:::

::: solution exr:hadj-frobenius1910
1. Per l'@eq:hadj-commutant la dimensione è $n + \sum_i 2(s - i) \deg d_i$. Ciascun $d_i$ ha grado almeno $1$, quindi la somma è $0$ esattamente quando $s = 1$.
2. Per il @thm:canf-jordan, $A$ è simile alla somma diretta dei blocchi $J_{p_i(\lambda)}(\lambda)$, e matrici simili hanno commutanti della stessa dimensione. Un blocco $J_e(\lambda)$ ha l'unico fattore invariante $(x - \lambda)^e$, quindi $V_A \cong \bigoplus_{\lambda, i} k[x]/\bigl((x - \lambda)^{p_i(\lambda)}\bigr)$. Per la @prop:hadj-sums-products e la @prop:hadj-cyclic-hom, la dimensione è la somma di $\deg \gcd\bigl((x - \lambda)^a, (x - \mu)^b\bigr)$ sulle coppie di addendi. Questo vale $0$ per $\lambda \neq \mu$ e $\min(a, b)$ per $\lambda = \mu$.
3. Per il @thm:canf-rational, $V_A = \bigoplus_i k[x]v_i$ con $v_i$ di annullatore $(d_i)$. Poiché $A$ commuta con $A$, $Y$ commuta con $A$, quindi $Y$ è $k[x]$-lineare. La proiezione sull'addendo $k[x]v_i$ commuta con $A$, quindi $Y$ manda ogni addendo in se stesso. Così $Yv_s = pv_s$ per un polinomio $p$. Poiché $d_i \mid d_s$, esiste un'applicazione $k[x]$-lineare $\psi_i$ con $\psi_i(qv_s) = qv_i$ e $\psi_i = 0$ sugli altri addendi. Commuta con $A$, quindi $Yv_i = Y\psi_i(v_s) = \psi_i(pv_s) = pv_i$. Dunque le applicazioni $k[x]$-lineari $Y$ e $p(A)$ coincidono sui generatori $v_i$, e $Y = p(A)$.
:::

::: solution exr:hadj-kan1958
1. Applichiamo la regola a $v = f: X \to P$ e a $1_X$: $\beta_P(f) = \beta_P(f 1_X) = f\beta_X(1_X) = fu$. Quindi $\beta_P = u^*$ è iniettiva e suriettiva per ogni $P$, e $u$ è un isomorfismo per il punto 2 della @prop:hadj-left-adjoint.
2. Poniamo $\beta_P = \Phi^{-1}\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_S(M \otimes_R N, P)$. Per il punto 3 del @thm:hadj-adjunction con $u = 1$, $\Phi(vf) = v_*\Phi(f)$, quindi $\Phi^{-1}(v_*g) = v\Phi^{-1}(g)$. Allora $\beta_{P'}(vf) = \Phi^{-1}(v_*\alpha_P(f)) = v\beta_P(f)$, e il punto 1 dà un isomorfismo $M \otimes_R N \to T$.
:::
