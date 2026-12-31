---
title: La misura di Haar
source: content/G12-lie-groups/11-noncompact-groups/06-ncss-haar.md
source_hash: "6e7ac846"
translator: agent
reviewed_by: ""
---

Il gruppo $G$ è unimodulare (@prop:lhaa-unimodular), quindi ha una sola misura di Haar a meno di un fattore positivo, e questa misura è invariante a sinistra e a destra. I tre gruppi $K$, $A$ e $N$ hanno la propria misura di Haar. Ci serve la densità che le lega a $\mu_G$.

Sia $dk$ una misura di Haar a sinistra di $K$. Sia $dH$ la misura di Lebesgue su $\mathfrak{a}$, e $da$ la stessa misura trasportata su $A$ con $\exp$. Sia $dn$ una misura di Haar del gruppo nilpotente $N$, che è ancora unimodulare.

::: theorem thm:ncss-haar (Misura di Haar nei fattori) {lean="none: the proof needs the Iwasawa decomposition, which this library has not stated yet"}
1. Una misura di Haar di $G$ è data da
$$ \int_G f \, d\mu_G = \int_K \int_A \int_N f(kan) \, e^{2\rho(\log a)} \, dn \, da \, dk $$ {#eq:ncss-haar-kan}
per ogni funzione di Borel $f \ge 0$ e per ogni $f$ integrabile.
2. Sia $Z(G)$ finito. Esiste una costante $c > 0$ tale che
$$ \int_G f \, d\mu_G = c\int_K \int_{\mathfrak{a}^+} \int_K f(k_1\exp(H)k_2) \prod_{\alpha \in \Phi^+} \sinh(\alpha(H))^{m_\alpha} \, dk_1 \, dH \, dk_2 . $$ {#eq:ncss-haar-kak}
:::

Per $SL(n, \mathbb{R})$ la funzione $e^{2\rho(\log a)}$ è il prodotto dei numeri $a_i/a_j$ con $i < j$. Questa è la densità dell'@eq:mahl-kan, dove è chiamata $\rho(a)$.

::: proof
*Parte 1.* Sia $\omega$ una forma invariante a sinistra di grado massimo su $G$. Per l'@eq:lhaa-velocities la densità di $|\omega|$ in alcune coordinate è il determinante delle velocità a sinistra. Per l'@eq:ncss-moved le velocità a sinistra in $kan$ sono $\operatorname{Ad}(an)^{-1}(U + H + \operatorname{Ad}(a)X)$, dove $U$ e $H$ sono velocità a sinistra in $K$ e $A$, e $X$ è una velocità a destra in $N$. Poiché $G$ è unimodulare, $|\det\operatorname{Ad}(an)^{-1}| = 1$ (@prop:lhaa-modular). Il determinante dell'applicazione $(U, H, X) \mapsto U + H + \operatorname{Ad}(a)X$ è una costante moltiplicata per il determinante di $\operatorname{Ad}(a) = e^{\operatorname{ad}\log a}$ su $\mathfrak{n}$. Questo determinante è $e^{2\rho(\log a)}$. L'applicazione $(k, a, n) \mapsto kan$ è un diffeomorfismo, quindi non perdiamo nessun insieme.

*Parte 2, l'applicazione.* Ora $K$ è compatto. Sia $M = Z_K(\mathfrak{a})$, un sottogruppo chiuso con algebra di Lie $\mathfrak{m}$. Considera l'applicazione $F \colon K/M \times \mathfrak{a}^+ \times K \to G$ definita da $F(k_1M, H, k) = k_1\exp(H)k_1^{-1}k$. Sia $g = F(k_1M, H, k)$. Per la decomposizione di Cartan $g$ determina $\operatorname{Ad}(k_1)H$ e $k$, e per il @cor:ncss-kak determina $H$. Se $\operatorname{Ad}(k_1')H = \operatorname{Ad}(k_1)H$, allora $l = k_1^{-1}k_1'$ fissa $H$. Poiché $H$ è regolare, $\operatorname{Ad}(l)$ lascia invariante l'insieme $\mathfrak{a}$ degli elementi di $\mathfrak{p}$ che commutano con $H$. Quindi agisce su $\mathfrak{a}$ con un elemento di $W$ che fissa un punto di una camera. Questo elemento è $1$, e $l \in M$. Quindi $F$ è iniettiva.

*Il differenziale.* Lo spazio $\mathfrak{k}$ è la somma di $\mathfrak{m}$ e dei vettori $U = E + \theta E$ con $E \in \mathfrak{n}$. Quindi $K/M$ ha la dimensione di $\mathfrak{n}$, e $F$ agisce tra varietà della stessa dimensione. Muovi i fattori lungo $k_1\exp(sU)$, $H + sH'$ e $\exp(sV)k$ con $V \in \mathfrak{k}$. Come nell'@eq:ncss-moved la derivata di $F$ è, a meno di traslazioni, $\operatorname{Ad}(\exp(-H))U - U + H' + \operatorname{Ad}(k_1^{-1})V$. Per $E \in \mathfrak{g}_\alpha$ si ha $\operatorname{Ad}(\exp(-H))E = e^{-\alpha(H)}E$ e $\operatorname{Ad}(\exp(-H))\theta E = e^{\alpha(H)}\theta E$. Quindi
$$ \operatorname{Ad}(\exp(-H))(E + \theta E) = \cosh\alpha(H)\,(E + \theta E) - \sinh\alpha(H)\,(E - \theta E) . $$ {#eq:ncss-hyperbolic}
La parte in $\mathfrak{p}$ è $-\sinh\alpha(H)(E - \theta E) + H'$, e $V$ dà solo una parte in $\mathfrak{k}$. Quindi il determinante è una costante moltiplicata per $\prod_{\alpha \in \Phi^+}\sinh(\alpha(H))^{m_\alpha}$, a meno del segno. Non è $0$ su $\mathfrak{a}^+$, e $F$ è un diffeomorfismo su un insieme aperto.

*Il resto ha misura $0$.* Per il @cor:ncss-kak un punto esterno all'immagine è della forma $k_1\exp(H)k_1^{-1}k$ con $\alpha(H) = 0$ per qualche $\alpha \in \Phi^+$. Questi punti stanno nelle immagini di un numero finito di varietà $K/M \times \ker\alpha \times K$, di dimensione $\dim G - 1$. Hanno misura $0$ (@prop:pou-mini-sard).

*La formula.* Quindi $\int_G f \, d\mu_G$ è l'integrale di $f \circ F$ con questa densità su $K/M \times \mathfrak{a}^+ \times K$. La funzione integranda è una funzione di $k_1M$, e $M$ è compatto, quindi per l'@eq:lhaa-weil possiamo integrare su $k_1 \in K$ a meno di un fattore. Per un $k_1$ fissato poni $k = k_1k_2$. Questo dà l'@eq:ncss-haar-kak.
:::

::: remark rem:ncss-other-orders (Altri ordini)
Con $n' = ana^{-1}$ si ha $dn' = e^{2\rho(\log a)} \, dn$, quindi per $g = kna$ la densità è $1$. Il gruppo $K$ è unimodulare, perché $\operatorname{Ad}(K)$ è compatto. Quindi $g \mapsto g^{-1}$ lascia invarianti $\mu_G$ e le misure $dk$, $da$ e $dn$. Trasforma $kan$ in $n^{-1}a^{-1}k^{-1}$, quindi per $g = nak$ la densità è $e^{-2\rho(\log a)}$.
:::

::: example ex:ncss-ball (Palle in $SL(2, \mathbb{R})$)
Qui $\log a = \operatorname{diag}(t, -t)$, l'unica radice positiva è $\alpha(\log a) = 2t$, e $2\rho = \alpha$. Quindi $d\mu_G = e^{2t} \, dk \, dt \, dx$, a meno di un fattore. Prendi il fattore come nell'@eq:mahl-hyperbolic: $K$ ha massa $1$, e $d\mu_G = dk\,\frac{dx\,dy}{y^2}$ con $y = e^{-2t}$.

Sia $\lVert g \rVert$ il valore massimo di $|gv|$ con $|v| = 1$ e sia $B_r = \{g : \log\lVert g \rVert \le r\}$. Se $g = k_1\exp(H)k_2$ con $H = \operatorname{diag}(t, -t)$ e $t \ge 0$, allora $\lVert g \rVert = e^t$. Per la parte 2 il volume di $B_r$ è una costante moltiplicata per $\int_0^r\sinh(2t) \, dt = \sinh^2r$. L'insieme $B_r$ è formato dai $g$ che spostano $i$ di una distanza al più $2r$. Poiché $g^{-1}(i) = -x + iy$, il suo volume è l'area del disco iperbolico di raggio $2r$. Quindi
$$ \mu_G(B_r) = 2\pi(\cosh 2r - 1) = 4\pi\sinh^2r . $$ {#eq:ncss-ball}
Per $r = 1, 2, 3$ ottieni $17.36$, $165.30$ e $1261.13$. Per $r$ grande cresce come $\pi e^{2r}$ (@fig:ncss-volume).
:::

::: figure fig:ncss-volume {fig=g12-ncss-volume width=0.72}
Il volume della palla $B_r$ in $SL(2, \mathbb{R})$, con scala logaritmica. La linea tratteggiata è $\pi e^{2r}$. La curva punteggiata è il volume $\frac43\pi r^3$ di una palla in $\mathbb{R}^3$.
:::

Per un gruppo generale con centro finito la densità si comporta come $e^{2\rho(H)}$ lontano dalle pareti della camera. Quindi la forma $\rho$ dà il tasso di crescita.

::: check chk:ncss-haar
1. Trova $2\rho$ e tutte e due le densità per $SL(2, \mathbb{C})$.
2. Che cosa dice l'@eq:ncss-haar-kak per un gruppo compatto $G$?
3. Perché la parte 2 richiede un centro finito?
:::
