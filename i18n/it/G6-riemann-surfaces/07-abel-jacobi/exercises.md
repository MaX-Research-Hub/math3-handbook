---
title: Esercizi
source: content/G6-riemann-surfaces/07-abel-jacobi/exercises.md
source_hash: "78b57683"
translator: agent
reviewed_by: ""
---

::: exercise exr:ajac-torus-matrix {level=1}
1. Sia $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ con $\operatorname{Im}(\omega_2/\omega_1) > 0$. Trova una base canonica di omologia, il differenziale normalizzato e la matrice dei periodi di $\mathbb{C}/\Lambda$.
2. Sia $a, b$ la base canonica del toro quadrato $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$. Trova la matrice dei periodi per la base $a' = a + b$, $b' = b$.
:::

::: exercise exr:ajac-torus-intersection {level=1}
Sia $a, b$ la base canonica del toro quadrato.

1. Dimostra che $(pa + qb) \cdot (ra + sb) = ps - qr$.
2. Trova una classe $d$ tale che $(3a + 5b) \cdot d = 1$.
3. Dimostra che $pa + qb$ è un elemento di una base di $H_1(X, \mathbb{Z})$ se e solo se $\gcd(p, q) = 1$.
:::

::: exercise exr:ajac-sphere {level=1}
1. Trova $\operatorname{Jac} \mathbb{P}^1$ e l'applicazione di Abel-Jacobi di $\mathbb{P}^1$.
2. Per $D = 2 \cdot [0] + [1] - 3 \cdot [i]$ scrivi la funzione del @thm:ajac-abel.
3. Quale passo della dimostrazione del @thm:ajac-embedding non funziona per $\mathbb{P}^1$?
:::

::: exercise exr:ajac-bilinear-check {level=1}
Su $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ sia $\theta = p \, dz + q \, d\bar z$ e $\eta = r \, dz + s \, d\bar z$ con costanti $p, q, r, s$. Calcola tutti e due i membri dell'@eq:ajac-bilinear.
:::

::: exercise exr:ajac-symmetric {level=2}
Siano $\mathcal{A}$ e $\mathcal{B}$ le matrici dei periodi di una base qualsiasi di $\Omega(X)$.

1. Dimostra che $\mathcal{A}^{\mathsf T} \mathcal{B}$ è simmetrica. Deduci che $\mathcal{B} \mathcal{A}^{-1}$ è simmetrica.
2. Dimostra che $a'_k = b_k$, $b'_k = -a_k$ è una base canonica di omologia, e che la sua matrice dei periodi è $-Z^{-1}$.
:::

::: exercise exr:ajac-torus-inverse {level=2}
Sia $X$ di genere $1$, sia $\psi \colon \mathbb{C}/\Lambda \to X$ biolomorfa con $\psi(0) = p_0$, e sia $\omega$ il differenziale tale che $\psi^* \omega = dz$.

1. Dimostra che $\Lambda$ è il reticolo dei periodi di $\omega$ e che l'applicazione di Abel-Jacobi è $\psi^{-1}$.
2. Su $y^2 = 4x^3 - ax - b$ con radici distinte e $p_0 = \infty$, siano $p, q, r$ i punti di una retta $y = mx + c$, contati con le loro molteplicità. Dimostra che $A(p) + A(q) + A(r) = 0$.
:::

::: exercise exr:ajac-sym-sphere {level=2}
1. Dimostra che $\{ (a : b), (c : d) \} \mapsto (ac : ad + bc : bd)$ è un'applicazione biolomorfa $\operatorname{Sym}^2 \mathbb{P}^1 \to \mathbb{P}^2$.
2. Quale curva in $\mathbb{P}^2$ è l'immagine della diagonale? Quale insieme è l'immagine delle coppie che contengono un dato punto?
:::

::: exercise exr:ajac-theta-heat {level=2}
1. Dimostra che $\theta(z, \tau)$ è olomorfa in $\tau$ nel semipiano superiore per ogni $z \in \mathbb{C}$.
2. Dimostra che $4 \pi i \, \partial \theta/\partial \tau = \partial^2 \theta/\partial z^2$.
:::

::: exercise exr:ajac-involution {level=2}
Sia $h$ di grado $2g + 2$ con radici distinte, $g \geq 1$. Sia $X$ la superficie compatta $y^2 = h(x)$ con i due punti $\infty_1, \infty_2$ sopra $\infty$ e l'involuzione $\sigma(x, y) = (x, -y)$.

1. Dimostra che $A(p) + A(\sigma(p))$ è lo stesso per ogni $p \in X$.
2. Prendi un punto di ramificazione come punto base. Dimostra che $A$ manda i $2g + 2$ punti di ramificazione in punti distinti $x$ con $2x = 0$, e che la somma di questi punti è $0$.
:::

::: exercise exr:ajac-fibres {level=2}
Sia $X$ la superficie compatta $y^2 = h(x)$, dove $h$ ha grado $5$ e radici distinte, con $p_0 = \infty$.

1. Dimostra che $A_2(p + q) = 0$ se e solo se $q = \sigma(p)$.
2. Dimostra che ogni $x \neq 0$ in $\operatorname{Jac} X$ è $A_2(D)$ per un unico $D \in \operatorname{Sym}^2 X$. Se $x$ ha il divisore $p + q$, trova il divisore di $-x$.
:::

::: exercise exr:ajac-cut-open {level=3}
Supponi che una base canonica di omologia di $X$ sia formata da curve chiuse $a_1, \dots, b_g$. Supponi inoltre che esista un poligono convesso $P$ con $4g$ lati e un'applicazione liscia $\kappa$ da un intorno di $P$ a $X$ con queste proprietà. L'interno di $P$ va diffeomorficamente, e con il suo orientamento, sul complementare delle curve. I lati, letti in senso antiorario, vanno sulle curve $a_1, b_1, a_1^{-1}, b_1^{-1}, \dots, b_g^{-1}$. Siano $\theta$ e $\eta$ forme chiuse su $X$.

1. Dimostra che $\kappa^* \theta = dF$ su $P$ e che $\int_X \theta \wedge \eta = \int_{\partial P} F \, \kappa^* \eta$.
2. Calcola l'integrale sui quattro lati $a_i, b_i, a_i^{-1}, b_i^{-1}$, e deduci l'@eq:ajac-bilinear.
:::

::: exercise exr:ajac-reciprocity {level=3}
Prendi la situazione dell'@exr:ajac-cut-open e la base normalizzata $\omega_1, \dots, \omega_g$ di $\Omega(X)$. Tutti i punti e i cammini che seguono stanno nell'immagine dell'interno di $P$.

1. Sia $p \neq q$. Dimostra che esiste un unico differenziale del terzo tipo $\theta_{pq}$ con poli semplici in $p$ e $q$, residui $1$ e $-1$, nessun altro polo, e integrale $0$ lungo ogni curva $a_i$.
2. Dimostra la formula di reciprocità $\int_{b_i} \theta_{pq} = 2 \pi i \int_q^p \omega_i$.
3. Sia $D = \sum_k (p_k - q_k)$ con $p_k \neq q_k$ e $A(D) = 0$. Correggi $\sum_k \theta_{p_k q_k}$ con un differenziale olomorfo in modo che tutti i suoi periodi appartengano a $2 \pi i \mathbb{Z}$. Deduci la sufficienza nel @thm:ajac-abel.
:::

::: exercise exr:ajac-necessity {level=3}
Questa è una seconda dimostrazione della necessità nel @thm:ajac-abel. Sia $f$ una funzione meromorfa non costante con $\operatorname{div} f = \sum_k (p_k - q_k)$, siano $\gamma_k$ cammini da $q_k$ a $p_k$, e sia $\psi$ il prodotto delle funzioni del @lem:ajac-weak-solution per questi cammini.

1. Dimostra che $u = f/\psi$ si estende a una funzione liscia senza zeri, e che $du/u$ è una forma chiusa con tutti i periodi in $2 \pi i \mathbb{Z}$.
2. Dimostra che $\int_X \frac{du}{u} \wedge \omega = - 2 \pi i \sum_k \int_{\gamma_k} \omega$ per $\omega \in \Omega(X)$.
3. Dimostra che esiste una classe $c \in H_1(X, \mathbb{Z})$ tale che $\int_X \frac{du}{u} \wedge \omega = 2 \pi i \int_c \omega$ per ogni $\omega \in \Omega(X)$. Concludi.
:::

::: exercise exr:ajac-inversion-two {level=3}
Sia $X$ la superficie dell'@exr:ajac-fibres e $H = A_2(\operatorname{Sym}^2 X)$. Dimostra che $H = \operatorname{Jac} X$ senza il teorema di Riemann-Roch.

1. Dimostra che $H$ contiene un insieme aperto non vuoto e che $-H = H$.
2. Siano $p_1, \dots, p_4$ punti con valori finiti distinti di $x$. Usa una funzione $y - u(x)$ con un polinomio $u$ per dimostrare che $A(p_1) + \dots + A(p_4) \in H$.
3. Dimostra che $H$ è un sottogruppo, e concludi.
:::

::: exercise exr:ajac-jacobi {level=4 source=jacobi1835}
Sia $X$ la superficie compatta $y^2 = h(x)$, dove $h$ ha grado $5$ e radici distinte, con $\omega_1 = dx/y$ e $\omega_2 = x \, dx/y$.

1. Siano $v_1, v_2, v_3 \in \mathbb{C}$ linearmente indipendenti su $\mathbb{Q}$. Dimostra che una funzione meromorfa su $\mathbb{C}$ con periodi $v_1, v_2, v_3$ è costante.
2. Dimostra che i periodi di $dx/y$ su $y^2 = x^5 - 1$ sono densi in $\mathbb{C}$.
3. Sia $U \subset \mathbb{C}^2$ l'insieme dei punti la cui classe in $\operatorname{Jac} X$ non appartiene ad $A(X)$, con $p_0 = \infty$. Per $(u, v) \in U$ sia $p_1 + p_2$ il divisore con $A(p_1) + A(p_2) = (u, v) \bmod \Lambda$. Dimostra che $x(p_1) + x(p_2)$ e $x(p_1) \, x(p_2)$ sono funzioni olomorfe su $U$ invarianti rispetto a $\Lambda$.
:::

::: exercise exr:ajac-riemann-zeros {level=4 source=mumford1983}
Prendi la situazione dell'@exr:ajac-cut-open con $g \geq 1$ e la base normalizzata. Sia $\kappa^* \omega_j = dF_j$ su $P$ e $F = (F_1, \dots, F_g)$. Per $e \in \mathbb{C}^g$ sia $\Theta(w) = \theta(F(w) - e, Z)$ su $P$, e supponi che $\Theta$ non abbia zeri su $\partial P$.

1. Confronta i valori di $\Theta$ e di $d\Theta/\Theta$ in due punti di $\partial P$ che $\kappa$ manda nello stesso punto.
2. Dimostra che $\Theta$ ha esattamente $g$ zeri in $P$, contati con molteplicità.
3. Siano $w_1, \dots, w_g$ gli zeri. Dimostra che $\sum_k F(w_k) = e + \kappa_0 \bmod \Lambda$, dove $\kappa_0 \in \mathbb{C}^g$ non dipende da $e$.
:::

::: exercise exr:ajac-compute {level=2 compute=true}
Sia $X$ la superficie $y^2 = x^5 - x$, con le radici nell'ordine $-1, -i, 0, i, 1$.

1. Calcola $Z$ con il pacchetto `periodmatrix`, verifica che sia simmetrica e che $\operatorname{Im} Z$ sia definita positiva, e indovina gli elementi esatti.
2. Come dipende l'errore dal numero $n$ di nodi per $n = 8, 16, 24, 32$?
3. Calcola $\theta(z, Z)$ nei $16$ punti $z = \frac{1}{2}(p + Zq)$ con $p, q \in \{0, 1\}^2$. Quanti dei valori sono $0$?
:::

::: exercise exr:ajac-lean {level=2 lean=true}
Nell'@ex:ajac-cubic le coordinate $x = \wp(z)$ e $y = \wp'(z)$ soddisfano l'equazione della cubica. Dimostralo in Lean con `PeriodPair.deriv_weierstrassP` e `PeriodPair.derivWeierstrassP_sq`.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  sorry
```
:::
