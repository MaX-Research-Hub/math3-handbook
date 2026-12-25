---
title: Riepilogo
source: content/F5-computability/07-reductions/summary.md
source_hash: "23b11a60"
translator: agent
reviewed_by: ""
---

- Una riduzione molti-uno $f$ da $A$ a $B$ è totale e calcolabile con $x \in A \iff f(x) \in B$; una riduzione uno-uno è una riduzione iniettiva (@def:rice-many-one, @fig:rice-reduction). Le riduzioni si compongono, e la decidibilità scende lungo di esse, quindi l'indecidibilità sale (@prop:rice-transitive, @prop:rice-down). $K$ e $K_0$ si riducono l'uno all'altro (@prop:rice-k-k0).
- La totalità, l'equivalenza, l'arresto su $0$, l'avere dominio vuoto e l'essere la funzione costante $0$ sono indecidibili, per mezzo di un unico programma costruito con il teorema s-m-n (@prop:rice-totality, @prop:rice-equivalence).
- Teorema di Rice: ogni insieme di indici diverso da $\emptyset$ e $\mathbb{N}$ è indecidibile. Le proprietà del testo di un programma o del suo tempo di esecuzione non sono coperte (@def:rice-index-set, @thm:rice-rice, @fig:rice-rice).
- Il problema di corrispondenza di Post è indecidibile: un'istanza di una macchina ha una corrispondenza esattamente quando l'esecuzione si ferma. Con una sola lettera è decidibile (@def:rice-pcp, @lem:rice-pcp-run, @thm:rice-pcp, @prop:rice-pcp-unary, @fig:rice-pcp, @fig:rice-pcp-from-tm).
- Il problema della parola per i semigruppi è indecidibile, per mezzo di un sistema di Thue deterministico di una macchina. Il problema della parola per alcuni gruppi a presentazione finita e il problema della tassellazione sono anch'essi indecidibili (@def:rice-thue-system, @thm:rice-word-semigroups, @thm:rice-word-groups, @thm:rice-tiling, @fig:rice-thue, @fig:rice-wang).
- Teorema di Church: l'esecuzione di una macchina si scrive come un enunciato del primo ordine che è valido esattamente quando la macchina si ferma, quindi la validità è indecidibile (@prop:rice-tableau-sentence, @thm:rice-church, @fig:rice-tableau).
- La mortalità delle matrici $3 \times 3$ di interi e il decimo problema di Hilbert sono indecidibili. Ogni singola domanda ha una risposta; ciò che manca è un metodo uniforme (@thm:rice-mortality, @fig:rice-mortality).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A \le_m B$ | $A$ è riducibile molti-uno a $B$ | @sec:rice-reductions |
| $A \le_1 B$ | $A$ è riducibile uno-uno a $B$ | @sec:rice-reductions |
| $\mathrm{Tot}$ | gli indici delle funzioni totali | @sec:rice-programs |
| $\mathrm{Eq}$ | le coppie di indici della stessa funzione | @sec:rice-programs |
| $E$ | gli indici della funzione vuota | @sec:rice-programs |
| $\mathrm{PCP}$ | le istanze del problema di corrispondenza con una corrispondenza | @sec:rice-pcp |
| $D_{M, w}$ | l'istanza di una macchina $M$ sull'ingresso $w$ | @sec:rice-pcp |
| $T_M$ | il sistema semi-Thue di una macchina $M$ | @sec:rice-word |
| $x \sim y$ | $x$ e $y$ sono equivalenti in un sistema di Thue | @sec:rice-word |
| $\sigma_w$ | l'enunciato che descrive l'esecuzione su $w$ | @sec:rice-church |
