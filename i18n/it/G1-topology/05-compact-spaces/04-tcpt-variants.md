---
title: Altre forme di compattezza
source: content/G1-topology/05-compact-spaces/04-tcpt-variants.md
source_hash: "cb17129b"
translator: agent
reviewed_by: ""
---

N3 dimostra che negli spazi metrici la compattezza con i ricoprimenti e quella con le successioni coincidono (@thm:cpt-sequential-equivalence). In uno spazio topologico sono diverse, e altre due forme stanno in mezzo.

::: definition def:tcpt-limit-point-compact (Spazio compatto per punti di accumulazione)
Uno spazio topologico $X$ è **compatto per punti di accumulazione** quando ogni sottoinsieme infinito di $X$ ha un punto di accumulazione in $X$.
:::

::: lean def:tcpt-limit-point-compact
:::

::: definition def:tcpt-countably-compact (Spazio numerabilmente compatto)
Uno spazio topologico $X$ è **numerabilmente compatto** quando ogni ricoprimento aperto numerabile di $X$ ha un sottoricoprimento finito.
:::

::: lean def:tcpt-countably-compact
:::

Uno spazio è sequenzialmente compatto quando ogni sua successione ha una sottosuccessione convergente, come nella @def:cpt-sequentially-compact, con convergenza nel senso della @def:tsp-convergence.

::: theorem thm:tcpt-variants (Le forme di compattezza)
Sia $X$ uno spazio topologico.

1. Se $X$ è compatto o sequenzialmente compatto, allora $X$ è numerabilmente compatto.
2. Se $X$ è numerabilmente compatto, allora $X$ è compatto per punti di accumulazione.
3. Se $X$ è uno spazio di Hausdorff e compatto per punti di accumulazione, allora $X$ è numerabilmente compatto.
4. Se $X$ è uno spazio metrico, le quattro forme coincidono.
:::

::: proof
1. Uno spazio compatto è numerabilmente compatto per definizione. Sia $X$ sequenzialmente compatto e siano $U_1, U_2, \dots$ un ricoprimento aperto senza sottoricoprimento finito. Scegli $x_n \notin U_1 \cup \dots \cup U_n$. Una sottosuccessione $(x_{n_k})$ converge a un punto $x$, e $x \in U_N$ per un certo $N$. Allora $x_{n_k} \in U_N$ per $k$ abbastanza grande. Ma per $n_k \ge N$ il punto $x_{n_k}$ non sta in $U_N$.
2. Supponi che $A$ sia un insieme infinito senza punti di accumulazione. Prendi punti distinti $b_1, b_2, \dots$ di $A$ e sia $B$ il loro insieme. Allora $B$ non ha punti di accumulazione, quindi è chiuso, e ogni $b_n$ ha un insieme aperto $V_n$ con $V_n \cap B = \{ b_n \}$. Gli insiemi $X \setminus B$ e $V_1, V_2, \dots$ formano un ricoprimento aperto numerabile, e nessuna parte finita ricopre $B$.
3. Sia $U_1, U_2, \dots$ un ricoprimento aperto senza sottoricoprimento finito e scegli $x_n \notin U_1 \cup \dots \cup U_n$ come prima. Ogni punto appartiene a qualche $U_N$, e allora è diverso da $x_n$ per ogni $n \ge N$. Quindi nessun punto è uguale a infiniti termini, e l'insieme $A$ dei punti $x_n$ è infinito. Sia $x$ un punto di accumulazione di $A$ e prendi $N$ con $x \in U_N$. L'insieme finito $F = \{ x_1, \dots, x_{N - 1} \} \setminus \{ x \}$ è chiuso, poiché in uno spazio di Hausdorff i punti sono chiusi. Quindi $U_N \setminus F$ è un intorno aperto di $x$ che non contiene punti di $A$ diversi da $x$. Questo è impossibile per un punto di accumulazione di $A$.
4. Per il @thm:cpt-sequential-equivalence e i punti 1 e 2, basta dimostrare che uno spazio metrico compatto per punti di accumulazione è sequenzialmente compatto. Se una successione assume un valore infinite volte, allora ha una sottosuccessione costante. Altrimenti il suo insieme dei valori è infinito e ha un punto di accumulazione $x$. Ogni palla $B(x, 1/k)$ contiene infiniti termini, quindi possiamo scegliere $n_1 < n_2 < \cdots$ con $d(x_{n_k}, x) < 1/k$.
:::

::: lean thm:tcpt-variants
:::

La @fig:tcpt-variants mostra le quattro forme con le frecce del teorema, e un controesempio su ogni freccia barrata. Dai a $Y = \{ a, b \}$ la topologia indiscreta e sia $X = \mathbb{N} \times Y$, con $\mathbb{N}$ discreto. Ogni sottoinsieme non vuoto di $X$ ha un punto di accumulazione: il punto $(n, b)$ è un punto di accumulazione di ogni insieme che contiene $(n, a)$, e $(n, a)$ è un punto di accumulazione di ogni insieme che contiene $(n, b)$. Però gli insiemi $\{ n \} \times Y$ formano un ricoprimento aperto numerabile senza sottoricoprimenti finiti. Quindi $X$ è compatto per punti di accumulazione ma non numerabilmente compatto. La parte 3 mostra che un esempio di questo tipo non può essere uno spazio di Hausdorff.

::: figure fig:tcpt-variants {fig=g1-tcpt-variants width=0.9}
Le quattro forme di compattezza. Una freccia piena è un'implicazione del @thm:tcpt-variants. Un'implicazione con la freccia barrata è falsa, e l'etichetta indica uno spazio che lo mostra. In uno spazio metrico tutte e quattro le forme coincidono.
:::

Lo spazio degli ordinali numerabili dà le altre differenze. Dai a $[0, \omega_1)$ la sua topologia d'ordine, come nell'@ex:tsp-omega-one.

::: proposition prop:tcpt-omega-one (Gli ordinali numerabili)
Lo spazio $[0, \omega_1)$ è sequenzialmente compatto ma non compatto.
:::

::: proof
Gli insiemi aperti $[0, \alpha)$ con $\alpha < \omega_1$ ricoprono $[0, \omega_1)$. In una parte finita c'è un $\alpha$ massimo, e la sua unione non contiene questo $\alpha$. Quindi lo spazio non è compatto.

Sia $(\alpha_n)$ una successione di ordinali numerabili. Chiama un indice $n$ un picco quando $\alpha_m < \alpha_n$ per ogni $m > n$. Se ci fossero infiniti picchi $n_1 < n_2 < \cdots$, allora $\alpha_{n_1} > \alpha_{n_2} > \cdots$ sarebbe una successione infinita decrescente di ordinali, che non esiste. Quindi dopo l'ultimo picco ogni indice $n$ ha un indice successivo $m$ con $\alpha_m \ge \alpha_n$, e questo dà una sottosuccessione $\gamma_1 \le \gamma_2 \le \cdots$. Il suo estremo superiore $\gamma$ è un ordinale numerabile, poiché $\omega_1$ è regolare (@thm:cof-successor-regular), quindi l'estremo superiore di un insieme numerabile di ordinali numerabili è minore di $\omega_1$ (@lem:cof-bounded). Se la successione è costante da un certo indice in poi, converge. Altrimenti, ogni intorno aperto di $\gamma$ contiene un intervallo $(\delta, \gamma]$ con $\delta < \gamma$. Qualche $\gamma_k$ è maggiore di $\delta$, e allora tutti i termini successivi stanno in $(\delta, \gamma]$. Quindi $\gamma_k \to \gamma$.
:::

La prima parte della dimostrazione usa che $\omega_1$ è un ordinale limite; la seconda usa che $\omega_1$ ha cofinalità non numerabile. La @fig:tcpt-omega-one mostra la seconda parte. Per il punto 1 del @thm:tcpt-variants lo spazio è numerabilmente compatto. Quindi la compattezza numerabile non dà la compattezza, e per il punto 4 lo spazio $[0, \omega_1)$ non è metrizzabile. L'altro controesempio richiede uno spazio più grande. Il Capitolo 9 dimostra che ogni prodotto di spazi compatti è compatto, e l'@exr:tcpt-not-sequential usa questo fatto per trovare uno spazio compatto con una successione senza sottosuccessioni convergenti.

::: figure fig:tcpt-omega-one {fig=g1-tcpt-omega-one width=0.95}
Gli ordinali minori di $\omega_1$ disegnati su una retta. Le tacche mostrano una successione di ordinali numerabili, e $\gamma$ è il loro estremo superiore. È ancora un ordinale numerabile, ben al di sotto di $\omega_1$, e una sottosuccessione converge a $\gamma$.
:::

::: check chk:tcpt-variants
1. Dimostra che un sottoinsieme chiuso di uno spazio numerabilmente compatto è numerabilmente compatto.
2. $\mathbb{N}$ con la topologia discreta è compatto per punti di accumulazione? Con la topologia cofinita?
3. Dai a $[0, \omega_1]$ la sua topologia d'ordine. Dimostra che $\omega_1$ è un punto di accumulazione di $[0, \omega_1)$ e che nessuna successione di ordinali numerabili converge a $\omega_1$.
:::
