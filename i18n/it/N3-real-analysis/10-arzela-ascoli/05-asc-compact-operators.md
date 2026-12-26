---
title: Operatori compatti
source: content/N3-real-analysis/10-arzela-ascoli/05-asc-compact-operators.md
source_hash: "debc1617"
translator: agent
reviewed_by: ""
---

L'operatore integrale della @sec:nsp-operators manda la palla unitaria di $C[a, b]$ in una famiglia limitata ed equicontinua, che è relativamente compatta per il teorema di Arzelà-Ascoli. Questa sezione dà un nome alle applicazioni lineari di questo tipo e dimostra che gli operatori integrali hanno questa proprietà.

::: definition def:asc-compact-operator (Operatore compatto)
Siano $V$ e $W$ spazi normati e sia $B = \{ x \in V : \lVert x \rVert \le 1 \}$ la palla unitaria chiusa di $V$. Un'applicazione lineare $T \colon V \to W$ è un **operatore compatto** quando l'insieme $T(B)$ è relativamente compatto in $W$.
:::

::: lean def:asc-compact-operator
:::

Dalla definizione seguono subito tre fatti. Primo, un operatore compatto è limitato, poiché un insieme relativamente compatto è limitato e $\lVert Tx \rVert \le \sup T(B)$ per $\lVert x \rVert \le 1$. Secondo, un insieme limitato $A \subseteq V$ è contenuto in una palla $rB$, così $T(A) \subseteq r T(B)$ è anch'esso relativamente compatto. Terzo, per la @prop:asc-relatively-compact, $T$ è compatto esattamente quando per ogni successione limitata $(x_n)$ in $V$ la successione $(T x_n)$ ammette una sottosuccessione convergente in $W$. Il limite non deve per forza essere della forma $Tx$.

::: example ex:asc-compact-operators (Compatti e non compatti)
1. Un'applicazione lineare limitata $T$ con immagine $T(V)$ di dimensione finita è un [operatore di rango finito]{.idx}. È compatto. L'insieme $T(B)$ è limitato nello spazio di dimensione finita $T(V)$ e la sua chiusura in $T(V)$ è chiusa e limitata, quindi è compatta per il @cor:nsp-finite-dim.
2. L'applicazione identità di uno spazio normato $V$ di dimensione infinita non è compatta, poiché la palla unitaria chiusa di $V$ non è compatta (@cor:nsp-compact-ball).
3. Su $\ell^2$, sia $D(x_1, x_2, x_3, \dots) = (x_1, x_2/2, x_3/3, \dots)$. Per $\lVert x \rVert_2 \le 1$ l'immagine $y = Dx$ soddisfa $|y_n| \le 1/n$. L'insieme degli $y \in \ell^2$ con $|y_n| \le 1/n$ per ogni $n$ è compatto per l'@exr:cpt-l2-tails, poiché $\sum 1/n^2$ converge. Dunque $D$ è compatto. L'applicazione $x \mapsto (x_1, x_2, x_3, \dots)$ senza pesi è l'identità, che non è compatta.
:::

## Operatori integrali

Sia $k$ una funzione continua sul quadrato $[a, b]^2$ e sia $T$ l'operatore integrale
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$ {#eq:asc-integral-operator}

::: theorem thm:asc-integral-operator (Gli operatori integrali sono compatti)
L'operatore integrale dell'@eq:asc-integral-operator è un operatore compatto su $C[a, b]$ con la norma del sup, e $\lVert T \rVert \le (b - a) \max |k|$.
:::

::: proof
Sia $B$ la palla unitaria chiusa di $C[a, b]$ e poniamo $M = \max |k|$. Per $f \in B$ e ogni $x$ si ha $|Tf(x)| \le (b - a) M$. Dunque $T(B)$ è un insieme limitato e ne segue la maggiorazione di $\lVert T \rVert$. Il quadrato è compatto, quindi $k$ è uniformemente continua per il @thm:mcont-heine-cantor. Sia $\varepsilon > 0$ e scegliamo $\delta > 0$ tale che $|k(x, y) - k(x', y)| < \varepsilon$ per ogni $y$ quando $|x - x'| < \delta$. Per $f \in B$ e $|x - x'| < \delta$,
$$ |Tf(x) - Tf(x')| \le \int_a^b |k(x, y) - k(x', y)| \, |f(y)| \, dy \le (b - a) \varepsilon . $$
Il numero $\delta$ non dipende da $f$, quindi $T(B)$ è uniformemente equicontinuo. Per il @thm:asc-arzela-ascoli, $T(B)$ è relativamente compatto in $C[a, b]$.
:::

La dimostrazione usa soltanto $|f| \le 1$ e gli integrali di $k(x, \cdot) f$. Mostra dunque che $T$ manda le funzioni con $|f| \le 1$ integrabili nel senso di N1 in un insieme relativamente compatto di $C[a, b]$. Funzioni irregolari hanno immagini lisce, e la @fig:asc-integral-operator lo mostra per il nucleo
$$ k(x, y) = \min(x, y) - xy \qquad (0 \le x, y \le 1) . $$
Per questo nucleo la funzione $u = Tf$ risolve $-u'' = f$ con $u(0) = u(1) = 0$. Sia $s_n(y)$ il segno di $\sin(n \pi y)$, un'onda quadra con $n$ tratti. Due qualsiasi degli $s_n$ differiscono di $2$ in un punto, quindi nessuna sottosuccessione di $(s_n)$ converge uniformemente. Le immagini $T s_n$ sono lisce, con massimi $1/(8n^2)$, e convergono uniformemente a $0$.

::: figure fig:asc-integral-operator {fig=n3-asc-integral-operator width=1}
L'operatore integrale con nucleo $\min(x, y) - xy$ su $[0, 1]^2$. (a) Le onde quadre $s_2$ e $s_5$, dove $s_n(y)$ è il segno di $\sin(n \pi y)$. Due onde quadre qualsiasi differiscono di $2$ in qualche punto, quindi nessuna sottosuccessione converge uniformemente. Smussando i salti diventerebbero continue, con lo stesso aspetto. (b) Le immagini $T s_1$, $T s_2$ e $T s_5$, dove $s_1 = 1$ e $T s_1(x) = x(1 - x)/2$. Le immagini sono lisce e i loro massimi $\tfrac18$, $\tfrac1{32}$ e $\tfrac1{200}$ tendono a $0$.
:::

## Limiti di operatori compatti

Gli operatori compatti da $V$ a $W$ formano un sottoinsieme dello spazio $L(V, W)$ della @def:nsp-operator-norm. Una somma di due operatori compatti è compatta. Quando $W$ è completo, anche un limite di operatori compatti nella norma operatore è compatto.

::: proposition prop:asc-compact-limit (Limiti di operatori compatti)
Sia $V$ uno spazio normato e sia $W$ uno spazio di Banach. Siano $T_n \colon V \to W$ operatori compatti e sia $T \in L(V, W)$ con $\lVert T_n - T \rVert \to 0$. Allora $T$ è compatto.
:::

::: proof
Per il punto 2 della @prop:asc-relatively-compact basta mostrare che $T(B)$ è totalmente limitato. Sia $\varepsilon > 0$ e scegliamo $n$ tale che $\lVert T_n - T \rVert < \varepsilon/2$. L'insieme $T_n(B)$ è relativamente compatto, quindi è totalmente limitato, e ammette una $\varepsilon/2$-rete finita $\{ w_1, \dots, w_m \}$. Sia $x \in B$. Qualche $w_j$ soddisfa $\lVert T_n x - w_j \rVert < \varepsilon/2$, e inoltre $\lVert Tx - T_n x \rVert < \varepsilon/2$. Dunque $\lVert Tx - w_j \rVert < \varepsilon$, e i punti $w_j$ formano una $\varepsilon$-rete finita di $T(B)$.
:::

::: lean prop:asc-compact-limit
:::

Ciò fornisce una seconda dimostrazione del @thm:asc-integral-operator. Dividiamo $[a, b]$ nei punti $x_i = a + i(b - a)/m$ per $i = 0, \dots, m$ e sia $\varphi_i$ la funzione a tenda con $\varphi_i(x_i) = 1$ che è lineare su ogni tratto e si annulla negli altri punti. Allora $\sum_i \varphi_i = 1$ su $[a, b]$, e $\varphi_i(x) \ne 0$ soltanto per $|x - x_i| < (b - a)/m$. Il nucleo
$$ k_m(x, y) = \sum_{i = 0}^{m} k(x_i, y) \varphi_i(x) $$
definisce un operatore $T_m$ i cui valori sono combinazioni lineari delle $m + 1$ funzioni $\varphi_i$, quindi $T_m$ ha rango finito. Per ogni $(x, y)$ il numero $k_m(x, y) - k(x, y) = \sum_i (k(x_i, y) - k(x, y)) \varphi_i(x)$ è in valore assoluto al più $\omega_k((b - a)/m)$, dove $\omega_k$ è il modulo di continuità di $k$ (@def:mcont-modulus). La maggiorazione del teorema dà $\lVert T_m - T \rVert \le (b - a) \, \omega_k((b - a)/m) \to 0$. Dunque $T$ è compatto per la @prop:asc-compact-limit.

Un operatore compatto su uno spazio di dimensione infinita non ha inversa limitata. Supponiamo che $T \colon V \to W$ sia compatto e biettivo con inversa limitata $S$. Allora $B = S(T(B))$ è contenuto nell'insieme $S(\overline{T(B)})$, che è compatto in quanto immagine continua di un insieme compatto. Dunque $B$ è un sottoinsieme chiuso di un insieme compatto, ed è quindi compatto, in contraddizione con il @cor:nsp-compact-ball. Per questo l'equazione integrale $Tf = g$, l'equazione del primo tipo, non si può risolvere con un'applicazione limitata $g \mapsto f$, come mostra l'@exr:asc-no-inverse. Piccole variazioni di $g$ possono produrre grandi variazioni di $f$. Le equazioni del secondo tipo, $f - \lambda Tf = g$, si comportano molto meglio. Per $\lambda$ piccolo, il Capitolo 8 le ha risolte con le contrazioni. L'alternativa di Fredholm in N7 tratta ogni $\lambda$ usando la compattezza di $T$.

::: check chk:asc-compact-operators
1. L'applicazione $(x_1, x_2, \dots) \mapsto (x_1, 0, 0, \dots)$ su $\ell^2$ è compatta? Qual è il suo rango?
2. Sia $k(x, y) = xy$ su $[0, 1]^2$. Descrivi l'immagine dell'operatore integrale $T$ e spiega perché $T$ è compatto senza il teorema di Arzelà-Ascoli.
3. Su $\ell^2$, l'applicazione $(x_1, x_2, x_3, \dots) \mapsto (0, x_1, x_2, \dots)$ è compatta?
:::
