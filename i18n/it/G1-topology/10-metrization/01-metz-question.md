---
title: La domanda sulla metrizzabilità
source: content/G1-topology/10-metrization/01-metz-question.md
source_hash: "97644cf4"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 hai incontrato topologie che vengono da una metrica e altre che non vengono da nessuna metrica (@ex:tsp-not-metrizable). Ora diamo un nome a questa proprietà.

::: definition def:metz-metrizable (Spazio metrizzabile)
Uno spazio topologico $(X, \mathcal{T})$ è **metrizzabile** quando esiste una metrica $d$ su $X$ i cui insiemi aperti sono esattamente gli insiemi di $\mathcal{T}$. Una metrica così è *compatibile* con $\mathcal{T}$.
:::

::: lean def:metz-metrizable
:::

Uno spazio metrizzabile ha molte metriche compatibili. Se $d$ è una di queste, lo sono anche $2d$ e $\min(d, 1)$, poiché hanno gli stessi insiemi aperti. Una metrica è quindi una struttura aggiuntiva, e la metrizzabilità è una proprietà della topologia. Un omeomorfismo trasporta una metrica compatibile in una metrica compatibile, quindi uno spazio omeomorfo a uno spazio metrizzabile è metrizzabile.

::: example ex:metz-first (Spazi metrizzabili)
1. Lo spazio $\mathbb{R}^n$ è metrizzabile, sia con la metrica euclidea sia con la metrica $\max_i |x_i - y_i|$.
2. Uno spazio discreto è metrizzabile con la metrica discreta, in cui ogni palla $B(x, 1)$ è $\{ x \}$.
3. Un sottospazio $A$ di uno spazio metrizzabile $X$ è metrizzabile. Se $d$ è compatibile con $X$, allora la restrizione di $d$ ad $A$ è compatibile con $A$, poiché $B_A(a, r) = B(a, r) \cap A$.
4. Il cubo $[0, 1]^{\mathbb{N}}$ con la topologia prodotto è metrizzabile. Il Capitolo 9 ha mostrato che è omeomorfo al cubo di Hilbert di N3, che è uno spazio metrico.
:::

## Che cosa deve essere uno spazio metrizzabile

Le proprietà degli spazi metrici che dipendono solo dagli insiemi aperti passano a ogni spazio metrizzabile.

::: proposition prop:metz-necessary (Condizioni necessarie)
Uno spazio metrizzabile $X$ è di Hausdorff, normale e primo numerabile. Per $X$ anche queste tre proprietà sono equivalenti: è secondo numerabile, è separabile, è uno spazio di Lindelöf.
:::

::: proof
Fissa una metrica compatibile $d$. Per $x \ne y$ poni $r = d(x, y)$; le palle $B(x, r/2)$ e $B(y, r/2)$ sono disgiunte, quindi $X$ è di Hausdorff. È normale per il @thm:sax-metric-normal. Ogni aperto $U$ che contiene $x$ contiene una palla $B(x, r)$, e quindi contiene $B(x, 2^{-n})$ quando $2^{-n} < r$. Quindi le palle $B(x, 2^{-n})$ formano una base di intorni numerabile in $x$. L'ultima affermazione è la parte 2 del @thm:sax-second-countable.
:::

::: lean prop:metz-necessary
:::

Ogni proprietà della @prop:metz-necessary dà un criterio: uno spazio a cui ne manca una non è metrizzabile. La @fig:metz-necessary mostra spazi di questo tipo.

::: figure fig:metz-necessary {fig=g1-metz-necessary width=0.85}
Spazi di Hausdorff, con gli spazi normali e gli spazi primo numerabili come due regioni sovrapposte. Gli spazi metrizzabili stanno in tutte e due le regioni. La retta di Sorgenfrey $\mathbb{R}_\ell$ appartiene a tutte e due ma non è metrizzabile. Gli spazi $[0, \omega_1]$ e $[0, 1]^{\mathbb{R}}$ sono normali ma non primo numerabili, e il piano di Moore è primo numerabile ma non normale.
:::

::: example ex:metz-not-metrizable (Spazi non metrizzabili)
1. La retta di Sorgenfrey è separabile ma non secondo numerabile (@prop:sax-sorgenfrey). Uno spazio metrizzabile separabile è secondo numerabile, quindi la retta di Sorgenfrey non è metrizzabile. Eppure supera gli altri criteri: è normale e primo numerabile.
2. Lo spazio $[0, \omega_1]$ degli ordinali è compatto e di Hausdorff, quindi è normale. Non è primo numerabile in $\omega_1$. Supponi che $W_1, W_2, \dots$ siano intorni di $\omega_1$. Ogni $W_n$ contiene un intervallo $(\gamma_n, \omega_1]$ con $\gamma_n$ numerabile. L'estremo superiore $\gamma$ degli ordinali $\gamma_n$ è numerabile, quindi $(\gamma + 1, \omega_1]$ è un intorno di $\omega_1$ che non contiene nessun $W_n$.
3. Il prodotto $[0, 1]^{\mathbb{R}}$ è compatto per il @thm:tych-tychonoff e di Hausdorff, quindi è normale. Non è primo numerabile, per il ragionamento dell'@exr:sax-rr-not-first. La Sezione 3 dimostra questo fatto per ogni prodotto non numerabile.
4. Il piano di Moore è primo numerabile ma non normale (@prop:sax-moore-plane).
:::

Il sottospazio $[0, \omega_1)$ del punto 2 è primo numerabile e normale, ma non è metrizzabile. È sequenzialmente compatto ma non compatto (@prop:tcpt-omega-one). In uno spazio metrico le due proprietà sono equivalenti per il @thm:cpt-sequential-equivalence, quindi nessuna metrica induce la sua topologia.

Quindi le condizioni della @prop:metz-necessary non bastano. Nelle prossime sezioni troveremo condizioni sufficienti. La prima è l'esistenza di una base numerabile.

::: check chk:metz-question
1. Uno spazio $T_1$ finito è metrizzabile? Trova una metrica compatibile.
2. Uno spazio $X$ è primo numerabile e normale, ha un sottoinsieme denso numerabile e non ha una base numerabile. Può $X$ essere metrizzabile?
3. Il sottospazio $\mathbb{Q}$ della retta di Sorgenfrey è metrizzabile? (Uno spazio regolare numerabile ha una base numerabile quando è primo numerabile.)
:::
