---
title: Riepilogo
source: content/G1-topology/10-metrization/summary.md
source_hash: "8ced01d0"
translator: agent
reviewed_by: ""
---

- Uno spazio è metrizzabile quando una metrica ne induce la topologia (@def:metz-metrizable). Uno spazio metrizzabile è di Hausdorff, normale e primo numerabile, e per lui avere una base numerabile, essere separabile ed essere di Lindelöf è la stessa cosa (@prop:metz-necessary). La retta di Sorgenfrey, $[0, \omega_1]$, $[0, \omega_1)$ e $[0, 1]^{\mathbb{R}}$ non sono metrizzabili.
- Uno spazio regolare con base numerabile si immerge nel cubo $[0, 1]^{\mathbb{N}}$ con una quantità numerabile di funzioni di Urysohn, quindi è metrizzabile (@thm:metz-urysohn). Fra gli spazi regolari, quelli con base numerabile sono quelli separabili e metrizzabili (@cor:metz-separable).
- Un prodotto numerabile di spazi metrici ha come metrica compatibile $\sum_n 2^{-n} \min(d_n, 1)$ (@thm:metz-countable-product). Un prodotto di una quantità non numerabile di spazi di Hausdorff con due o più punti non è primo numerabile (@prop:metz-uncountable-product).
- Una famiglia è localmente finita quando ogni punto ha un intorno che incontra solo un numero finito dei suoi insiemi, e allora la chiusura dell'unione è l'unione delle chiusure (@def:metz-locally-finite, @lem:metz-closure-union). Uno spazio è paracompatto quando ogni ricoprimento aperto ha un raffinamento aperto localmente finito (@def:metz-paracompact).
- Uno spazio di Hausdorff paracompatto è normale (@thm:metz-paracompact-normal) e ha partizioni dell'unità per ogni ricoprimento aperto (@thm:metz-partition). Ogni spazio metrizzabile è paracompatto, per il teorema di Stone con la dimostrazione di Rudin (@thm:metz-stone).
- Uno spazio è metrizzabile esattamente quando è regolare con una base σ-localmente finita (@thm:metz-nagata-smirnov), oppure con una base σ-discreta (@thm:metz-bing). Uno spazio di Hausdorff paracompatto è metrizzabile esattamente quando è localmente metrizzabile (@thm:metz-smirnov). La retta lunga è localmente metrizzabile e non è metrizzabile, quindi non è paracompatto (@prop:metz-long-line).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L$ | la retta lunga, una copia di $[0, 1)$ per ogni ordinale numerabile | @sec:metz-nagata-smirnov |
