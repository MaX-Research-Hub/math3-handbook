---
title: "Scegliere: le combinazioni"
source: content/S21-counting-and-probability/03-choosing-subsets/index.md
source_hash: "b544a122"
translator: agent
reviewed_by: ""
---

Due club hanno 10 soci ciascuno. Il primo club sceglie 3 dei suoi soci per un comitato. Il secondo club sceglie un presidente, un segretario e un tesoriere, tre persone diverse. I due club hanno lo stesso numero di possibilità di scelta?

::: figure fig:cmb-opening {fig=s21-cmb-opening width=0.9}
A sinistra, i $3! = 6$ elenchi delle tre persone $A$, $B$ e $C$ come presidente, segretario e tesoriere. A destra, l'unico comitato $\{A, B, C\}$. Tutti e sei gli elenchi danno lo stesso comitato.
:::

Il secondo club assegna tre cariche in ordine, quindi per il Capitolo 2 ha $10 \cdot 9 \cdot 8 = 720$ possibilità di scelta. Nel comitato del primo club non c'è un ordine. Ogni comitato di tre persone compare tra le 720 possibilità esattamente $3! = 6$ volte, come mostra la @fig:cmb-opening. Quindi il primo club ha solo $\frac{720}{6} = 120$ possibilità di scelta. Questo capitolo trasforma questa divisione in una formula e la usa per contare mani di carte, comitati e distribuzioni di dolci.

::: note {for=teachers}
Il passo più difficile in un problema di conteggio arriva prima di qualsiasi formula. La @sec:cmb-order comincia con un criterio: scrivi due degli oggetti che stai contando con gli stessi elementi in ordine diverso e decidi se sono lo stesso oggetto. La @sec:cmb-formula definisce le combinazioni e il coefficiente binomiale $\binom{n}{k}$ e ne dimostra la formula in due modi: per divisione e per corrispondenza con stringhe di S e N. La @sec:cmb-symmetry dimostra che $\binom{n}{k} = \binom{n}{n - k}$ associando a ogni scelta gli oggetti che esclude. La @sec:cmb-mixed combina le combinazioni con i due principi del Capitolo 1. La @sec:cmb-stars distribuisce oggetti uguali con stelle e barre. Fai applicare agli studenti il criterio ad alta voce su ogni esercizio prima di scegliere una formula.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. decidere se l'ordine conta in un conteggio, con il criterio della @sec:cmb-order;
2. calcolare il numero $\binom{n}{k}$ di modi per scegliere $k$ oggetti tra $n$ oggetti;
3. dimostrare identità tra coefficienti binomiali con un conteggio;
4. combinare scelte con il principio di moltiplicazione e il principio di addizione;
5. contare i modi di distribuire oggetti uguali a più persone.

## Che cosa ti serve

Dal Capitolo 1 ti servono il [[multiplication-principle|principio di moltiplicazione]], il [[addition-principle|principio di addizione]] e i [[school-subset|sottoinsiemi]] di un insieme. Dal Capitolo 2 ti servono le [[k-permutation|disposizioni]] di $k$ oggetti tra $n$ (@thm:pmn-some), il [[n-factorial|fattoriale]] e le parole con lettere ripetute (@thm:pmn-repeats).
