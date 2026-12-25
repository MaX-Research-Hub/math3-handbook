---
title: Prova, controlla e migliora
source: content/S8-patterns-rules-and-data/07-missing-number/04-mbx-guess.md
source_hash: "881bcf54"
translator: agent
reviewed_by: ""
---

Kim pensa a un numero. Lo moltiplica per sé stesso e poi aggiunge il numero. Ottiene 90. Qual è il suo numero? L'equazione è $\square \times \square + \square = 90$. Qui la casella compare tre volte, quindi non c'è un ultimo passo da annullare. Ben usa un altro metodo: prova, controlla e migliora. Mette un numero nella casella e calcola il lato sinistro. Se il risultato è troppo piccolo, prova un numero più grande. Se è troppo grande, prova un numero più piccolo. La @fig:mbx-guess mostra i suoi tentativi.

::: figure fig:mbx-guess {fig=s8-mbx-guess width=1}
Prova, controlla e migliora per $\square \times \square + \square = 90$. (a) La tabella dei tentativi e dei risultati. (b) I quattro tentativi su una linea dei numeri: ogni tentativo si avvicina a 9.
:::

Il suo primo tentativo è 5: $5 \times 5 + 5 = 30$, troppo piccolo. Il secondo tentativo è 10: $10 \times 10 + 10 = 110$, troppo grande. Quindi il numero è tra 5 e 10. Prova 8: $64 + 8 = 72$, troppo piccolo. Prova 9: $81 + 9 = 90$. È giusto, quindi il numero di Kim è 9.

Perché «troppo piccolo» richiede un tentativo più grande? Un numero più grande nella casella rende più grande ogni parte del lato sinistro, quindi il risultato cresce insieme al tentativo, come nella @prop:mbx-one-answer. Quindi ogni controllo ti dice da che parte andare.

::: example ex:mbx-card (Un cartoncino di 40 quadretti)
Un cartoncino è un rettangolo. È lungo 3 cm più di quanto è largo, e lo coprono esattamente 40 quadretti di lato 1 cm. Quanto è largo? Prova con una larghezza, aggiungi 3 per ottenere la lunghezza e moltiplica, come nella @fig:mbx-card. Prova 4: $4 \times 7 = 28$, troppo piccolo. Prova 6: $6 \times 9 = 54$, troppo grande. Prova 5: $5 \times 8 = 40$. Il cartoncino è largo 5 cm e lungo 8 cm.
:::

::: figure fig:mbx-card {fig=s8-mbx-card width=1}
Tre tentativi per il cartoncino. Ogni rettangolo è lungo 3 cm più di quanto è largo. (a) Larghezza 4: 28 quadretti. (b) Larghezza 6: 54 quadretti. (c) Larghezza 5: 40 quadretti, che è giusto.
:::

::: pitfall pit:mbx-wild (Provare senza un piano)
L'amico di Ben prova 3, poi 20, poi 7, e non guarda mai i risultati. Ogni controllo ti dice da che parte andare. Scegli il tentativo successivo tra l'ultimo tentativo troppo piccolo e l'ultimo tentativo troppo grande.
:::

::: check chk:mbx-guess
1. Trova la casella: $\square \times \square = 144$.
2. Usa prova, controlla e migliora: $\square \times \square + \square = 56$.
3. Due numeri naturali consecutivi, come 6 e 7, moltiplicati danno 132. Quali sono?
:::
