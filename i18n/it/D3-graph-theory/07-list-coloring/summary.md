---
title: Riepilogo
source: content/D3-graph-theory/07-list-coloring/summary.md
source_hash: "48f2db5a"
translator: agent
reviewed_by: ""
---

- Un'assegnazione di liste $L$ assegna a ogni vertice un insieme di colori, e una $L$-colorazione è una colorazione propria che prende ogni colore dalla lista del proprio vertice. Un grafo è $k$-selezionabile se ogni assegnazione di liste di dimensione $k$ ha una $L$-colorazione, e il numero di scelta $\operatorname{ch}(G)$ è il più piccolo $k$ con questa proprietà. Soddisfa $\chi \le \operatorname{ch} \le \operatorname{col} \le \Delta + 1$.
- La distanza tra $\operatorname{ch}$ e $\chi$ può essere grande quanto si vuole: $K_{m,m}$ con $m = \binom{2k-1}{k}$ è bipartito e non è $k$-selezionabile. $K_{3,3}$ non è 2-selezionabile.
- Erdős, Rubin e Taylor: un grafo connesso è 2-selezionabile se e solo se il suo cuore è $K_1$, un ciclo pari o $\theta_{2,2,2m}$. I cicli pari e $K_{2,3}$ sono 2-selezionabili.
- Un grafo connesso ha una colorazione con liste di dimensione $\deg(v)$ a meno che non sia un albero di Gallai. Per i grafi 2-connessi, un arco con liste diverse dà margine all'ordine goloso, mentre liste uguali riportano al teorema di Brooks.
- Teorema di Thomassen: in una quasi-triangolazione con due vertici esterni adiacenti già colorati, liste di dimensione 3 sul ciclo esterno e di dimensione 5 all'interno sono sufficienti. L'induzione procede spezzando lungo una corda, oppure togliendo un vertice esterno e tenendo di riserva due dei suoi colori. Quindi ogni grafo planare è 5-selezionabile.
- Alcuni grafi planari non sono 4-selezionabili (Voigt): ci sono copie di un gadget per ogni coppia di colori sugli estremi di un arco. I grafi planari privi di triangoli sono 4-selezionabili, e i grafi planari bipartiti sono 3-selezionabili grazie al teorema di Alon-Tarsi sulle orientazioni.
- Un nucleo di un grafo orientato è un insieme indipendente che riceve un arco da ogni altro vertice. Se un'orientazione è perfetta rispetto ai nuclei, liste più lunghe dei gradi uscenti sono sufficienti.
- Teorema di Galvin: i grafi bipartiti hanno $\operatorname{ch}' = \Delta$. Gli accoppiamenti stabili danno i nuclei di un'orientazione del grafo delle linee con gradi uscenti al più $\Delta - 1$. La congettura della colorazione con liste $\operatorname{ch}' = \chi'$ per tutti i multigrafi è ancora aperta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L$ | un'assegnazione di liste | @sec:lcol-lists |
| $\operatorname{ch}(G)$ | il numero di scelta di $G$ | @sec:lcol-lists |
| $\theta_{a,b,c}$ | due vertici uniti da tre cammini internamente disgiunti di lunghezze $a$, $b$, $c$ | @sec:lcol-two-choosable |
| $\operatorname{ch}'(G)$ | l'indice cromatico da liste di $G$ | @sec:lcol-galvin |
