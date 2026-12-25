---
title: Sottrarre in colonna
source: content/S2-adding-and-subtracting/06-columns/03-subtract-in-columns.md
source_hash: "9da3e4d4"
translator: agent
reviewed_by: ""
---

Alla festa c'erano 724 bicchieri di succo. Ne ha venduti 358. Quanti bicchieri restano? Calcoliamo $724 - 358$. Scrivi 358 sotto 724, con le unità sotto le unità. Poi sottrai una cifra alla volta, da destra, come nella @fig:col-sub-steps.

::: figure fig:col-sub-steps {fig=s2-col-sub-steps width=0.85}
$724 - 358$, una cifra alla volta. (a) Unità: scomponi una decina, poi $14 - 8 = 6$. (b) Decine: scomponi un centinaio, poi $11 - 5 = 6$. (c) Centinaia: $6 - 3 = 3$.
:::

Unità: ci sono 4 unità, e devi toglierne 8. Non bastano, quindi scomponi una decina. Cancella le 2 decine e scrivi 1. Cancella le 4 unità e scrivi 14. Ora $14 - 8 = 6$.

Decine: resta 1 decina, e devi toglierne 5. Non bastano, quindi scomponi un centinaio. Cancella il 7 e scrivi 6. La decina diventa 11 decine. Nella @fig:col-sub-steps (b) l'11 piccolo sta sopra le decine. Ora $11 - 5 = 6$.

Centinaia: $6 - 3 = 3$. Quindi $724 - 358 = 366$, e restano 366 bicchieri.

Questo modo di sottrarre si chiama **sottrazione in colonna**. Hai fatto ogni passaggio nel Capitolo 5. Ora puoi fare tutti i passaggi in una volta sola.

::: proposition prop:col-sub-steps (Sottrazione in colonna)
Scrivi il numero più grande in alto, con le unità sotto le unità. Inizia dalle unità e vai verso sinistra una cifra alla volta. In ogni posto, guarda la cifra in alto. Se è troppo piccola, scomponi uno del posto successivo a sinistra: cancella quella cifra e scrivi uno in meno, e scrivi la cifra in alto con 10 in più. Poi togli la cifra in basso da quella in alto, e scrivi il risultato.
:::

::: proof (Perché funziona)
Togli ogni cifra da quella del suo posto, così togli tutte le parti del numero in basso (@prop:brk-place-by-place). Un cambio trasforma uno di un posto in dieci del posto a destra, quindi il numero in alto non cambia (@prop:brk-break-next-place). Dopo un cambio la cifra in alto è almeno 10, e quella in basso è al massimo 9, quindi il passaggio funziona sempre.
:::

## Controlla con un'addizione

Puoi controllare una differenza con un'addizione. Se $724 - 358 = 366$, allora $366 + 358$ deve dare di nuovo 724. Unità: $6 + 8 = 14$. Scrivi 4 e riporta 1. Decine: $1 + 6 + 5 = 12$. Scrivi 2 e riporta 1. Centinaia: $1 + 3 + 3 = 7$. La somma è 724, quindi il risultato 366 è giusto. Nel Capitolo 7 impari altri modi per controllare.

::: example ex:col-one-break (Un cambio)
Quanto fa $852 - 317$? Unità: 2 è minore di 7, quindi scomponi una decina: 5 decine diventano 4, e 2 unità diventano 12. $12 - 7 = 5$. Decine: $4 - 1 = 3$. Centinaia: $8 - 3 = 5$. Quindi $852 - 317 = 535$. Controllo: $535 + 317 = 852$.
:::

::: pitfall pit:col-forget-cross (Cancella dopo ogni cambio)
Kim calcola $852 - 317$. Scompone una decina e scrive 12 sopra il 2. Ma non cancella le 5 decine. Nelle decine fa $5 - 1 = 4$, e ottiene 545. Il controllo mostra l'errore: $545 + 317 = 862$, non 852. Un cambio toglie una decina dalle decine, quindi la cifra delle decine deve diventare più piccola di uno.
:::

::: check chk:col-sub-steps
1. Calcola $645 - 271$.
2. Calcola $913 - 486$.
3. Controlla il risultato della domanda 2 con un'addizione.
:::
