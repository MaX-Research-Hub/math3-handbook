---
title: I bordi naturali
source: content/N5-complex-analysis/12-gamma-zeta/03-gz-natural-boundary.md
source_hash: "e26f7e67"
translator: agent
reviewed_by: ""
---

La serie $\sum z^n$ si ferma a $|z| = 1$ perché la sua somma ha un polo in $1$, e il suo prolungamento raggiunge ogni altro punto. Altre serie si fermano in ogni punto della circonferenza. Questa sezione presenta serie di questo tipo e mostra un caso in cui il prolungamento oltre il bordo è possibile.

## Punti regolari e singolari

Sia $f(z) = \sum a_n (z - c)^n$ con raggio $R$ tale che $0 < R < \infty$, e sia $D = D(c, R)$. Un punto $\zeta$ con $|\zeta - c| = R$ è un *punto regolare* di $f$ se esiste un disco $E$ attorno a $\zeta$ e una funzione olomorfa $g$ su $E$ tale che $g = f$ su $E \cap D$. Altrimenti $\zeta$ è un *punto singolare* di $f$. I punti regolari formano un sottoinsieme aperto della circonferenza, poiché il disco $E$ vale anche per i punti vicini della circonferenza.

Almeno un punto della circonferenza è singolare. Se tutti i punti fossero regolari, la circonferenza sarebbe ricoperta da un numero finito di dischi $E_k$ con funzioni $g_k$. Due di esse coincidono su $E_k \cap E_l \cap D$, quindi coincidono su $E_k \cap E_l$ per il teorema d'identità. Insieme a $f$ definiscono una funzione olomorfa su un disco $D(c, R + \delta)$. Per il @thm:cif-analytic la sua serie in $c$, che è la serie di $f$, convergerebbe su questo disco più grande, e questo contraddice il @thm:cps-cauchy-hadamard.

::: definition def:gz-natural-boundary (Bordo naturale)
La circonferenza $|z - c| = R$ è il **bordo naturale** della serie $f$ se ogni punto della circonferenza è un punto singolare di $f$. Più in generale, sia $f$ olomorfa su una regione $U$. Il bordo di $U$ è il bordo naturale di $f$ se nessun punto del bordo ammette un disco $E$ attorno a sé e una funzione olomorfa $g$ su $E$ che coincide con $f$ su una componente connessa di $E \cap U$.
:::

::: lean def:gz-natural-boundary
:::

Se la circonferenza è il bordo naturale, nessun prolungamento di $(f, D)$ lungo un cammino può uscire dal disco chiuso. Quindi la serie dà già tutta la funzione.

## Una serie con lacune

::: proposition prop:gz-lacunary (Una serie che non può essere prolungata) {lean="none: needs the growth of the series on the radii to all roots of unity of order a power of 2; the proof is long"}
La serie $f(z) = \sum_{n \ge 0} z^{2^n}$ ha raggio $1$, e la circonferenza unitaria è il suo bordo naturale.
:::

::: proof
I coefficienti sono $0$ e $1$, e infiniti sono $1$, quindi il raggio è $1$. Sia $w$ una radice dell'unità di ordine $2^m$. Per $n \ge m$, $w^{2^n} = 1$, quindi per $0 < r < 1$,
$$ f(rw) = \sum_{n < m} (rw)^{2^n} + \sum_{n \ge m} r^{2^n} . $$
La prima somma ha modulo al più $m$. La seconda somma è almeno $\sum_{n = m}^{N} r^{2^n}$ per ogni $N$, che tende a $N - m + 1$ per $r \to 1$. Quindi $|f(rw)| \to \infty$ e $w$ non è un punto regolare: un punto regolare ammette un disco $E$ su cui $g$ è limitata in un intorno di $w$. Le radici dell'unità di ordine $2^m$, per ogni $m$, sono dense sulla circonferenza. I punti singolari formano un insieme chiuso, quindi ogni punto è singolare.
:::

La @fig:gz-natural-boundary mostra la crescita di $|f|$ lungo tre raggi. La crescita è lenta: circa un'unità per ogni raddoppio di $\frac{1}{1 - r}$.

::: figure fig:gz-natural-boundary {fig=n5-gz-natural-boundary width=0.52}
Il modulo di $f(z) = \sum z^{2^n}$ lungo i raggi $rw$, $0 \le r < 1$, verso le radici dell'unità $w = 1$, $w = i$ (tratteggiata) e $w = e^{i\pi/4}$, in funzione di $\log_{10} \frac{1}{1 - r}$. Per $r = 1 - 10^{-6}$ il modulo è $19.60$ per $w = 1$, vicino a $\log_2 10^6 = 19.93$. Su ogni raggio il modulo cresce senza limite.
:::

La dimostrazione usa soltanto le grandi lacune tra gli esponenti. Hadamard dimostrò che le grandi lacune bastano sempre [@hadamard1892].

::: theorem thm:gz-gap (Teorema delle lacune di Hadamard) {lean="none: the gap theorem of Hadamard is not in Mathlib; the proof is long"}
Sia $f(z) = \sum_{k \ge 0} a_k z^{n_k}$ con raggio $1$, dove gli esponenti soddisfano $n_{k+1} \ge \lambda n_k$ per ogni $k$, con $\lambda > 1$ fissato. Allora la circonferenza unitaria è il bordo naturale di $f$.
:::

Non dimostriamo il teorema. Le serie $\sum z^{n!}$ e $\sum 2^{-k} z^{3^k}$ soddisfano la sua ipotesi. La seconda converge uniformemente sul disco chiuso, quindi la sua somma è continua fino alla circonferenza, eppure non ammette prolungamento oltre alcun punto. Quindi il bordo naturale non è causato dalla crescita di $f$ vicino alla circonferenza.

## La riflessione come prolungamento

Il principio di riflessione di Schwarz (@thm:harm-schwarz-reflection) è uno strumento per prolungare oltre un bordo. Sia $U$ una regione simmetrica rispetto a $\mathbb{R}$, sia $U^+$ la sua parte nel semipiano superiore e sia $I = U \cap \mathbb{R}$. Se $f$ è olomorfa su $U^+$, continua su $U^+ \cup I$ e reale su $I$, allora
$$ F(z) = \begin{cases} f(z) , & z \in U^+ \cup I , \\ \overline{f(\bar z)} , & z \in U^- , \end{cases} $$
è olomorfa su $U$. Quindi ogni punto di $I$ è un punto regolare di $f$, e $F$ è il prolungamento di $f$ oltre $I$.

::: check chk:gz-natural-boundary
1. Dimostra che il punto $1$ è un punto singolare di $\sum \frac{z^n}{n^2}$, benché la serie converga assolutamente sul disco chiuso.
2. Quali punti della circonferenza unitaria sono singolari per $\frac{1}{1 + z^2}$?
3. La serie $\sum z^{n^2}$ soddisfa l'ipotesi del @thm:gz-gap?
:::
