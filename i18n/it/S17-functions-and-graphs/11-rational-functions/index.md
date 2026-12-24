---
title: "Funzioni razionali e asintoti"
source: content/S17-functions-and-graphs/11-rational-functions/index.md
source_hash: "fdb0ddaa"
translator: agent
reviewed_by: ""
---

Un serbatoio contiene 100 litri di acqua pulita. A partire dal tempo $t = 0$, entra acqua salata con 30 grammi di sale per ogni litro a un flusso di 5 litri al minuto, e il serbatoio non trabocca. Dopo $t$ minuti il serbatoio contiene $100 + 5t$ litri e $30 \cdot 5t = 150t$ grammi di sale. Quindi la concentrazione in grammi per litro è
$$ c(t) = \frac{150t}{100 + 5t} = \frac{30t}{t + 20}. $$
All'inizio la concentrazione è 0. Non può mai raggiungere 30, la concentrazione dell'acqua che entra, ma si avvicina a 30 quanto si vuole. La @fig:rfn-opening mostra il grafico per i tempi del problema e per tutti i numeri $t$.

::: figure fig:rfn-opening {fig=s17-rfn-opening width=1}
(a) La concentrazione $c(t) = \frac{30t}{t + 20}$ per $0 \le t \le 200$. Il grafico cresce da 0 e si avvicina alla retta tratteggiata $c = 30$. (b) La stessa formula per ogni $t \ne -20$. Appare un secondo ramo a sinistra, ed entrambi i rami si avvicinano alle rette tratteggiate $c = 30$ e $t = -20$.
:::

La funzione $c$ è un quoziente di due polinomi. Queste funzioni sono funzioni razionali. I loro grafici hanno caratteristiche che i grafici dei polinomi non hanno. Dove il denominatore è 0, il grafico può salire o scendere lungo una retta verticale, oppure può avere un singolo punto mancante. Lontano dall'origine il grafico può avvicinarsi a una retta orizzontale o obliqua. Queste rette sono gli asintoti del grafico. In questo capitolo le troviamo a partire dalla formula, dimostriamo che si comportano come dicono i disegni e tracciamo i grafici delle funzioni razionali.

::: note {for=teachers}
La Sezione 1 definisce le funzioni razionali e studia $\frac1x$, $\frac{1}{x^2}$ e le curve traslate $\frac{ax + b}{cx + d}$. La Sezione 2 dimostra che una radice del denominatore che non è radice del numeratore dà un asintoto verticale e tratta i buchi. La Sezione 3 dimostra i tre casi di asintoti orizzontali a partire dai gradi, con la stima della @prop:pdiv-proper-small del Capitolo 7. La Sezione 4 fa lo stesso per gli asintoti obliqui e dimostra che l'asintoto è unico. La Sezione 5 mette insieme i fatti in un metodo per tracciare i grafici. La parola «limite» non è usata; le definizioni sono scritte con le disuguaglianze e N1 le trasforma in limiti.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il dominio, le intercette e i buchi di una funzione razionale;
2. trovare gli asintoti verticali e dire da quale parte il grafico sale e da quale parte scende;
3. trovare l'asintoto orizzontale o obliquo a partire dai gradi e con la divisione, e dire da quale parte di esso si trova il grafico;
4. costruire lo schema dei segni di una funzione razionale e tracciarne il grafico;
5. usare il grafico di una funzione razionale in problemi come quello del serbatoio.

## Che cosa ti serve

Dal Capitolo 1 ti serve il dominio naturale (la @def:dom-natural). Dai Capitoli 2 e 3 ti servono i grafici traslati (il @thm:tr-combined) e la simmetria rispetto a un punto (il @thm:eo-centre). Dal Capitolo 7 ti servono il teorema della divisione (il @thm:pdiv-division), un polinomio più una frazione propria (la @prop:pdiv-fraction), la stima per le frazioni proprie (la @prop:pdiv-proper-small) e le radici comuni (la @prop:pdiv-common-roots). Dal Capitolo 10 ti servono le molteplicità, il segno di un polinomio vicino a un punto (il @lem:pgr-near) e gli schemi dei segni (il @thm:pgr-sign-between).
