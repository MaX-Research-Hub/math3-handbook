---
title: Il teorema di Nagata-Smirnov
source: content/G1-topology/10-metrization/05-metz-nagata-smirnov.md
source_hash: "7dd3351e"
translator: agent
reviewed_by: ""
---

Il teorema di Urysohn richiede una base numerabile. Uno spazio metrico ha una base che può essere non numerabile ma che è comunque numerabile in un senso più debole: è un'unione numerabile di famiglie localmente finite.

::: definition def:metz-sigma-locally-finite (Famiglia $\sigma$-localmente finita)
Una famiglia di sottoinsiemi di uno spazio è **σ-localmente finita** quando è l'unione di una quantità numerabile di famiglie localmente finite.
:::

::: lean def:metz-sigma-locally-finite
:::

Una famiglia numerabile $\{ A_1, A_2, \dots \}$ è σ-localmente finita, poiché ogni famiglia con un solo insieme $\{ A_n \}$ è localmente finita. Quindi uno spazio secondo numerabile ha una base σ-localmente finita.

::: proposition prop:metz-metric-basis (Basi degli spazi metrici)
Uno spazio metrizzabile ha una base σ-localmente finita.
:::

::: proof
Fissa una metrica compatibile. Per ogni $n \ge 1$ le palle di raggio $1/n$ ricoprono $X$, e per il @thm:metz-stone questo ricoprimento ha un raffinamento aperto localmente finito $\mathcal{B}_n$. Sia $\mathcal{B}$ l'unione delle famiglie $\mathcal{B}_n$. Sia $W$ aperto e $x \in W$, e scegli $n$ tale che $B(x, 2/n) \subseteq W$. Un $V \in \mathcal{B}_n$ contiene $x$, e $V \subseteq B(y, 1/n)$ per qualche $y$. Ogni punto di $V$ ha distanza minore di $2/n$ da $x$, quindi $x \in V \subseteq W$. Quindi $\mathcal{B}$ è una base.
:::

## Il teorema

::: theorem thm:metz-nagata-smirnov (Teorema di metrizzazione di Nagata e Smirnov)
Uno spazio è metrizzabile se e solo se è regolare e ha una base σ-localmente finita.
:::

Un verso viene dalla @prop:metz-metric-basis, con la regolarità data dalla @prop:metz-necessary. Per l'altro, sia $X$ regolare con una base $\mathcal{B} = \bigcup_n \mathcal{B}_n$, dove ogni $\mathcal{B}_n$ è localmente finita. La dimostrazione segue quella del @thm:metz-urysohn, in tre passi.

1. Ogni insieme aperto di $X$ è un'unione numerabile di insiemi chiusi, e $X$ è normale. La dimostrazione è quella del @thm:sax-lindelof-normal, con unioni di famiglie localmente finite di insiemi chiusi al posto di unioni numerabili; il @lem:metz-closure-union garantisce che queste unioni siano chiuse.
2. Per ogni $B \in \mathcal{B}_n$ esiste una funzione continua $f_B \colon X \to [0, 1/n]$ che è positiva esattamente su $B$.
3. Sia $J = \mathcal{B}$ e manda $X$ in $[0, 1]^J$ con $F(x) = (f_B(x))_{B \in J}$. Dai a $[0, 1]^J$ la metrica $\rho(s, t) = \sup_{B \in J} |s_B - t_B|$. La finitezza locale e la maggiorazione con $1/n$ rendono $F$ continua rispetto a $\rho$, e con il ragionamento del @lem:metz-embedding è un'immersione.

La metrica $\rho$ dà a $[0, 1]^J$ una topologia più fine di quella prodotto. Per $J$ numerabile la topologia prodotto è metrizzabile e il passo 3 può usarla, ma per $J$ non numerabile non lo è, per la @prop:metz-uncountable-product. I dettagli sono nel libro di Munkres, Sezione 40.

## Il teorema di Bing e il teorema di Smirnov

Una famiglia è *discreta* quando ogni punto ha un intorno che incontra al più un insieme della famiglia. La dimostrazione di Rudin del @thm:metz-stone produce famiglie $\{ V_{\alpha, n} \}_\alpha$ con insiemi distanti più di $2^{-n}$. Una famiglia così è discreta, e la dimostrazione della @prop:metz-metric-basis dà allora una base *σ-discreta*, cioè unione di una quantità numerabile di famiglie discrete. Bing dimostrò il viceversa nel 1951.

::: theorem thm:metz-bing (Teorema di metrizzazione di Bing)
Uno spazio è metrizzabile se e solo se è regolare e ha una base che è un'unione numerabile di famiglie discrete.
:::

Una famiglia discreta è localmente finita, quindi la condizione di Bing è più forte di quella di Nagata e Smirnov, e i due teoremi danno la stessa classe di spazi. Il terzo teorema costruisce una metrica a partire da metriche locali.

::: definition def:metz-locally-metrizable (Spazio localmente metrizzabile)
Uno spazio è *localmente metrizzabile* quando ogni punto ha un intorno aperto che è metrizzabile come sottospazio.
:::

::: lean def:metz-locally-metrizable
:::

::: theorem thm:metz-smirnov (Teorema di metrizzazione di Smirnov)
Uno spazio di Hausdorff paracompatto è metrizzabile se e solo se è localmente metrizzabile.
:::

::: proof
Uno spazio metrizzabile è localmente metrizzabile. Per il viceversa, sia $X$ di Hausdorff, paracompatto e localmente metrizzabile. Gli insiemi aperti metrizzabili ricoprono $X$. Sia $\mathcal{C}$ un raffinamento aperto localmente finito; ogni $C \in \mathcal{C}$ è contenuto in un aperto metrizzabile, quindi è metrizzabile, con una metrica $d_C$. Per $m \ge 1$ sia $\mathcal{A}_m$ il ricoprimento di $X$ formato da tutte le palle $B_C(y, 1/m)$ con $C \in \mathcal{C}$ e $y \in C$. Queste palle sono aperte in $C$, quindi sono aperte in $X$. Sia $\mathcal{D}_m$ un raffinamento aperto localmente finito di $\mathcal{A}_m$, e $\mathcal{D}$ l'unione delle famiglie $\mathcal{D}_m$. Allora $\mathcal{D}$ è σ-localmente finita.

È una base. Sia $W$ aperto e $x \in W$. Solo un numero finito di insiemi $C_1, \dots, C_k$ di $\mathcal{C}$ contiene $x$. Per ogni $l$, l'insieme $W \cap C_l$ è aperto in $C_l$, quindi esiste $\varepsilon_l > 0$ con $B_{C_l}(x, \varepsilon_l) \subseteq W$. Scegli $m$ tale che $2/m < \varepsilon_l$ per ogni $l$. Un $D \in \mathcal{D}_m$ contiene $x$, e $D \subseteq B_C(y, 1/m)$ per qualche $C$ e $y$. Allora $x \in C$, quindi $C = C_l$ per qualche $l$, e $D \subseteq B_{C_l}(x, 2/m) \subseteq W$. Per il @thm:metz-paracompact-normal lo spazio $X$ è normale, quindi regolare, e il @thm:metz-nagata-smirnov mostra che è metrizzabile.
:::

::: lean thm:metz-smirnov
:::

La @fig:metz-theorems raccoglie i quattro teoremi di metrizzazione di questo capitolo.

::: figure fig:metz-theorems {fig=g1-metz-theorems width=0.95}
Quattro strade verso una metrica. Urysohn chiede una base numerabile, Nagata e Smirnov una base σ-localmente finita, e Bing una base σ-discreta, tutti insieme alla regolarità. Il teorema locale di Smirnov chiede la paracompattezza e metriche locali. Le ultime tre condizioni valgono anche per ogni spazio metrizzabile.
:::

## La retta lunga

Nel @thm:metz-smirnov la paracompattezza è necessaria. Sia $L = [0, \omega_1) \times [0, 1)$ con l'ordine lessicografico: $(\alpha, s) < (\beta, t)$ quando $\alpha < \beta$, oppure $\alpha = \beta$ e $s < t$. Con la sua topologia d'ordine, $L$ è la **retta lunga**: una copia di $[0, 1)$ per ogni ordinale numerabile, messe in fila (@fig:metz-long-line).

::: figure fig:metz-long-line {fig=g1-metz-long-line width=1.0}
La retta lunga: una copia di $[0, 1)$ per ogni ordinale numerabile, in ordine. Ogni punto sta sotto qualche $(\alpha + 1, 0)$, e i punti sotto $(\alpha + 1, 0)$ formano una copia di $[0, 1)$. I punti $(\alpha, 0)$ formano una copia chiusa di $[0, \omega_1)$, e non hanno maggioranti in $L$.
:::

::: proposition prop:metz-long-line (La retta lunga)
La retta lunga $L$ è di Hausdorff e localmente metrizzabile. Non è metrizzabile, quindi non è paracompatto.
:::

::: proof
Sia $p < q$ in $L$. Se tra i due c'è un $r$, le semirette sotto $r$ e sopra $r$ separano $p$ e $q$; altrimenti li separano le semirette sotto $q$ e sopra $p$. Quindi $L$ è di Hausdorff. Ogni punto appartiene all'insieme aperto dei punti sotto qualche $(\alpha + 1, 0)$, e l'@exr:metz-long-line mostra che questo insieme è omeomorfo a $[0, 1)$. Quindi $L$ è localmente metrizzabile.

L'insieme $S$ dei punti $(\alpha, 0)$ è chiuso: il suo complementare è l'unione degli intervalli aperti fra $(\alpha, 0)$ e $(\alpha + 1, 0)$. Con la topologia di sottospazio, $S$ è omeomorfo a $[0, \omega_1)$, con l'applicazione $(\alpha, 0) \mapsto \alpha$. Lo spazio $[0, \omega_1)$ non è metrizzabile (Sezione 1), quindi non lo sono né $S$ né $L$. Per il @thm:metz-smirnov, $L$ non è paracompatto.
:::

Lo stesso ragionamento mostra che $[0, \omega_1)$ non è paracompatto. Ogni intervallo $[0, \alpha]$ con $\alpha$ numerabile è aperto, compatto e di Hausdorff. È numerabile e primo numerabile (@exr:sax-well-ordered-1c), quindi le basi di intorni dei suoi punti formano tutte insieme una base numerabile, ed è metrizzabile per l'@exr:metz-compact. Quindi $[0, \omega_1)$ è localmente metrizzabile e non metrizzabile. La retta lunga è l'esempio standard di uno spazio che attorno a ogni punto sembra un intervallo di $\mathbb{R}$ ma non è metrizzabile. La base numerabile nella definizione di varietà (@def:ury-manifold) serve anche a escluderla.

::: check chk:metz-nagata-smirnov
1. La famiglia di tutti gli insiemi di un solo punto di $\mathbb{R}$ è discreta? È σ-localmente finita in $\mathbb{R}$?
2. Trova una base σ-localmente finita di uno spazio discreto non numerabile.
3. Quale condizione del @thm:metz-smirnov non vale per la retta con due origini?
:::
