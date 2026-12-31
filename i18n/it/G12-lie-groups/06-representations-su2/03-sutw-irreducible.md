---
title: Le rappresentazioni V_m
source: content/G12-lie-groups/06-representations-su2/03-sutw-irreducible.md
source_hash: "2f7dfb04"
translator: agent
reviewed_by: ""
---

Il gruppo $SU(2)$ è formato dalle matrici
$$ g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix} , \qquad |a|^2 + |b|^2 = 1 . $$ {#eq:sutw-element}
agisce sui vettori colonna $z = (z_1, z_2)$ di $\mathbb{C}^2$, e quindi sulle funzioni di $z$. Per $m \ge 0$ sia $V_m$ lo spazio dei polinomi omogenei di grado $m$ in $z_1, z_2$, con
$$ (gp)(z) = p(g^{-1}z) = p(\bar a z_1 - bz_2, \; \bar b z_1 + az_2) . $$ {#eq:sutw-action}
Abbiamo incontrato questa rappresentazione nell'@ex:lcor-su2-reps. La sua dimensione è $m + 1$. Prendi la base
$$ p_j = \frac{z_2^{m - j}(-z_1)^j}{\sqrt{(m - j)! \, j!}} , \qquad j = 0, 1, \dots, m . $$ {#eq:sutw-basis}

Le matrici diagonali $d(t) = \operatorname{diag}(e^{it}, e^{-it})$ formano una circonferenza $T$ in $SU(2)$. Per la (@eq:sutw-action)
$$ d(t)p_j = e^{i(m - 2j)t}p_j . $$ {#eq:sutw-torus-action}
I numeri $m, m - 2, \dots, -m$ sono i [pesi]{.idx} di $V_m$, e $p_j$ è un vettore di peso $m - 2j$.

## L'azione dell'algebra di Lie

Per $X \in \mathfrak{su}(2)$ e $v$ in una rappresentazione, scriviamo $Xv$ per la derivata di $\exp(tX)v$ in $t = 0$. Questa è una [[lie-representation|rappresentazione]] di $\mathfrak{su}(2)$. Ogni matrice in $\mathfrak{sl}(2, \mathbb{C})$ è $X + iY$ con $X, Y \in \mathfrak{su}(2)$ unici (@eq:gliea-skew-hermitian), e per $(X + iY)v = Xv + i(Yv)$ agisce anche l'algebra $\mathfrak{sl}(2, \mathbb{C})$. Su $V_m$ la regola di derivazione del composto dà, per le matrici $H, E, F$ dell'@eq:lgp-sl2-brackets,
$$ H = -z_1\frac{\partial}{\partial z_1} + z_2\frac{\partial}{\partial z_2} , \qquad E = -z_2\frac{\partial}{\partial z_1} , \qquad F = -z_1\frac{\partial}{\partial z_2} . $$ {#eq:sutw-operators}
Applica ciò alla base e otteniamo
$$ Hp_j = (m - 2j)p_j , \quad Ep_j = \sqrt{j(m - j + 1)}\,p_{j-1} , \quad Fp_j = \sqrt{(j + 1)(m - j)}\,p_{j+1} , $$ {#eq:sutw-ladder}
dove $p_{-1} = p_{m+1} = 0$ (@fig:sutw-weights). Il segno e la radice nell'@eq:sutw-basis rendono questi fattori positivi e uguali per $E$ e $F$.

::: figure fig:sutw-weights {fig=g12-sutw-weights width=0.9}
I pesi di $V_4$ su una retta. $E$ sale di due passi e $F$ scende di due passi. I numeri sono i fattori della (@eq:sutw-ladder).
:::

::: proposition prop:sutw-scalar-product (Il prodotto scalare) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
Il prodotto scalare su $V_m$ per cui $p_0, \dots, p_m$ è una base ortonormale è invariante per $SU(2)$.
:::

::: proof
Per la (@eq:sutw-ladder) $H$ è autoaggiunta e $E^* = F$. Una matrice in $\mathfrak{su}(2)$ è $X = isH + \beta E - \bar\beta F$ con $s \in \mathbb{R}$ e $\beta \in \mathbb{C}$. Quindi $X^* = -isH + \bar\beta F - \beta E = -X$ su $V_m$. Quindi $\exp X$ agisce come un'applicazione unitaria. Le esponenziali generano il gruppo connesso $SU(2)$ (@lem:lgp-generated).
:::

## La classificazione

::: theorem thm:sutw-irreducible (Le rappresentazioni irriducibili) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
1. Ciascun $V_m$ è una rappresentazione irriducibile di $SU(2)$.
2. Ognuna rappresentazione complessa irriducibile di $SU(2)$ di dimensione finita è isomorfa a esattamente un $V_m$.
3. La rappresentazione $V_m$ deriva da una rappresentazione di $SO(3)$ esattamente quando $m$ è pari. Gli spazi $V_{2l}$ con $l \ge 0$, di dimensione $2l + 1$, sono tutte le rappresentazioni complesse irriducibili di $SO(3)$ di dimensione finita.
:::

::: proof
*Parte 1.* Sia $U \ne 0$ un sottospazio invariante di $V_m$. Per $u \in U$ la derivata $Xu$ di una curva in $U$ appartiene a $U$. Quindi $H$, $E$ e $F$ lasciano invariante $U$. Allora $U$ contiene un autovettore di $H$, che è un qualche $p_j$ a meno di un fattore, perché gli autovalori $m - 2j$ sono distinti. Per la (@eq:sutw-ladder) $E$ e $F$ conducono da $p_j$ a tutti gli altri $p_k$. Quindi $U = V_m$.

*Parte 2.* Sia $V$ irriducibile di dimensione finita. L'omomorfismo $SU(2) \to GL(V)$ è liscio (@thm:gexp-continuous-smooth), quindi $\mathfrak{sl}(2, \mathbb{C})$ agisce su $V$. Se questa algebra lascia invariante un sottospazio $U$, allora ogni $\exp X$ con $X \in \mathfrak{su}(2)$ lascia invariante $U$. Questi elementi generano il gruppo connesso $SU(2)$, quindi $U = 0$ oppure $U = V$. Quindi $V$ è un modulo irriducibile di $\mathfrak{sl}(2, \mathbb{C})$. La dimostrazione della parte 1 mostra lo stesso per $V_m$. Per il @thm:sltw-classification esiste un modulo irriducibile in ogni dimensione a meno di isomorfismo. Quindi ponendo $m = \dim V - 1$ esiste una biiezione lineare $A \colon V_m \to V$ che commuta con l'algebra. Allora $A$ commuta con $\exp X$ per $X \in \mathfrak{su}(2)$, e quindi con tutto $SU(2)$. Valori diversi di $m$ danno dimensioni diverse.

*Parte 3.* L'omomorfismo $\rho \colon SU(2) \to SO(3)$ è surgettivo e ha nucleo $\{1, -1\}$ (@thm:lgp-su2-so3). L'elemento $-1$ agisce su $V_m$ con $p(z) \mapsto p(-z) = (-1)^mp(z)$. Se l'azione di $g$ dipende solo da $\rho(g)$, allora $-1$ agisce come $1$, quindi $m$ è pari. Viceversa, sia $m$ pari. Allora $\rho(g) \mapsto (g \text{ su } V_m)$ è un omomorfismo ben definito. È continuo, perché $SO(3)$ è il quoziente $SU(2)/\{1, -1\}$. Una rappresentazione di $SO(3)$ e la sua composizione con $\rho$ hanno gli stessi sottospazi invarianti, quindi la parte 2 dà l'ultima affermazione.
:::

Per il @cor:lhaa-complete-reducibility ogni rappresentazione $V$ di $SU(2)$ di dimensione finita è una somma di spazi $V_m$. Scrivi $V \cong \bigoplus_m a_mV_m$, dove $a_m$ è la molteplicità di $V_m$.

## Le rotazioni

Fissa l'applicazione $\rho$. Al punto $(x, y, z) \in \mathbb{R}^3$ corrisponde la matrice
$$ M(x, y, z) = \begin{pmatrix} iz & -y + ix \\ y + ix & -iz \end{pmatrix} \in \mathfrak{su}(2) , \qquad M(\rho(g)v) = g\,M(v)\,g^{-1} . $$ {#eq:sutw-rotation}
Questa è l'applicazione del @thm:lgp-su2-so3 per la base ortonormale destrorsa $-k, j, i$ dei quaternioni immaginari: $M(x, y, z)$ è la matrice del quaternione $-xk + yj + zi$ nella (@eq:lgp-quaternion-matrix). Quindi $\cos\frac\theta2 + \sin\frac\theta2\,\mathbf{n}$ va nella rotazione di angolo $\theta$ attorno a $\mathbf{n}$. In particolare
$$ d(t) \mapsto \text{la rotazione di angolo } 2t \text{ attorno all'asse } z , \qquad r(\beta) = \begin{pmatrix} \cos\frac\beta2 & -\sin\frac\beta2 \\ \sin\frac\beta2 & \cos\frac\beta2 \end{pmatrix} \mapsto \text{la rotazione di angolo } \beta \text{ attorno all'asse } y . $$ {#eq:sutw-turns}

::: pitfall pit:sutw-half-angle (Il fattore 2)
Il parametro $t$ di $d(t)$ è la metà dell'angolo $\theta = 2t$ della rotazione. Quindi $d(t)$ agisce su $p_j$ con $e^{i(m - 2j)t} = e^{i(m/2 - j)\theta}$, e $m/2 - j$ è un intero esattamente quando $m$ è pari.
:::

::: example ex:sutw-small ($V_1$ e $V_2$)
Per $m = 1$ la base è $p_0 = z_2$, $p_1 = -z_1$. Per la (@eq:sutw-action) $gp_0 = \bar bz_1 + az_2 = ap_0 - \bar bp_1$ e $gp_1 = bp_0 + \bar ap_1$. Quindi la matrice di $g$ è $g$ stesso, e $V_1 \cong \mathbb{C}^2$.

Per $m = 2$ lo spazio $V_2$ è isomorfo a $\mathbb{C}^3$ con le rotazioni $\rho(g)$. Scritte come funzioni lineari su $\mathbb{R}^3$, la base è
$$ p_0 = -\tfrac{1}{\sqrt2}(x - iy) , \qquad p_1 = z , \qquad p_2 = \tfrac{1}{\sqrt2}(x + iy) . $$ {#eq:sutw-linear-functions}
La rotazione di angolo $\theta$ attorno all'asse $z$ trasforma la funzione $x - iy$ in $e^{i\theta}(x - iy)$, quindi il suo peso è $2$. Quindi lo spazio contiene un qualche $V_m$ con $m \ge 2$, e poiché la sua dimensione è $3$, è $V_2$. L'operatore $F$ dà $Fp_0 = \sqrt2\,p_1$ e $Fp_1 = \sqrt2\,p_2$, come nella (@eq:sutw-ladder).
:::

::: check chk:sutw-irreducible
1. Quali $V_m$ sono rappresentazioni di $SO(3)$, e quali sono le loro dimensioni?
2. Trova i pesi di $V_3$ e calcola $EFp_0$.
3. Lo spazio reale dei polinomi reali di grado $m$ in $z_1, z_2$ è invariante per $SU(2)$?
:::
