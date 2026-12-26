---
title: Il teorema di Arzelà-Ascoli
source: content/N3-real-analysis/10-arzela-ascoli/03-asc-theorem.md
source_hash: "ef40877b"
translator: agent
reviewed_by: ""
---

Questa sezione determina gli insiemi compatti di $C(K)$. Un insieme compatto è chiuso, quindi molti insiemi naturali di funzioni non sono compatti solo perché non sono chiusi. La definizione seguente li comprende.

::: definition def:asc-relatively-compact (Insieme relativamente compatto)
Un sottoinsieme $A$ di uno spazio metrico $X$ è **relativamente compatto** in $X$ quando la sua chiusura $\overline{A}$ è compatta.
:::

::: lean def:asc-relatively-compact
:::

::: proposition prop:asc-relatively-compact (Criteri di compattezza relativa)
Sia $A$ un sottoinsieme di uno spazio metrico $X$.

1. L'insieme $A$ è relativamente compatto esattamente quando ogni successione in $A$ ammette una sottosuccessione convergente in $X$.
2. Se $X$ è completo, allora $A$ è relativamente compatto esattamente quando è totalmente limitato.
:::

::: proof
1. Se $\overline{A}$ è compatto, è anche sequenzialmente compatto (@thm:cpt-sequential-equivalence), e una successione in $A$ è una successione in $\overline{A}$. Viceversa, sia $(y_n)$ una successione in $\overline{A}$. Scegliamo $a_n \in A$ con $d(a_n, y_n) < \tfrac1n$. Una sottosuccessione $a_{n_k}$ converge a un $x \in X$, e allora anche $y_{n_k} \to x$. Poiché $\overline{A}$ è chiuso, $x \in \overline{A}$. Dunque $\overline{A}$ è sequenzialmente compatto, ed è compatto.
2. Un sottoinsieme di un insieme totalmente limitato è totalmente limitato, quindi un insieme relativamente compatto è totalmente limitato. Viceversa, sia $A$ totalmente limitato. Una $\varepsilon$-rete finita di $A$ è una $2\varepsilon$-rete finita di $\overline{A}$, quindi $\overline{A}$ è totalmente limitato. È chiuso nello spazio completo $X$, dunque è completo (@thm:cmpl-closed-subspace), ed è compatto per il @cor:cpt-closed-totally-bounded.
:::

::: lean prop:asc-relatively-compact
:::

## Il ragionamento diagonale

La dimostrazione del teorema principale fa prima convergere una sottosuccessione in una quantità numerabile di punti. Lo strumento è il ragionamento diagonale, che il @thm:cpt-countable-product ha usato per i prodotti numerabili.

::: proposition prop:asc-diagonal (Ragionamento diagonale)
Sia $D = \{ d_1, d_2, d_3, \dots \}$ un insieme numerabile, e sia $(f_n)$ una successione di funzioni reali su $D$ con $\sup_n |f_n(d)| < \infty$ per ogni $d \in D$. Allora qualche sottosuccessione $(f_{n_k})$ converge in ogni punto di $D$.
:::

::: proof
Scegliamo insiemi infiniti di indici $S_1 \supseteq S_2 \supseteq S_3 \supseteq \cdots$. La successione $(f_n(d_1))$ è limitata, quindi per il @thm:bolzano-weierstrass converge lungo un insieme infinito di indici $S_1$. Sia $j \ge 2$ e sia $S_{j-1}$ già scelto. La successione limitata $(f_n(d_j))_{n \in S_{j-1}}$ converge lungo un insieme infinito $S_j \subseteq S_{j-1}$. Allora $(f_n(d_i))_{n \in S_j}$ converge per ogni $i \le j$, poiché $S_j \subseteq S_i$.

Sia $n_k$ l'elemento $k$-esimo di $S_k$. Poiché $S_{k+1} \subseteq S_k$, l'elemento $k$-esimo di $S_k$ è al più l'elemento $k$-esimo di $S_{k+1}$, che è minore dell'elemento successivo di $S_{k+1}$. Dunque $n_k < n_{k+1}$. Fissiamo $j$. Per $k \ge j$ si ha $n_k \in S_k \subseteq S_j$. Quindi $(n_k)_{k \ge j}$ è una successione crescente in $S_j$, e $(f_{n_k}(d_j))_{k \ge j}$ è una sottosuccessione di una successione convergente, quindi converge.
:::

La @fig:asc-diagonal mostra la scelta.

::: figure fig:asc-diagonal {fig=n3-asc-diagonal width=0.75}
Il ragionamento diagonale con gli insiemi $S_k = \{ 2^k j - 1 : j \ge 1 \}$. Lungo la riga $k$ i valori convergono in $d_1, \dots, d_k$. Il numero di posto $k$ della riga $k$, cerchiato, dà gli indici $1, 7, 23, 63, 159, \dots$ della sottosuccessione diagonale. Dal posto $k$ in poi questi indici stanno nella riga $k$, quindi i valori convergono in ogni $d_k$.
:::

## Da un insieme denso a tutto $K$

La convergenza nei punti di un insieme denso dice poco su una successione qualsiasi. Per una successione equicontinua dà la convergenza uniforme.

::: lemma lem:asc-dense-convergence (Convergenza su un insieme denso)
Sia $(f_n)$ una successione equicontinua in $C(K)$ che converge in ogni punto di un insieme denso $D \subseteq K$. Allora $(f_n)$ converge uniformemente su $K$ a una funzione di $C(K)$.
:::

::: proof
Sia $\varepsilon > 0$. Per il @thm:asc-uniform-equicontinuity la successione è uniformemente equicontinua, quindi esiste un $\delta > 0$ tale che $|f_n(x) - f_n(x')| < \varepsilon/3$ per ogni $n$ ogni volta che $d(x, x') < \delta$. Poiché $D$ è denso, le palle aperte $B(d, \delta)$ con $d \in D$ coprono $K$, e per compattezza ne basta un numero finito, con centri $d_1, \dots, d_m$. Scegliamo $N$ tale che $|f_n(d_i) - f_k(d_i)| < \varepsilon/3$ per ogni $n, k \ge N$ e ogni $i \le m$. Sia $x \in K$ e prendiamo $i$ con $d(x, d_i) < \delta$. Per $n, k \ge N$,
$$ |f_n(x) - f_k(x)| \le |f_n(x) - f_n(d_i)| + |f_n(d_i) - f_k(d_i)| + |f_k(d_i) - f_k(x)| < \varepsilon . $$ {#eq:asc-three-steps}
Dunque $(f_n)$ è una successione di Cauchy in $C(K)$. Questo spazio è completo (@thm:nsp-ck-banach), quindi la successione vi converge.
:::

La @fig:asc-grid-proof mostra i tre passaggi dell'@eq:asc-three-steps.

::: figure fig:asc-grid-proof {fig=n3-asc-grid-proof width=0.65}
La dimostrazione del @lem:asc-dense-convergence. Gli intervalli di raggio $\delta$ centrati nei punti $d_1, \dots, d_5$ coprono $[0, 1]$, come mostrano le barre sotto l'asse. Le funzioni $f_n$ e $f_m$ sono vicine in ogni $d_i$. In un punto $x$ vicino a $d_5$, le linee tratteggiate uniscono $f_n(x)$ a $f_n(d_5)$, poi a $f_m(d_5)$, poi a $f_m(x)$. Ogni passaggio è più corto di $\varepsilon/3$.
:::

## Il teorema

::: theorem thm:asc-arzela-ascoli (Teorema di Arzelà-Ascoli)
Sia $K$ uno spazio metrico compatto e $\mathcal{F} \subseteq C(K)$. Le tre affermazioni seguenti sono equivalenti.

1. L'insieme $\mathcal{F}$ è relativamente compatto in $C(K)$.
2. L'insieme $\mathcal{F}$ è limitato ed equicontinuo.
3. L'insieme $\mathcal{F}$ è puntualmente limitato ed equicontinuo.

In particolare, un insieme di $C(K)$ è compatto esattamente quando è chiuso, limitato ed equicontinuo.
:::

::: proof
Supponiamo 1. L'insieme compatto $\overline{\mathcal{F}}$ è limitato (@prop:cpt-closed-bounded), quindi $\mathcal{F}$ è limitato. Sia $\varepsilon > 0$. L'insieme $\mathcal{F}$ è totalmente limitato, quindi ammette una $\varepsilon/3$-rete finita $g_1, \dots, g_m$ in $C(K)$. Ciascuna $g_i$ è uniformemente continua per il @thm:mcont-heine-cantor, quindi esiste un $\delta > 0$ tale che $|g_i(x) - g_i(x')| < \varepsilon/3$ per ogni $i$ ogni volta che $d(x, x') < \delta$. Per $f \in \mathcal{F}$ scegliamo $i$ con $\lVert f - g_i \rVert_\infty < \varepsilon/3$. Se $d(x, x') < \delta$, allora
$$ |f(x) - f(x')| \le |f(x) - g_i(x)| + |g_i(x) - g_i(x')| + |g_i(x') - f(x')| < \varepsilon . $$
Dunque $\mathcal{F}$ è uniformemente equicontinuo, il che dà 2.

Un insieme limitato di $C(K)$ è puntualmente limitato, quindi 2 implica 3.

Supponiamo 3, e sia $(f_n)$ una successione in $\mathcal{F}$. Lo spazio compatto $K$ ha un insieme denso numerabile $D$ (@prop:cpt-separable). Per la @prop:asc-diagonal, applicata alle restrizioni a $D$, una sottosuccessione converge in ogni punto di $D$. Questa sottosuccessione è equicontinua, quindi converge in $C(K)$ per il @lem:asc-dense-convergence. Per il punto 1 della @prop:asc-relatively-compact, $\mathcal{F}$ è relativamente compatto.

Per l'ultima affermazione, un insieme compatto è chiuso e relativamente compatto. Un insieme chiuso che soddisfa 2 è relativamente compatto e coincide con la sua chiusura, quindi è compatto.
:::

::: lean thm:asc-arzela-ascoli
:::

Il teorema e la sua dimostrazione valgono per le applicazioni $K \to \mathbb{R}^m$, con la norma $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$ per una norma $|\cdot|$ su $\mathbb{R}^m$. L'unica modifica è che la @prop:asc-diagonal usa la @prop:cpt-rm-sequential al posto del @thm:bolzano-weierstrass.

::: example ex:asc-compact-sets (Insiemi compatti di funzioni)
1. Siano $L, R \ge 0$. L'insieme delle $f \in C[a, b]$ con $|f(a)| \le R$ e $|f(x) - f(x')| \le L|x - x'|$ per ogni $x, x'$ è compatto. È equicontinuo per la @prop:asc-lipschitz-family, e limitato poiché $|f(x)| \le R + L(b - a)$. È chiuso, perché i limiti uniformi conservano entrambe le disuguaglianze.
2. L'insieme delle $f \in C^1[0, 1]$ con $|f| \le 1$ e $|f'| \le 1$ è relativamente compatto, per il punto 1 con $L = R = 1$. Non è chiuso. Le funzioni $f_n(x) = \sqrt{(x - \frac12)^2 + n^{-2}}$ vi appartengono per $n \ge 2$, e convergono uniformemente a $|x - \tfrac12|$, che non è derivabile in $\tfrac12$.
3. La palla unitaria chiusa di $C[0, 1]$ è chiusa e limitata ma non equicontinua, perché contiene le funzioni $x^n$ (@ex:asc-equicontinuous). Quindi non è compatta, come afferma il @cor:nsp-compact-ball.
:::

La @fig:asc-opening mostra entrambi i casi: le funzioni $\sin(nx)$ non hanno un $\delta$ comune, mentre le funzioni $\sin(x + n)$ hanno pendenze al più $1$, quindi una sottosuccessione converge.

::: pitfall
Il teorema richiede uno spazio compatto $K$. Su $\mathbb{R}$, sia $f$ una funzione continua che si annulla fuori da $[0, 1]$ e con $f(\tfrac12) = 1$, di pendenza al più $2$. Le sue traslate $f_n(x) = f(x - 2n)$ formano una famiglia limitata e uniformemente equicontinua nello spazio $C_b(\mathbb{R})$ del @thm:nsp-ck-banach. Ma $\lVert f_n - f_m \rVert_\infty = 1$ per $n \ne m$, quindi nessuna sottosuccessione converge uniformemente. Le gobbe scappano all'infinito, e nessun insieme finito di punti le controlla.
:::

::: check chk:asc-theorem
1. L'insieme $\{ \sin(x + c) : c \in \mathbb{R} \}$ è compatto in $C[0, 2\pi]$?
2. L'insieme $\{ \sin(cx) : c \in \mathbb{R} \}$ è relativamente compatto in $C[0, 1]$?
3. Nella dimostrazione del @lem:asc-dense-convergence, perché è importante che l'insieme $\{ d_1, \dots, d_m \}$ sia finito?
:::
