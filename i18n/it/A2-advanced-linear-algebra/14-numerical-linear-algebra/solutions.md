---
title: Soluzioni
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/solutions.md
source_hash: "12f17452"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nla-floating
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$ e $u = 2^{-24} \approx 6.0 \cdot 10^{-8}$.
2. $\gamma_3 = 3u / (1 - 3u) \approx 3.3 \cdot 10^{-16}$.
3. Qui $s = 2^{-52}$ e $\sum \lvert x_i y_i \rvert \approx 2$, quindi la maggiorazione è $\lvert \hat{s} - s \rvert \le 2 \gamma_2 \approx 2^{-51} = 2s$. Questa ammette un errore relativo pari a 2, quindi non garantisce alcuna cifra corretta. In questo caso la somma calcolata è in realtà esatta, ma in generale la cancellazione distrugge l'accuratezza relativa.
:::

::: answer chk:nla-stability
1. Per l'@eq:nla-rule l'errore relativo è al massimo circa $10^{8} \cdot 10 \cdot 1.1 \cdot 10^{-16} \approx 10^{-7}$, quindi circa 7 cifre corrette.
2. Il passo 1 aggiunge la riga 1 alle righe 2 e 3, e il passo 2 aggiunge la riga 2 alla riga 3. Quindi $U = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 4 \end{bmatrix}$ e $\rho_3 = 4$.
3. $Q(v + e) - Qv = Qe$, e $\lVert Qe \rVert_2^2 = e^{\mathsf T} Q^{\mathsf T} Q e = \lVert e \rVert_2^2$.
:::

::: answer chk:nla-qr-algorithm
1. I sei elementi $(i, j)$ con $i > j + 1$: $(3, 1)$, $(4, 1)$, $(5, 1)$, $(4, 2)$, $(5, 2)$ e $(5, 3)$.
2. Per l'@eq:nla-qr-step la nuova matrice è $Q^{\mathsf T} H Q$ con $Q$ ortogonale, una similitudine.
3. L'elemento $(2, 1)$, che si riduce del fattore $9.9 / 10 = 0.99$ a ogni passo. L'elemento $(3, 2)$ si riduce di $1 / 9.9$.
:::

::: answer chk:nla-krylov
1. $A e_1 = e_2$ e $A^2 e_1 = e_3$, quindi $\mathcal{K}_3(A, e_1) = \operatorname{span}\{e_1, e_2, e_3\}$.
2. $H_k = Q_k^{\mathsf T} A Q_k$ è simmetrica. Una matrice simmetrica con zeri sotto la sottodiagonale ha zeri anche sopra la superdiagonale.
3. Il fattore è $99/101 \approx 0.980$. Serve $2 \cdot 0.980^k \le 10^{-10}$, quindi $k \approx \ln(2 \cdot 10^{10}) / 0.0198 \approx 1200$.
:::

::: answer chk:nla-randomized
1. 30 campioni, con probabilità 1.
2. $QQ^{\mathsf T} A$ ha rango al massimo $\ell$, e per il @thm:eckart-young ogni matrice $B$ di rango al massimo $\ell$ soddisfa $\lVert A - B \rVert_2 \ge \sigma_{\ell + 1}$.
3. Le quinte potenze: $1$, $0.9^5 \approx 0.590$ e $0.8^5 \approx 0.328$.
:::

## Esercizi

::: solution exr:nla-epsilon
1. Per `float32`, $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$ e $u = 2^{-24} \approx 6.0 \cdot 10^{-8}$, circa 7 cifre decimali. Per `bfloat16`, $\varepsilon_{\mathrm{mach}} = 2^{-7} \approx 7.8 \cdot 10^{-3}$ e $u \approx 3.9 \cdot 10^{-3}$, tra 2 e 3 cifre.
2. $1 + 2^{-53}$ si trova esattamente a metà tra $1$ e $1 + 2^{-52}$. Il caso di parità viene assegnato al numero con ultima cifra pari, cioè $1$. Quindi $\operatorname{fl}(1 + u) = 1$.
3. No. Per ogni $x$ con $u < x \le \varepsilon_{\mathrm{mach}}$ il numero $1 + x$ è più vicino a $1 + \varepsilon_{\mathrm{mach}}$ che a $1$, quindi $\operatorname{fl}(1 + x) > 1$. L'insieme di questi $x$ non ha minimo; il suo estremo inferiore è $u$.
:::

::: solution exr:nla-hessenberg-3
Prendiamo $v = (3, 4) - (-5, 0) = (8, 4)$, oppure $(2, 1)$ dopo una divisione per 4. Quindi $P = I - 2 vv^{\mathsf T} / v^{\mathsf T} v = \begin{bmatrix} -3/5 & -4/5 \\ -4/5 & 3/5 \end{bmatrix}$, e $P(3, 4) = (-5, 0)$. Moltiplicando le righe 2 e 3 di $A$ per $P$ si ottengono le righe $(-5, -3/5, -11/5)$ e $(0, -4/5, 2/5)$. Quindi le colonne 2 e 3 vengono combinate da $P$:
$$ H = \begin{bmatrix} 1 & -2 & -1 \\ -5 & 53/25 & -21/25 \\ 0 & 4/25 & 22/25 \end{bmatrix} . $$
L'elemento $(3, 1)$ è 0, quindi $H$ è di Hessenberg superiore, e la sua traccia è $1 + 53/25 + 22/25 = 4$, pari alla traccia di $A$.
:::

::: solution exr:nla-wilkinson-matrix
Tutti i candidati a pivot hanno modulo 1, quindi non si scambiano righe. Il passo 1 aggiunge la riga 1 alle righe 2, 3 e 4, e l'ultima colonna diventa $(1, 2, 2, 2)$. Il passo 2 aggiunge la riga 2 alle righe 3 e 4, e l'ultima colonna diventa $(1, 2, 4, 4)$. Il passo 3 aggiunge la riga 3 alla riga 4. Quindi
$$ U = \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 8 \end{bmatrix} , $$
$L$ ha $-1$ in ogni posizione sotto la diagonale, e $\rho_4 = 8 = 2^3$.
:::

::: solution exr:nla-krylov-dim
$\mathcal{K}_1 = \operatorname{span}\{(1, 1, 0)\}$. Poiché $Ab = (1, 2, 0)$, $\mathcal{K}_2$ è il piano $z = 0$. Poiché $A^2 b = (1, 4, 0)$ appartiene a tale piano, $\mathcal{K}_3 = \mathcal{K}_2$. Il vettore $b$ è una combinazione degli autovettori $e_1$ e $e_2$ soltanto, e il loro sottospazio generato è invariante per $A$. La soluzione $x = (1, \frac{1}{2}, 0)$ appartiene a $\mathcal{K}_2$, e per il @thm:nla-cg-optimal $x_2$ minimizza l'errore su $\mathcal{K}_2$, quindi $x_2 = x$.
:::

::: solution exr:nla-qr-by-hand
1. $H = QR$ con $Q = \frac{1}{\sqrt{5}} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$ e $R = \frac{1}{\sqrt{5}} \begin{bmatrix} 5 & 4 \\ 0 & -3 \end{bmatrix}$. Quindi $H' = RQ = \frac{1}{5} \begin{bmatrix} 13 & -6 \\ -6 & -3 \end{bmatrix}$. L'elemento $(2, 1)$ è passato da $2$ a $-1.2$. A lungo andare ogni passo lo moltiplica per circa $\lvert -1 / 3 \rvert$.
2. $H - I = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix} = QR$ con $Q = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $R = 2I$. Quindi $RQ + I = H$. Lo shift $1$ si trova esattamente a metà tra $3$ e $-1$, quindi il fattore $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ è 1.
3. $H - 3I = \begin{bmatrix} -2 & 2 \\ 2 & -2 \end{bmatrix} = QR$ con $Q = \frac{1}{\sqrt{2}} \begin{bmatrix} -1 & 1 \\ 1 & 1 \end{bmatrix}$ e $R = \begin{bmatrix} 2\sqrt{2} & -2\sqrt{2} \\ 0 & 0 \end{bmatrix}$. Quindi $RQ = \begin{bmatrix} -4 & 0 \\ 0 & 0 \end{bmatrix}$ e $H' = \begin{bmatrix} -1 & 0 \\ 0 & 3 \end{bmatrix}$. Quindi $h'_{21} = 0$ e $h'_{22} = 3$: un passo trova l'autovalore.
:::

::: solution exr:nla-cg-two-steps
Si parte con $r_0 = p_0 = (1, 2)$. Quindi $A p_0 = (6, 7)$, $\alpha_0 = 5/20 = 1/4$, $x_1 = (1/4, 1/2)$ e $r_1 = (-1/2, 1/4)$, con $r_1^{\mathsf T} r_0 = 0$. Poi $\beta_0 = (5/16)/5 = 1/16$ e $p_1 = (-7/16, 3/8)$, con $p_1^{\mathsf T} A p_0 = -42/16 + 21/8 = 0$. Quindi $A p_1 = (-11/8, 11/16)$, $\alpha_1 = (5/16)/(110/128) = 4/11$, e
$$ x_2 = \left( \tfrac{1}{4}, \tfrac{1}{2} \right) + \tfrac{4}{11} \left( -\tfrac{7}{16}, \tfrac{3}{8} \right) = \left( \tfrac{1}{11}, \tfrac{7}{11} \right) . $$
Infatti $A x_2 = (11/11, 22/11) = b$, e $r_2 = 0$.
:::

::: solution exr:nla-outer-product
I prodotti $1 \cdot 1 = 1$ e $1 \cdot (1 + \varepsilon) = 1 + \varepsilon$ sono esatti. Il prodotto $(1 + \varepsilon)^2 = 1 + 2\varepsilon + \varepsilon^2$ viene arrotondato a $1 + 2\varepsilon$, poiché il passo tra i numeri vicino a 1 è $\varepsilon$ e $\varepsilon^2 < \varepsilon / 2$. Quindi
$$ \operatorname{fl}(x y^{\mathsf T}) = \begin{bmatrix} 1 & 1 + \varepsilon \\ 1 + \varepsilon & 1 + 2\varepsilon \end{bmatrix} , \qquad \det = 1 + 2\varepsilon - (1 + \varepsilon)^2 = -\varepsilon^2 \neq 0 . $$
Ogni elemento ha un errore relativo al massimo $u$, per l'@eq:nla-model. Ma una matrice $\hat{x} \hat{y}^{\mathsf T}$ ha rango al massimo 1, quindi la matrice calcolata non è il prodotto esterno esatto di due vettori, vicini o no a $x$ e $y$.
:::

::: solution exr:nla-ritz-bounds
In aritmetica esatta $T_k = Q_k^{\mathsf T} A Q_k$ è il blocco principale $k \times k$ di $T_{k + 1}$. Per il @cor:man-interlacing gli autovalori di $T_k$ si interlacciano con quelli di $T_{k + 1}$, quindi $\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max}$. Per la seconda disuguaglianza, $\theta^{(k)}_{\max}$ è il valore massimo di $y^{\mathsf T} T_k y / y^{\mathsf T} y$ per il @thm:rayleigh. Con $x = Q_k y$ si ha $x^{\mathsf T} x = y^{\mathsf T} y$ e $x^{\mathsf T} A x = y^{\mathsf T} T_k y$. Quindi $\theta^{(k)}_{\max}$ è un valore del quoziente di Rayleigh di $A$, che è al massimo $\lambda_{\max}(A)$.
:::

::: solution exr:nla-qr-power
Per $k = 1$: $A = Q_1 R_1$, e $H_1 = R_1 Q_1 = Q_1^{\mathsf T} A Q_1$. Supponiamo valide entrambe le affermazioni per $k - 1$. Quindi $H_k = R_k Q_k = Q_k^{\mathsf T} H_{k - 1} Q_k = Q_k^{\mathsf T} \bar{Q}_{k - 1}^{\mathsf T} A \bar{Q}_{k - 1} Q_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$. Per le potenze, $A \bar{Q}_{k - 1} = \bar{Q}_{k - 1} H_{k - 1} = \bar{Q}_{k - 1} Q_k R_k$. Quindi
$$ A^k = A \bar{Q}_{k - 1} \bar{R}_{k - 1} = \bar{Q}_{k - 1} Q_k R_k \bar{R}_{k - 1} = \bar{Q}_k \bar{R}_k . $$
:::

::: solution exr:nla-rsvd-exact
Una singola esecuzione ha prodotto $0.158$ per $\ell = 4$, $2.0 \cdot 10^{-15}$ per $\ell = 5$ e $1.5 \cdot 10^{-15}$ per $\ell = 8$. Per $\ell = 4$ la matrice $QQ^{\mathsf T} A$ ha rango al massimo 4, quindi per il @thm:eckart-young l'errore è almeno $\sigma_5 = 1/16$. Quattro campioni casuali non trovano il sottospazio ottimale di dimensione 4, quindi l'errore è maggiore. Per $\ell = 5$, la @prop:nla-range-exact afferma che i campioni generano l'immagine di $A$, e l'errore è dovuto all'arrotondamento. Per $\ell = 8$ i campioni aggiuntivi non aggiungono nulla all'immagine, e l'errore resta al livello dell'arrotondamento.
:::

::: hint exr:nla-tridiagonal
Se $A$ è simmetrica, anche $Q^{\mathsf T} A Q$ lo è, e una matrice di Hessenberg simmetrica è tridiagonale. Per il passo QR usa insieme l'@eq:nla-qr-step e il @thm:nla-qr-step. Memorizza solo la diagonale e la sottodiagonale, e conta gli elementi che ogni rotazione modifica.
:::

::: hint exr:nla-shift-exact
Le prime $n - 1$ colonne di $H - sI$ sono indipendenti, perché gli elementi della sottodiagonale sono diversi da zero. Quindi le rotazioni forniscono una $R$ i cui primi $n - 1$ elementi diagonali sono diversi da zero, e $\det R = 0$ impone $r_{nn} = 0$. Allora l'ultima riga di $R$, e di $RQ$, è 0.
:::

::: hint exr:nla-lanczos-from-arnoldi
Nel metodo di Arnoldi $h_{ij} = q_i^{\mathsf T} A q_j$. Poiché $H_k$ è simmetrica e tridiagonale, $h_{ij} = 0$ per $i < j - 1$, e $h_{j - 1, j} = h_{j, j - 1} = \beta_{j - 1}$.
:::

::: hint exr:nla-cg-chebyshev
L'applicazione $\lambda \mapsto (\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})$ manda $[\lambda_{\min}, \lambda_{\max}]$ su $[-1, 1]$, dove $\lvert T_k \rvert \le 1$, e manda 0 in $z = (\kappa + 1)/(\kappa - 1)$. Per $z > 1$, $T_k(z) = \frac{1}{2}\bigl((z + \sqrt{z^2 - 1})^k + (z - \sqrt{z^2 - 1})^k\bigr)$, e $z + \sqrt{z^2 - 1} = (\sqrt{\kappa} + 1)/(\sqrt{\kappa} - 1)$.
:::
