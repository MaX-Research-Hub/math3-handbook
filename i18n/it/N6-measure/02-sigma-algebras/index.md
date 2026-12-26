---
title: "σ-algebre e misure"
source: content/N6-measure/02-sigma-algebras/index.md
source_hash: "74a19804"
translator: agent
reviewed_by: ""
---

Prendi otto punti divisi in tre celle, come nella @fig:salg-opening, e supponi che possiamo vedere solo la cella di un punto. Gli insiemi che allora possiamo decidere sono le otto unioni di celle, e sono chiusi per complementari e unioni. Una misura richiede una famiglia di insiemi simile, con unioni numerabili al posto delle unioni. Il Capitolo 1 ha mostrato che la famiglia non può essere l'insieme delle parti di $\mathbb{R}$ se si vuole che la lunghezza sia σ-additiva e invariante per traslazioni.

::: figure fig:salg-opening {fig=n6-salg-opening width=0.95}
A sinistra: l'insieme $X = \{1, \dots, 8\}$ diviso nelle celle $A = \{1, 2, 3\}$, $B = \{4, 5\}$ e $C = \{6, 7, 8\}$. A destra: le $8$ unioni di celle, con un segmento da ogni unione a ogni unione con una cella in più.
:::

Questo capitolo costruisce il linguaggio del resto del volume. Un'σ-algebra è una famiglia di insiemi chiusa per complementari e unioni numerabili (@sec:salg-algebras). La più piccola σ-algebra che contiene gli insiemi aperti dà gli insiemi di Borel (@sec:salg-generated). Una misura è una grandezza σ-additiva su una σ-algebra, e la σ-additività dà la continuità di cui i limiti hanno bisogno (@sec:salg-measures). Gli insiemi di misura nulla portano alle misure complete e al completamento (@sec:salg-complete). Il teorema π-λ della @sec:salg-pi-lambda dimostra allora che una misura è determinata dai suoi valori su una piccola famiglia di insiemi, come gli intervalli $(a, b]$ (@sec:salg-uniqueness).

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una famiglia di insiemi è un'algebra, una σ-algebra, un π-sistema o un sistema di Dynkin, ed elencare la σ-algebra generata da una famiglia finita tramite i suoi atomi;
- indicare diverse famiglie che generano gli insiemi di Borel di $\mathbb{R}$ e di $\mathbb{R}^n$, e scrivere un aperto di $\mathbb{R}^n$ come unione numerabile di scatole diadica;
- verificare che una funzione su una σ-algebra è una misura, e lavorare con misure di conteggio, misure di Dirac e somme di masse puntuali;
- usare la monotonia, la subadditività numerabile e la continuità monotona, e dare un controesempio quando la misura è infinita;
- costruire il completamento di una misura;
- dimostrare il teorema π-λ e usarlo per dimostrare che due misure sono uguali.

## Prerequisiti

Da F1 servono l'insieme delle parti (@def:power-set), gli insiemi numerabili (@def:countable, @prop:card-countable-union, @thm:rationals-countable) e il teorema di Cantor (@thm:cantor-power-set). Da G1 servono gli spazi topologici (@def:tsp-topology). Da N3 servono gli insiemi aperti di $\mathbb{R}$ come unioni di intervalli (@exr:mtop-open-sets-of-r), gli insiemi $G_\delta$ e $F_\sigma$ (@def:baire-g-delta, @def:baire-f-sigma, @prop:baire-rationals) e gli insiemi di misura nulla (@def:leb-measure-zero, @def:leb-almost-everywhere). Dal Capitolo 1 servono l'elenco dei requisiti per una lunghezza e l'insieme di Vitali.
