---
title: Ricoprimenti aperti e insiemi compatti
source: content/N3-real-analysis/04-compactness/01-cpt-covers.md
source_hash: "47725f69"
translator: agent
reviewed_by: ""
---

Un insieme è coperto da una famiglia di insiemi quando ciascuno dei suoi punti appartiene a uno di essi. Gli insiemi di questa sezione sono aperti di uno spazio metrico $X$, e le famiglie possono essere infinite. La domanda è quando un numero finito di insiemi basta già a coprire.

::: definition def:cpt-open-cover (Ricoprimento aperto)
Sia $A$ un sottoinsieme di uno spazio metrico $X$. Una famiglia $\mathcal{U} = (U_i)_{i \in I}$ di aperti di $X$ è una **ricoprimento aperto** di $A$ quando $A \subseteq \bigcup_{i \in I} U_i$. Un **sottoricoprimento** di $\mathcal{U}$ è una sottofamiglia $(U_i)_{i \in J}$, con $J \subseteq I$, che è ancora un ricoprimento aperto di $A$. Il sottoricoprimento è finito quando $J$ è finito.
:::

::: lean def:cpt-open-cover
:::

L'insieme degli indici $I$ può essere finito, numerabile o non numerabile. Gli intervalli $(x - 1, x + 1)$, uno per ogni $x \in \mathbb{R}$, formano un ricoprimento aperto di $\mathbb{R}$ con insieme di indici $\mathbb{R}$. Gli intervalli $(n - 1, n + 1)$ con $n \in \mathbb{Z}$ formano un sottoricoprimento, e questo è numerabile. Nessuna sottofamiglia finita copre $\mathbb{R}$, poiché un'unione finita di intervalli limitati è limitata.

::: definition def:cpt-compact (Insieme compatto)
Un sottoinsieme $K$ di uno spazio metrico $X$ è un **insieme compatto**, o è **compatto**, quando ogni ricoprimento aperto di $K$ ammette un sottoricoprimento finito. Lo spazio metrico $X$ è compatto quando è un insieme compatto di se stesso.
:::

::: lean def:cpt-compact
:::

La definizione richiede un sottoricoprimento finito per ogni ricoprimento aperto. Per dimostrare che $K$ non è compatto basta un ricoprimento aperto senza sottoricoprimento finito. Per dimostrare che $K$ è compatto dobbiamo trattare tutti i ricoprimenti aperti in una volta.

::: example ex:cpt-first-examples (Insiemi compatti e insiemi non compatti)
1. Un insieme finito $K = \{ x_1, \dots, x_n \}$ è compatto. Dato un ricoprimento aperto, scegliamo per ogni $k$ un elemento $U_{i_k}$ che contiene $x_k$. Allora $U_{i_1}, \dots, U_{i_n}$ coprono $K$.
2. L'intervallo $(0, 1]$ non è compatto. Gli insiemi $U_n = (1/n, 2)$ con $n \ge 1$ lo coprono, poiché ogni $x > 0$ soddisfa $x > 1/n$ per $n$ abbastanza grande. Gli insiemi crescono con $n$, quindi una sottofamiglia finita ha come unione $U_N$ con $N$ il più grande degli indici. Questo non contiene il punto $1/N$ di $(0, 1]$ (@fig:cpt-no-subcover).
3. L'insieme $\mathbb{N}$ con la metrica discreta non è compatto. Ogni palla $B(n, \tfrac12) = \{n\}$ è aperta, e queste palle coprono $\mathbb{N}$. Un sottoricoprimento deve contenere ciascuna di esse, quindi nessun sottoricoprimento è finito.
4. L'insieme $K = \{0\} \cup \{ 1/n : n \ge 1 \}$ di $\mathbb{R}$ è compatto. Dato un ricoprimento aperto, scegliamo un elemento $U$ che contiene $0$. Contiene un intervallo $(-r, r)$, e quindi contiene $1/n$ per ogni $n > 1/r$. Ciascuno degli altri punti, che sono in numero finito, appartiene a qualche elemento, e questi elementi insieme a $U$ coprono $K$.
:::

::: figure fig:cpt-no-subcover {fig=n3-cpt-no-subcover width=0.85}
L'intervallo $(0, 1]$, disegnato in colore, e alcuni elementi del suo ricoprimento aperto dato dagli intervalli $U_n = (1/n, 2)$. Ogni punto di $(0, 1]$ appartiene a qualche $U_n$, ma gli intervalli crescono con $n$, e qualunque numero finito di essi ha unione $U_N$, che non contiene i punti vicini a $0$.
:::

I punti 2 e 4 differiscono per un dettaglio. L'insieme $\{ 1/n \}$ senza $0$ non è compatto: gli intervalli $(\tfrac{1}{n} - \tfrac{1}{3n^2}, \tfrac1n + \tfrac{1}{3n^2})$ contengono ciascuno un suo punto e lo coprono. Aggiungendo il punto di accumulazione $0$ l'insieme diventa compatto. La proposizione seguente spiega questo fatto.

## Gli insiemi compatti sono chiusi e limitati

::: proposition prop:cpt-closed-bounded (Gli insiemi compatti sono chiusi e limitati)
Ogni insieme compatto $K$ di uno spazio metrico $X$ è chiuso e limitato.
:::

::: proof
Se $K$ è vuoto, non c'è nulla da dimostrare. Altrimenti fissiamo un punto $a \in K$. Le palle $B(a, n)$ con $n \ge 1$ coprono $X$, quindi coprono $K$. Un sottoricoprimento finito ha un raggio massimo $N$, e le palle crescono con $n$, dunque $K \subseteq B(a, N)$. Quindi $K$ è limitato.

Per la chiusura, prendiamo un punto $x \notin K$ e poniamo $U_n = \{ y \in X : d(y, x) > 1/n \}$. Ogni $U_n$ è aperto: se $d(y, x) > 1/n$, la disuguaglianza triangolare fa sì che la palla $B(y, d(y, x) - 1/n)$ sia contenuta in $U_n$. Ogni $y \in K$ è diverso da $x$, quindi $d(y, x) > 0$ e $y \in U_n$ per $n$ abbastanza grande. Dunque gli insiemi $U_n$ coprono $K$. Crescono con $n$, quindi un sottoricoprimento finito dà $K \subseteq U_N$ per un certo $N$. Allora la palla $B(x, 1/N)$ non incontra $K$. Così il complementare di $K$ è aperto e $K$ è chiuso.
:::

::: lean prop:cpt-closed-bounded
:::

Il viceversa non vale in generale. Nel punto 3 dell'@ex:cpt-first-examples lo spazio $\mathbb{N}$ con la metrica discreta è chiuso in se stesso e limitato, poiché tutte le distanze sono al più 1, ma non è compatto. La @sec:cpt-totally-bounded fornisce un insieme chiuso e limitato di $\ell^2$ che non è compatto, ed esistono insiemi di questo tipo anche in $\ell^1$, $\ell^\infty$ e $C[0, 1]$. In $\mathbb{R}^m$ il viceversa vale, ed è il teorema di Heine-Borel della @sec:cpt-heine-borel.

::: proposition prop:cpt-closed-subset (Sottoinsiemi chiusi di insiemi compatti)
Sia $K$ un insieme compatto di uno spazio metrico $X$, e sia $F \subseteq K$ un insieme chiuso di $X$. Allora $F$ è compatto.
:::

::: proof
Sia $\mathcal{U}$ un ricoprimento aperto di $F$. Il complementare $X \setminus F$ è aperto, e aggiungendolo a $\mathcal{U}$ si ottiene un ricoprimento aperto di $X$, quindi di $K$. Un sottoricoprimento finito di $K$ copre $F$. Potrebbe contenere $X \setminus F$, che non ha punti di $F$, quindi una volta rimosso resta un numero finito di elementi di $\mathcal{U}$ che coprono $F$.
:::

::: lean prop:cpt-closed-subset
:::

## La compattezza non dipende dallo spazio più grande

Che un insieme $K$ sia compatto dipende solo da $K$ con le sue distanze, non dallo spazio che lo circonda. Questo è importante perché spesso trattiamo un insieme compatto come uno spazio metrico a sé stante.

::: proposition prop:cpt-intrinsic (La compattezza è una proprietà del sottospazio)
Sia $K$ un sottoinsieme di uno spazio metrico $X$. Allora $K$ è un insieme compatto di $X$ esattamente quando lo spazio metrico $K$, munito della metrica indotta, è compatto.
:::

::: proof
Per la @prop:mtop-relatively-open, gli aperti dello spazio $K$ sono gli insiemi $U \cap K$ con $U$ aperto in $X$. Supponiamo che $K$ sia compatto in $X$, e sia $(V_i)$ un ricoprimento di $K$ per aperti di $K$. Scriviamo $V_i = U_i \cap K$ con $U_i$ aperto in $X$. Gli insiemi $U_i$ formano un ricoprimento aperto di $K$ in $X$, quindi un numero finito di essi copre $K$, e i corrispondenti $V_i$ coprono $K$. L'altro verso è lo stesso ragionamento letto al contrario: da un ricoprimento aperto $(U_i)$ in $X$, si passa al ricoprimento $(U_i \cap K)$ dello spazio $K$.
:::

::: lean prop:cpt-intrinsic
:::

Dunque un insieme compatto di $X$ è uno spazio metrico compatto di per sé, e uno spazio metrico compatto è compatto in ogni spazio che lo contiene con le stesse distanze. Per la @prop:cpt-closed-bounded è quindi chiuso in ciascuno di tali spazi. Confrontiamo il punto 1 del @thm:cmpl-closed-subspace, che dice lo stesso per gli spazi completi. La completezza non basta per rendere un insieme compatto, poiché $\mathbb{R}$ è completo e non è compatto. La compattezza, invece, implica la completezza, come mostrano le prossime sezioni.

::: check chk:cpt-covers
1. Dai un ricoprimento aperto di $[0, \infty)$ senza sottoricoprimento finito, e un ricoprimento aperto di $(0, 1)$ senza sottoricoprimento finito.
2. Siano $K$ e $L$ insiemi compatti di $X$. Dimostra che $K \cap L$ è compatto.
3. L'insieme $\{ 1/n : n \ge 1 \} \cup \{ 1 + 1/n : n \ge 1 \}$ è compatto? Che cosa cambia se aggiungiamo i punti $0$ e $1$?
:::
