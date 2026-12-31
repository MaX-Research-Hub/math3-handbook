---
title: Operatori di convoluzione
source: content/G12-lie-groups/07-peter-weyl-theorem/03-pewe-convolution.md
source_hash: "d151da9e"
translator: agent
reviewed_by: ""
---

Il gruppo $G$ agisce sulle funzioni su $G$ da due lati. Per $a \in G$ sia
$$ (L_ah)(g) = h(a^{-1}g) , \qquad (R_ah)(g) = h(ga) . $$ {#eq:pewe-translations}
Allora $L_aL_b = L_{ab}$ e $R_aR_b = R_{ab}$, e ogni $L_a$ commuta con ogni $R_b$. In $L^2(G)$ queste applicazioni sono unitarie, perché $\mu_G$ è invariante da tutti e due i lati.

::: definition def:pewe-regular (Rappresentazione regolare) {lean="none: this library has the action only on functions, not on the square integrable classes"}
La **rappresentazione regolare su $L^2(G)$** è l'azione di $G$ con le applicazioni $R_a$. La rappresentazione regolare a sinistra è l'azione con le applicazioni $L_a$.
:::

Queste azioni sono continue: per ogni $h \in L^2(G)$ l'applicazione $a \mapsto R_ah$ da $G$ a $L^2(G)$ è continua. Per $h$ continua questo segue dalla continuità uniforme di $h$ sullo spazio compatto $G$, anche nella norma suprema. Per un $h$ e $\varepsilon > 0$ scegli una funzione continua $h_1$ con $\lVert h - h_1 \rVert < \varepsilon$ (@thm:rmk-cc-dense). Allora $\lVert R_ah - R_bh \rVert \le 2\varepsilon + \lVert R_ah_1 - R_bh_1 \rVert$, e l'ultimo termine è minore di $\varepsilon$ se $b$ è vicino a $a$.

## Convoluzione

::: definition def:pewe-convolution (Convoluzione)
Per $f, h \in L^2(G)$ la **convoluzione su un gruppo compatto** è
$$ (f * h)(g) = \int_G f(x)\,h(x^{-1}g) \, dx = \int_G f(gy^{-1})\,h(y) \, dy . $$ {#eq:pewe-convolution}
:::

::: lean def:pewe-convolution
:::

La seconda forma deriva da $x = gy^{-1}$, e questa sostituzione lascia invariata $\mu_G$. Se $f, h \ge 0$ sono le densità di due elementi casuali indipendenti $g_2$ e $g_1$ di $G$, allora $f * h$ è la densità di $g_2g_1$.

::: proposition prop:pewe-convolution (Regole della convoluzione) {lean="none: this library has the convoluzione, but not these rules"}
Siano $f, h, k \in L^2(G)$.

1. L'integrale esiste per ogni $g$, la funzione $f * h$ è continua, e $\lVert f * h \rVert_\infty \le \lVert f \rVert\,\lVert h \rVert$.
2. $(f * h) * k = f * (h * k)$.
3. $L_a(f * h) = (L_af) * h$ e $R_a(f * h) = f * (R_ah)$ per $a \in G$.
4. Posto $f^*(g) = \overline{f(g^{-1})}$, si ha $\langle f * h, k \rangle = \langle h, f^* * k \rangle$.
5. Siano $V$ e $V'$ irriducibili. Per $v, w \in V$ e $v', w' \in V'$ la convoluzione $\varphi_{v,w} * \varphi_{v',w'}$ è $0$ se $V \not\cong V'$. Se $V = V'$, vale
$$ \varphi_{v,w} * \varphi_{v',w'} = \frac{\langle v', w \rangle}{d_V}\,\varphi_{v,w'} . $$ {#eq:pewe-coefficient-convolution}
:::

::: proof
1\. La funzione $x \mapsto h(x^{-1}g)$ ha la stessa norma di $h$. Quindi la disuguaglianza di Cauchy-Schwarz dà l'esistenza dell'integrale e la limitatezza. Se $f$ è continua, allora la seconda forma nell'@eq:pewe-convolution e la continuità uniforme di $f$ mostrano che $f * h$ è continua. Per un $f$ scegli una successione continua $f_n \to f$ in $L^2(G)$. Allora $f_n * h \to f * h$ uniformemente per la limitatezza, quindi il limite è continuo.

2\. Per funzioni continue tutti e due i membri in $g$ sono il doppio integrale di $f(x)\,h(x^{-1}y)\,k(y^{-1}g)$, per il @thm:fub-fubini e la sostituzione $y \to xy$. Per la parte 1 tutti e due i membri dipendono continuamente da $f, h, k \in L^2(G)$, e le funzioni continue sono dense.

3\. $(f * h)(a^{-1}g) = \int f(x)\,h(x^{-1}a^{-1}g) \, dx = \int f(a^{-1}y)\,h(y^{-1}g) \, dy$ con $y = ax$. La seconda regola è la definizione con $ga$ al posto di $g$.

4\. Possiamo prendere funzioni continue. Con $g = xy$ il primo membro è il doppio integrale di $\overline{h(y)}\;\overline{f(x)}\,k(xy)$. Sostituisci $x$ con $x^{-1}$. L'integrale in $x$ diventa allora $\int f^*(x)\,k(x^{-1}y) \, dx = (f^* * k)(y)$.

5\. Poiché $\langle v', x^{-1}gw' \rangle = \langle xv', gw' \rangle = \overline{\langle gw', xv' \rangle}$, il valore in $g$ è $\int \overline{\langle gw', xv' \rangle}\,\langle v, xw \rangle \, dx$. Applica ora il @thm:pewe-orthogonality.
:::

La parte 5 è la moltiplicazione tra matrici, a meno del fattore $1/d_V$. Con $\chi_V = \sum_i \varphi_{e_i,e_i}$ essa dà
$$ \chi_V * \varphi = \varphi * \chi_V = \frac{1}{d_V}\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \chi_V * \varphi = \varphi * \chi_V = 0 \quad (\varphi \in \mathcal{M}(V'), \; V' \not\cong V) . $$ {#eq:pewe-character-convolution}
Quindi $h \mapsto d_V \, h * \chi_V$ lascia invariante $\mathcal{M}(V)$ e annulla ogni $\mathcal{M}(V')$ con $V' \not\cong V$.

## Una funzione stretta è quasi l'identità

Se $k \ge 0$ ha integrale $1$, allora $(k * h)(g)$ è una media di valori di $h$. Se $k$ si annulla fuori da un intorno piccolo di $e$, allora contano solo i valori vicini a $g$ (@fig:pewe-kernel).

::: figure fig:pewe-kernel {fig=g12-pewe-kernel width=1.0}
Convoluzione sulla circonferenza. A sinistra: una funzione $k \ge 0$ di integrale $1$ che si annulla fuori da un arco di $30^\circ$ su ciascun lato di $e$. A destra: un gradino $h$ (tratteggiata) e la funzione continua $k * h$. Le due differiscono solo vicino ai salti del gradino.
:::

::: lemma lem:pewe-narrow (Funzioni strette) {lean="none: the proof is long and is left to a later pass"}
Per $h \in C(G)$ e $\varepsilon > 0$ esiste una funzione continua $k \ge 0$ con $\int_G k \, dg = 1$ e $k(g^{-1}) = k(g)$ tale che $\lVert k * h - h \rVert_\infty \le \varepsilon$.
:::

::: proof
L'applicazione $x \mapsto L_xh$ è continua nella norma suprema. Quindi esiste $r > 0$ tale che $\lVert L_xh - h \rVert_\infty \le \varepsilon$ se $d(x, e) < r$ oppure $d(x^{-1}, e) < r$, dove $d$ è la metrica di $G$. Sia $k_0(x) = \max(0, r - d(x, e))$, e sia $k$ dato da $k_0(x) + k_0(x^{-1})$ diviso per il suo integrale. Allora $k(x) = 0$ a meno che $\lVert L_xh - h \rVert_\infty \le \varepsilon$. Quindi $|(k * h)(g) - h(g)| \le \int k(x)\,|h(x^{-1}g) - h(g)| \, dx \le \varepsilon$.
:::

## L'operatore di una funzione continua

Per $k \in C(G)$ sia $T_k \colon L^2(G) \to L^2(G)$ l'operatore $T_kh = k * h$. Un [[operatore compatto|operatore compatto]] manda ogni successione limitata in una successione con una sottosuccessione convergente.

::: lemma lem:pewe-compact (Gli operatori di convoluzione sono compatti) {lean="none: Mathlib has compact operators, but not the compactness of convoluzione operators on a compact group"}
Sia $k \in C(G)$. Allora i valori di $T_k$ sono funzioni continue, $T_kR_a = R_aT_k$ per ogni $a \in G$, e $T_k$ è un operatore compatto. Se $k(g^{-1}) = \overline{k(g)}$, allora $T_k$ è autoaggiunto.
:::

::: proof
Le prime due affermazioni e l'ultima sono le parti 1, 3 e 4 della @prop:pewe-convolution. Per la compattezza scrivi $(T_kh)(g) = \int K(g, y)\,h(y) \, dy$ con $K(g, y) = k(gy^{-1})$. Questo nucleo è continuo sullo spazio metrico compatto $G \times G$. Le somme finite $\sum_i u_i(g)\,v_i(y)$ con $u_i, v_i \in C(G)$ formano un'algebra. Contiene le costanti e il coniugato di ogni elemento. Separa i punti, perché $C(G)$ separa i punti di $G$. Quindi per il teorema di Stone e Weierstrass (@thm:sw-complex) esistono somme $K_n$ di questo tipo con $\lVert K_n - K \rVert_\infty \to 0$.

L'operatore con nucleo $K_n = \sum_i u_iv_i$ manda $h$ in $\sum_i \big( \int v_ih \, dy \big)u_i$. Ha immagine a dimensione finita, quindi è compatto. La sua distanza da $T_k$ nella norma operatore è al più $\lVert K_n - K \rVert_\infty$. Quindi $T_k$ è limite di operatori compatti, ed è compatto per la @prop:fred-ideal.
:::

Il teorema spettrale per gli operatori compatti autoaggiunti (@thm:cst-spectral) si applica a $T_k$. Quindi $L^2(G)$ è la somma ortogonale del nucleo di $T_k$ e degli autospazi per gli autovalori $\lambda \ne 0$, che hanno dimensione finita. Ciascun autospazio è invariante per tutte le $R_a$, perché $T_k$ commuta con esse.

Se $k$ è inoltre una funzione di classe, conosciamo gli autovalori. Per $\varphi = \varphi_{v,w} \in \mathcal{M}(V)$ si ha $(k * \varphi)(g) = \int k(x)\,\langle xv, gw \rangle \, dx = \langle Bv, gw \rangle$, dove $B = \int \overline{k(x)}\,x|_V \, dx$. Questo $B$ commuta con $G$. Per una $V$ irriducibile è uno scalare di traccia $\int \overline{k}\,\chi_V \, dg$. Quindi
$$ k * \varphi = \lambda_V\,\varphi \quad (\varphi \in \mathcal{M}(V)) , \qquad \lambda_V = \frac{1}{d_V}\int_G k\,\overline{\chi_V} \, dg . $$ {#eq:pewe-eigenvalue}
Lo spazio $\mathcal{M}(V)$ di dimensione $d_V^2$ appartiene all'autovalore $\lambda_V$.

::: example ex:pewe-eigenvalues (Autovalori su $SO(3)$)
Su $SO(3)$ prendiamo la funzione di classe $k = c\cos^{2m}\frac\theta2$, dove $\theta$ è l'angolo della rotazione e $c$ rende l'integrale $1$. Su $SU(2)$ la funzione $(2\cos\frac\theta2)^{2m}$ è il carattere del prodotto tensoriale di $2m$ copie di $V_1 = \mathbb{C}^2$. La matrice diagonale con gli elementi $e^{\pm i\theta/2}$ ha lì l'autovalore $e^{ij\theta}$ esattamente $\binom{2m}{m-j}$ volte. Così per $l \le m$ lo spazio $V_{2l}$ compare $\binom{2m}{m-l} - \binom{2m}{m-l-1} = \frac{2l+1}{m+l+1}\binom{2m}{m-l}$ volte. Dividi per $2l + 1$, e poi per il valore per $l = 0$, che appartiene a $\int k = 1$. Quindi
$$ \lambda_{2l} = \frac{m!\,(m + 1)!}{(m - l)!\,(m + l + 1)!} \quad (l \le m) , \qquad \lambda_{2l} = 0 \quad (l > m) . $$ {#eq:pewe-lambda}
Per $m = 4$ gli autovalori sono $1$, $\frac23$, $\frac27$, $\frac1{14}$ e $\frac1{126}$, con le molteplicità $1$, $9$, $25$, $49$ e $81$ (@fig:pewe-eigen). L'immagine di $T_k$ ha dimensione $165$. Per un $m$ più grande la funzione $k$ è più stretta, e $\lambda_{2l} \to 1$ per $m \to \infty$ con $l$ fisso.
:::

::: figure fig:pewe-eigen {fig=g12-pewe-eigen width=0.95}
Gli autovalori $\lambda_{2l}$ dell'operatore $T_k$ su $L^2(SO(3))$ per $k = c\cos^{2m}\frac\theta2$ con $m = 4$ (punti) e $m = 20$ (cerchi). I numeri sono le dimensioni $(2l + 1)^2$ degli spazi $\mathcal{M}(V_{2l})$.
:::

::: check chk:pewe-convolution
1. Sia $1$ la funzione costante. Quanto vale $1 * h$?
2. Sia $G$ finito con $N$ elementi e $k = N$ in $e$ e $0$ in tutti gli altri punti. Quanto vale $T_k$? Perché questo non è in contraddizione con la compattezza?
3. Dimostra che $\chi_V * h = h * \chi_V$ per ogni $h \in L^2(G)$.
:::
