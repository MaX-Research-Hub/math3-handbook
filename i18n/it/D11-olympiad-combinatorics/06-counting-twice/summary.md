---
title: Riepilogo
source: content/D11-olympiad-combinatorics/06-counting-twice/summary.md
source_hash: "5c6980f6"
translator: agent
reviewed_by: ""
---

- Per contare un insieme due volte, scrivilo come gli 1 di una tabella e somma le righe e le colonne. Le righe della matrice di incidenza di un sistema di insiemi danno le cardinalità degli insiemi, e le colonne danno il numero di insiemi per ogni punto (@eq:dbc-rows-columns). Le coppie di 1 in una riga contano le coppie di punti all'interno degli insiemi (@eq:dbc-pairs).
- Un sistema di insiemi regolare con $m$ insiemi di $k$ punti su $n$ punti, con $r$ insiemi per ogni punto e $\lambda$ insiemi per ogni coppia, soddisfa $nr = mk$, $\lambda \binom{n}{2} = m \binom{k}{2}$ e $\lambda (n - 1) = r (k - 1)$ (@prop:dbc-design). Quando queste relazioni danno valori frazionari, il sistema non esiste, come nel caso dei comitati di quattro persone su dieci (@ex:dbc-committees).
- A totale fisso, una somma di $\binom{x_i}{2}$ è minima quando gli $x_i$ sono uguali (@lem:dbc-convex). Questo trasforma un conteggio di coppie in una stima. Con $b = 2m + 1$ giudici, ogni concorrente dà almeno $m^2$ coppie concordi, e quindi $k/a \ge (b - 1)/(2b)$ (@prop:dbc-judges).
- Una tabella può contenere pesi. Le coppie di una permutazione con un punto fisso sono $n \cdot (n - 1)! = n!$, quindi $\sum_k k \, p_n(k) = n!$ (@prop:dbc-fixed-points), e una permutazione casuale ha in media un punto fisso. La linearità del valore atteso è lo stesso scambio di somme.
- In un grafo, le ciliegie contate per centri e per estremi danno $\sum_v \binom{\deg(v)}{2} = \sum_{\{u, w\}} \lvert N(u) \cap N(w) \rvert$ (@eq:dbc-cherries). Senza triangoli, $\deg(u) + \deg(v) \le n$ su ogni arco ed $e \le n^2/4$ (@ex:dbc-mantel). Senza 4-cicli, ogni coppia ha al più un vicino comune, ed $e \le \frac{n}{4} (1 + \sqrt{4n - 3})$ (@prop:dbc-no-c4).
- Un insieme di cardinalità $k$ appartiene a $k! \, (n - k)!$ delle $n!$ catene massimali, e una catena contiene al più un insieme di un'anticatena. Quindi $\sum_{A} 1/\binom{n}{\lvert A \rvert} \le 1$ per un'anticatena (@thm:dbc-lym), che dà la stima di Sperner $\binom{n}{\lfloor n/2 \rfloor}$.
- Un $k$-insieme è un arco di $k! \, (n - k)!$ degli $(n - 1)!$ ordini ciclici, e per $n \ge 2k$ una famiglia intersecante contiene al più $k$ archi di un ordine ciclico (@lem:dbc-katona). Quindi una famiglia intersecante di $k$-insiemi ha al più $\binom{n - 1}{k - 1}$ insiemi (@thm:dbc-ekr).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p_n(k)$ | il numero di permutazioni di $1, \dots, n$ con esattamente $k$ punti fissi | @sec:dbc-weights |
