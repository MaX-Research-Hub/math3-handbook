---
title: Riportare un centinaio
source: content/S2-adding-and-subtracting/04-carrying/03-carry-a-hundred.md
source_hash: "6540ef76"
translator: agent
reviewed_by: ""
---

La mattina 254 persone visitano lo zoo. Il pomeriggio ne arrivano altre 172. Quante persone visitano lo zoo quel giorno? Calcoliamo $254 + 172$.

Costruisci entrambi i numeri con i blocchi e mettili insieme. Ottieni 3 piastre, 12 barre e 6 cubetti piccoli, come nella @fig:carry-hundred-steps (a). Guarda prima le unità: $4 + 2 = 6$. È 9 o meno, quindi non c'è nessun riporto. Ora guarda le decine: $5 + 7 = 12$. È più di 9.

::: figure fig:carry-hundred-steps {fig=s2-carry-hundred-steps width=1}
$254 + 172$ con i blocchi. (a) Insieme: 3 piastre, 12 barre e 6 cubetti piccoli. La linea tratteggiata circonda dieci barre. (b) Le dieci barre ora sono una piastra (bianca): 4 piastre, 2 barre e 6 cubetti piccoli.
:::

Quindi cambia dieci barre con una piastra, come nella @fig:carry-hundred-steps (b). Dieci decine sono un centinaio, quindi la quantità non cambia. Ora ci sono 4 piastre, 2 barre e 6 cubetti piccoli. Quindi $254 + 172 = 426$, e 426 persone visitano lo zoo.

La @fig:carry-hundred-written mostra gli stessi passaggi in colonna. Le unità non hanno bisogno di riporto. Le decine sono 12. Scrivi 2 al posto delle decine e un piccolo 1 sopra le centinaia: è il centinaio del riporto. Poi le centinaia: $1 + 2 + 1 = 4$.

::: figure fig:carry-hundred-written {fig=s2-carry-hundred-written width=0.3}
$254 + 172$ in colonna. Il piccolo 1 sopra le centinaia è il centinaio del riporto.
:::

::: proposition prop:carry-next-place (Riportare al posto successivo)
Se in un posto arrivi a 10 o più, cambia dieci di quel posto con uno del posto successivo a sinistra. Dieci unità fanno una decina, e dieci decine fanno un centinaio. Scrivi quello che resta e aggiungi l'1 del riporto al posto successivo.
:::

::: proof (Perché funziona)
Un centinaio è dieci decine, come una decina è dieci unità (@prop:break-a-hundred). Quindi il cambio non modifica la somma. In un posto arrivi al massimo a $9 + 9 = 18$, più 1 se c'è un riporto: al massimo 19. Quindi un solo riporto da ogni posto basta sempre, e quello che resta è una cifra sola.
:::

::: example ex:carry-two-carries (Due riporti)
Quanto fa $257 + 175$? Unità: $7 + 5 = 12$. Scrivi 2 e riporta 1 alle decine. Decine: $1 + 5 + 7 = 13$. Scrivi 3 e riporta 1 alle centinaia. Centinaia: $1 + 2 + 1 = 4$. Quindi $257 + 175 = 432$. Nel Capitolo 5 trovi $432 - 175 = 257$ (@ex:brk-two-breaks). I due calcoli vanno insieme: i riporti della somma sono i cambi della differenza, al contrario.
:::

::: example ex:carry-tens-only (Un riporto solo nelle decine)
Quanto fa $381 + 145$? Unità: $1 + 5 = 6$, nessun riporto. Decine: $8 + 4 = 12$. Scrivi 2 e riporta 1. Centinaia: $1 + 3 + 1 = 5$. Quindi $381 + 145 = 526$.
:::

::: pitfall pit:carry-each-place (Guarda ogni posto)
Kim calcola $254 + 172$. Le unità non hanno bisogno di riporto, quindi lei pensa che nemmeno le decine ne abbiano bisogno. Per $5 + 7 = 12$ scrive solo 2, dimentica il centinaio del riporto e ottiene 326. Devi guardare ogni posto. Un riporto può arrivare dappertutto: nelle unità, nelle decine, in tutte e due o da nessuna parte. Controlla la risposta a mente: 254 è più di 250, e 172 è più di 150, quindi la somma è più di 400.
:::

::: check chk:carry-hundred
1. Calcola $163 + 254$.
2. Calcola $348 + 276$. Quanti riporti servono?
3. Una scuola ha 186 bambine e 207 bambini. Quanti alunni ci sono nella scuola?
:::
