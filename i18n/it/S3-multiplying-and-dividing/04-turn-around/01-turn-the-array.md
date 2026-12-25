---
title: Girare lo schieramento
source: content/S3-multiplying-and-dividing/04-turn-around/01-turn-the-array.md
source_hash: "8200f211"
translator: agent
reviewed_by: ""
---

Metti 21 gettoni in 3 righe di 7, come nella @fig:trn-turn (a). Ora gira il foglio di un quarto di giro. I gettoni non si muovono sul foglio, ma ora formano 7 righe di 3, come in (b). Nessun gettone viene aggiunto e nessun gettone viene tolto.

::: figure fig:trn-turn {fig=s3-trn-turn width=1}
(a) 3 righe di 7. (b) Lo stesso schieramento dopo un quarto di giro: 7 righe di 3.
:::

Quindi i due schieramenti hanno lo stesso numero di gettoni: $3 \times 7 = 7 \times 3$. Entrambi fanno 21.

::: proposition prop:trn-any-order (Moltiplica in qualsiasi ordine)
Quando moltiplichi due numeri, ottieni lo stesso prodotto in qualsiasi ordine. Per esempio, $3 \times 7 = 7 \times 3 = 21$. La chiamiamo la regola dello scambio.
:::

::: proof (Perché funziona)
Fai uno schieramento con 3 righe di 7. Ha $3 \times 7$ elementi. Giralo di un quarto di giro. Le righe diventano colonne e le colonne diventano righe, quindi ora ha 7 righe di 3: $7 \times 3$ elementi. Girare non aggiunge né toglie elementi, quindi i due prodotti sono uguali. Questo funziona per qualsiasi schieramento, quindi funziona per due numeri qualsiasi.
:::

::: example ex:trn-big-small (Conta nel modo facile)
Quanto fa $2 \times 9$? Contare di nove in nove, 2 passi? È difficile. Gira: $9 \times 2$ è il doppio di 9, che fa 18. Quindi $2 \times 9 = 18$.
:::

::: pitfall pit:trn-not-for-minus (Solo per moltiplicare e sommare)
Ben dice: «Posso girare ogni operazione». Per $+$ e $\times$, l'ordine non cambia il risultato. Ma $7 - 3 = 4$, e $3 - 7$ non fa 4: non puoi togliere 7 gettoni da 3 gettoni. La regola dello scambio vale per la moltiplicazione e per l'addizione.
:::

::: check chk:trn-turn
1. $4 \times 6 = 24$. Quanto fa $6 \times 4$?
2. Disegna uno schieramento di 2 righe di 5. Giralo. Quante righe ha ora?
3. Che cosa è più facile da contare: $3 \times 10$ oppure $10 \times 3$?
:::
