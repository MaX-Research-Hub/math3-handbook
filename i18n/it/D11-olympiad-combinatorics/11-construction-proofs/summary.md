---
title: Riepilogo
source: content/D11-olympiad-combinatorics/11-construction-proofs/summary.md
source_hash: "74865d32"
translator: agent
reviewed_by: ""
---

- Un problema che chiede un valore massimo o minimo richiede una stima e un esempio che lo raggiunge. Per $n$ torri pacifiche il quadrato vuoto più grande che esiste sempre ha lato $\lfloor \sqrt{n - 1} \rfloor$ (@prop:cons-rooks). I blocchi di colonne danno la stima, e lo scambio delle due cifre del numero di riga in base $m$ dà l'esempio.
- L'induzione costruisce un oggetto a partire da uno più piccolo. La riflessione trasforma $G_d$ in $G_{d+1}$, un elenco di tutte le parole binarie in cui i vicini differiscono in una sola posizione (@prop:cons-gray). Un circuito euleriano del grafo di de Bruijn $D_k$ dà una successione ciclica di lunghezza $2^k$ che mostra ogni parola di lunghezza $k$ una sola volta (@lem:cons-directed-euler, @thm:cons-de-bruijn).
- Una regola golosa prende il pezzo migliore a ogni passo. Per le frazioni unitarie termina sempre con denominatori distinti (@prop:cons-egyptian), per le monete può fallire, e per i grafi dà un insieme indipendente con $n/(\Delta + 1)$ vertici (@ex:cons-independent).
- Un algoritmo è una dimostrazione che il suo risultato esiste. I cicli di mosse su tre e quattro scatole raddoppiano le monete e costruiscono torri di 2, e così si arriva a $2010^{2010^{2010}}$ monete nell'IMO 2010 (@lem:cons-double, @lem:cons-tower, @prop:cons-boxes). Un cambiamento determina le scatole delle carte vicine, e questo lascia 12 distribuzioni nell'IMO 2000 (@lem:cons-change, @prop:cons-magician).
- Nei problemi più difficili l'esempio mostra dove la stima deve essere esatta. Un cerchio rosso per ogni gruppo di righe da $2^t$ a $2^{t+1} - 1$ raggiunge la stima $\lfloor \log_2 n \rfloor + 1$, ottenuta con le somme delle righe, nell'IMO 2023 (@lem:cons-ninja-sum, @prop:cons-japanese). Nell'IMO 2018 Amy usa metà dei siti, Ben risponde dentro cicli di quattro siti, ed entrambi danno 100 (@prop:cons-stones).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G_d$ | il codice di Gray riflesso di lunghezza $d$ | @sec:cons-induction |
