---
title: Moltiplicare per 10, 100 e 1000
source: content/S6-decimals-and-percent/02-decimal-places/04-times-ten-hundred-thousand.md
source_hash: "935ef705"
translator: agent
reviewed_by: ""
---

All'inizio del capitolo Lan ha chiesto quanto è alta una pila di 10 fogli, se un foglio è spesso 0.1 mm. Ora rispondiamo alla sua domanda, e per qualsiasi numero decimale.

## Dieci copie di una parte

Quanto fa $10 \times 0.04$? Guarda la @fig:dpl-ten-copies. In (a), ciascuna delle 10 colonne ha 4 caselle colorate. Quattro caselle valgono 0.04, quindi il quadrato mostra 10 copie di 0.04. In (b), le stesse 40 caselle riempiono 4 colonne intere. 4 colonne valgono 4 decimi.

::: figure fig:dpl-ten-copies {fig=s6-dpl-ten-copies width=0.8}
Perché $10 \times 0.04 = 0.4$. (a) Dieci copie di 4 centesimi, 4 caselle in ogni colonna. (b) Le stesse 40 caselle riempiono 4 colonne, che valgono 4 decimi.
:::

Quindi $10 \times 0.04 = 0.4$. Il 4 stava nella posizione dei centesimi, ora è nella posizione dei decimi. Si è spostato di una posizione verso sinistra. È quello che dice la @prop:dpl-ten-of-each: 10 centesimi formano 1 decimo, quindi 10 volte 4 centesimi formano 4 decimi.

## Le cifre si spostano, la virgola resta

Ora guarda la @fig:dpl-times-chart. Ogni riga è 10 volte la riga sopra. Ogni cifra si sposta di una posizione verso sinistra, e la virgola non si muove.

::: figure fig:dpl-times-chart {fig=s6-dpl-times-chart width=1}
Una tabella del valore posizionale con le righe 0.347; 3.47; 34.7 e 347. Ogni riga è 10 volte la riga sopra. Le frecce collegano ogni cifra alla stessa cifra una posizione a sinistra.
:::

::: proposition prop:dpl-times-power (Moltiplicare per 10, 100 e 1000)
Per moltiplicare un numero decimale per 10, sposta ogni cifra di una posizione verso sinistra. Per moltiplicare per 100, sposta ogni cifra di due posizioni verso sinistra. Per moltiplicare per 1000, sposta ogni cifra di tre posizioni verso sinistra. La virgola resta dov'è.
:::

::: proof (Perché funziona)
Per la @prop:dpl-place-worth, ogni posizione vale 10 volte la posizione alla sua destra. Quando moltiplichiamo per 10, ogni parte del numero diventa 10 volte più grande. Quindi 3 decimi diventano 3 unità, 4 centesimi diventano 4 decimi, e così via: ogni cifra va nella posizione alla sua sinistra. Moltiplicare per 100 significa moltiplicare per 10 e poi ancora per 10, quindi ogni cifra si sposta di due posizioni. Moltiplicare per 1000 significa moltiplicare per 10 tre volte, quindi ogni cifra si sposta di tre posizioni.
:::

Molti dicono: «la virgola si sposta a destra». Il risultato è lo stesso, ma sono le cifre a cambiare posizione. La virgola sta sempre dopo le unità.

::: example ex:dpl-paper-stack (Le pile di carta di Lan)
Un foglio è spesso 0.1 mm.

- 10 fogli: $10 \times 0.1 = 1$. L'1 si sposta dai decimi alle unità. La pila è alta 1 mm.
- 100 fogli: $100 \times 0.1 = 10$. L'1 si sposta di due posizioni, nelle decine. La pila è alta 10 mm.
- 1000 fogli: $1000 \times 0.1 = 100$. L'1 si sposta di tre posizioni, nelle centinaia. La pila è alta 100 mm.

È quello che mostra la @fig:dpl-opening.
:::

::: example ex:dpl-fill-zeros (Le posizioni vuote prendono uno zero)
Calcola $1000 \times 0.52$. Il 5 è nei decimi e il 2 è nei centesimi. Sposta ogni cifra di tre posizioni verso sinistra: il 5 va nelle centinaia e il 2 va nelle decine. La posizione delle unità è vuota, quindi lì scriviamo uno zero: $1000 \times 0.52 = 520$.
:::

::: example ex:dpl-times-hundred (Un numero decimale per 100)
Calcola $100 \times 0.026$. Il 2 si sposta dai centesimi alle unità, e il 6 si sposta dai millesimi ai decimi. Quindi $100 \times 0.026 = 2.6$. Verifica con le frazioni: $100 \times \frac{26}{1000} = \frac{2600}{1000} = \frac{26}{10} = 2.6$.
:::

::: pitfall pit:dpl-add-zero (Aggiungi uno zero)
Per i numeri naturali conosci un trucco veloce: $25 \times 10 = 250$, quindi «aggiungi uno zero». Questo non funziona per i decimali. Kim scrive $2.5 \times 10 = 2.50$. Ma 2.50 è lo stesso numero di 2.5. La risposta giusta è 25: il 2 si sposta nelle decine e il 5 nelle unità. Sposta le cifre, non gli zeri.
:::

::: check chk:dpl-times
1. Calcola $10 \times 6.3$, $100 \times 6.3$ e $1000 \times 6.3$.
2. Calcola $100 \times 0.007$.
3. Una moneta è spessa 1.85 mm. Quanto è alta una pila di 100 monete?
:::
