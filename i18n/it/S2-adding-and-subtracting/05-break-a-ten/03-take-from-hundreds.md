---
title: Scomporre un centinaio
source: content/S2-adding-and-subtracting/05-break-a-ten/03-take-from-hundreds.md
source_hash: "1e779b03"
translator: agent
reviewed_by: ""
---

La biblioteca della scuola ha 325 libri. I maestri ne prendono 172 per le classi. Quanti libri restano in biblioteca? Calcoliamo $325 - 172$.

Costruisci 325 con 3 piastre, 2 barre e 5 cubetti, come nella @fig:break-hundred-steps (a). Guarda prima le unità. Ci sono 5 unità e ne togli 2. Bastano: $5 - 2 = 3$. Ora guarda le decine. Ci sono 2 decine e ne devi togliere 7. Non bastano.

::: figure fig:break-hundred-steps {fig=s2-break-hundred-steps width=1}
$325 - 172$ con i blocchi. (a) 325 come 3 piastre, 2 barre e 5 cubetti. (b) Una piastra ora è dieci barre (bianche): 2 piastre, 12 barre e 5 cubetti. Poi si tolgono 1 piastra, 7 barre e 2 cubetti.
:::

Allora scomponi un centinaio. Cambia una piastra con dieci barre, come nella @fig:break-hundred-steps (b). Ora ci sono 2 piastre, 12 barre e 5 cubetti. È ancora 325, perché una piastra vale dieci barre. Ora le decine bastano: $12 - 7 = 5$. Poi le centinaia: $2 - 1 = 1$. Restano 1 piastra, 5 barre e 3 cubetti. Quindi $325 - 172 = 153$ e 153 libri restano in biblioteca.

La @fig:break-hundred-written mostra gli stessi passaggi in colonna. Le unità non hanno bisogno di nessun cambio. Le 3 centinaia vengono cancellate e diventano 2, e le 2 decine vengono cancellate e diventano 12.

::: figure fig:break-hundred-written {fig=s2-break-hundred-written width=0.4}
$325 - 172$ in colonna. Il 3 viene cancellato e diventa 2, e le 2 decine diventano 12.
:::

::: proposition prop:brk-break-next-place (Scomporre il posto successivo)
Se in un posto il numero di sopra non ha abbastanza, scomponi uno del posto successivo a sinistra. Una decina diventa dieci unità, un centinaio diventa dieci decine. Il numero di sopra resta lo stesso, e ora in quel posto ce n'è abbastanza.
:::

::: proof (Perché funziona)
Un centinaio vale dieci decine, come una decina vale dieci unità (@prop:break-a-hundred). Quindi il cambio toglie uno da un posto e rimette la stessa quantità nel posto successivo a destra. Il numero non cambia. Dopo il cambio in quel posto c'è almeno 10, e tu togli al massimo 9.
:::

::: example ex:brk-two-breaks (Due cambi)
Quanto fa $432 - 175$? Unità: 2 è meno di 5, quindi scomponi una decina. 432 diventa 4 centinaia, 2 decine e 12 unità. Ora $12 - 5 = 7$. Decine: restano 2 decine e ne servono 7. Scomponi un centinaio: ora ci sono 3 centinaia e 12 decine. $12 - 7 = 5$. Centinaia: $3 - 1 = 2$. Quindi $432 - 175 = 257$. Controlla: $257 + 175 = 432$.
:::

Vai da destra verso sinistra: prima le unità, poi le decine, poi le centinaia. In ogni posto può servire un cambio. A volte in mezzo c'è uno zero, come in $403 - 168$. Allora non ci sono decine da scomporre, e prima scomponi un centinaio. Il Capitolo 6 mostra come si fa.

::: pitfall pit:brk-forget-cross (Cancella e scrivi uno in meno)
Kim calcola $64 - 28$. Scompone una decina e ottiene $14 - 8 = 6$ unità. Ma dimentica che 64 ora ha solo 5 decine, e scrive $6 - 2 = 4$ decine. La sua risposta è 46, ed è sbagliata. Quando scomponi una decina, cancella la cifra delle decine e scrivi uno in meno sopra. Allora $5 - 2 = 3$, e $64 - 28 = 36$.
:::

::: check chk:brk-take-from-hundreds
1. Calcola $437 - 265$.
2. Calcola $524 - 316$.
3. Calcola $341 - 158$. Quanti cambi ti servono?
:::
