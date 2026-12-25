---
title: Trovare valori sulle rette
source: content/S9-ratio-and-rate/05-double-number-lines/02-finding-values.md
source_hash: "7b440c65"
translator: agent
reviewed_by: ""
---

Un rubinetto riempie un serbatoio a ritmo costante: 12 L di acqua in 8 minuti. Quanta acqua esce in 5 minuti? Il numero 5 non è un divisore di 8, quindi non arrivi a 5 min dividendo una volta sola la coppia (8 min, 12 L). Una doppia retta dei numeri ti permette di arrivarci con passi piccoli e sicuri.

## Quattro mosse

Parti da una coppia che conosci e crea nuove coppie. Ogni mossa fa la stessa cosa su entrambe le rette, e la @prop:dnl-same-ratio ti dice che la nuova coppia sta sulla stessa doppia retta dei numeri.

- Moltiplica. Vai 2, 3 o più volte più lontano su entrambe le rette. Da 8 min e 12 L ottieni 16 min e 24 L.
- Dimezza, o dividi per un altro numero. Vai a metà strada su entrambe le rette. Da 8 min e 12 L ottieni 4 min e 6 L.
- Arriva all'unità. Dividi entrambi i valori per quello della retta superiore. Da 8 min e 12 L ottieni 1 min e $12 \div 8 = 1.5$ L.
- Somma i pezzi. Metti due coppie note una di seguito all'altra. Da 4 min e 6 L e da 1 min e 1.5 L ottieni 5 min e 7.5 L.

La @fig:dnl-strategies mostra le tre mosse che rispondono alla domanda sul rubinetto.

::: figure fig:dnl-strategies {fig=s9-dnl-strategies width=1}
Tre mosse su una doppia retta dei numeri di minuti e litri. In alto: dimezza 8 min e 12 L e hai 4 min e 6 L. Al centro: dividi per 8 e hai 1 min e 1.5 L. In basso: somma le coppie di 4 min e di 1 min e hai 5 min e 7.5 L.
:::

Quindi il rubinetto dà 7.5 L in 5 minuti. Puoi arrivare alla stessa risposta in altri modi. La coppia per 1 minuto è 1 min e 1.5 L, e 5 minuti sono 5 copie di questa coppia, quindi danno $5 \times 1.5 = 7.5$ L. Arrivare alla stessa risposta per due strade è un buon controllo.

La mossa «somma i pezzi» ha bisogno di un motivo, perché non è una moltiplicazione. Lo dà la prossima proposizione.

::: proposition prop:dnl-add (Somma di due coppie)
Due coppie $x_1$ su $y_1$ e $x_2$ su $y_2$ stanno sulla stessa doppia retta dei numeri. Allora ci sta anche la coppia $x_1 + x_2$ su $y_1 + y_2$. E ci sta la coppia $x_1 - x_2$ su $y_1 - y_2$ quando $x_1$ è maggiore di $x_2$.
:::

::: proof
Sia la coppia nota della retta $a$ su $b$, e sia $k = \tfrac{b}{a}$. Per la @prop:dnl-same-ratio, $y_1 = k \times x_1$ e $y_2 = k \times x_2$. Sommiamo le due equazioni: $y_1 + y_2 = k \times x_1 + k \times x_2 = k \times (x_1 + x_2)$. È la regola della @prop:dnl-same-ratio per il valore $x_1 + x_2$ della retta superiore, quindi sulla retta inferiore gli corrisponde $y_1 + y_2$. Se invece di sommare le equazioni le sottraiamo, otteniamo la seconda affermazione.
:::

La dimostrazione usa la proprietà distributiva: $k \times x_1 + k \times x_2 = k \times (x_1 + x_2)$. Sulla figura, metti un passo di $x_1$ e un passo di $x_2$ uno di seguito all'altro sulla retta superiore. Stanno sopra un passo di $y_1$ e un passo di $y_2$ sulla retta inferiore.

## Valori tra due tacche

Un'auto consuma carburante a ritmo costante: 6 L ogni 100 km. Quanto carburante consuma in un viaggio di 250 km? La @fig:dnl-part-step mostra la doppia retta dei numeri.

::: figure fig:dnl-part-step {fig=s9-dnl-part-step width=1}
Un'auto consuma 6 L di carburante ogni 100 km. Le tacche sono a passi di 100 km e 6 L. Il viaggio di 250 km è a metà tra 200 km e 300 km, quindi il carburante è a metà tra 12 L e 18 L.
:::

Il valore 250 km è a metà tra le tacche 200 km e 300 km. La retta inferiore ha passi uguali, quindi il carburante è a metà tra 12 L e 18 L, cioè 15 L. Con le quattro mosse: 200 km sono 2 passi, quindi consumano 12 L. 50 km sono mezzo passo, quindi consumano 3 L. Somma i pezzi: $12 + 3 = 15$ L.

::: example ex:dnl-pencils (Matite in una scatola)
Una scatola di 4 matite costa 10. Quanto costano 6 matite? Quanto costano 14 matite?

Se vai all'unità, il prezzo di 1 matita è $10 \div 4$, che non è un numero intero. Allora fermati a 2: dimezza la coppia, e hai 2 matite per 5. Sei matite sono 4 matite e 2 matite, quindi costano $10 + 5 = 15$. Quattordici matite sono 7 passi di 2 matite, quindi costano $7 \times 5 = 35$. Verifica con un altro percorso: 14 matite sono $3 \times 4 + 2$ matite, quindi costano $3 \times 10 + 5 = 35$.
:::

::: example ex:dnl-flour (Farina per il pane)
Un panettiere usa 750 g di farina per 2 pagnotte. Quanta farina usa per 5 pagnotte? Quante pagnotte può fare con 6 kg di farina?

Disegna le pagnotte sulla retta superiore e i grammi sulla retta inferiore, e segna 2 su 750. Dimezza, e hai 1 pagnotta su 375 g. Poi 5 pagnotte sono 2 pagnotte, 2 pagnotte e 1 pagnotta, quindi usano $750 + 750 + 375 = 1875$ g. Per la seconda domanda, scrivi 6 kg come 6000 g, così entrambi i valori sulla retta inferiore hanno la stessa unità. Conta i passi di 750 g in 6000 g: $6000 \div 750 = 8$ passi. Ogni passo è 2 pagnotte sulla retta superiore, quindi 6 kg danno $8 \times 2 = 16$ pagnotte.
:::

La seconda domanda dell'@ex:dnl-flour va dalla retta inferiore alla retta superiore. Una doppia retta dei numeri funziona in entrambe le direzioni. Puoi partire da un valore di una qualsiasi delle due rette.

::: pitfall pit:dnl-add-same (Non sommare lo stesso numero a entrambe le rette)
Il rubinetto dà 12 L in 8 minuti. Leo dice: «10 minuti sono 2 minuti in più di 8, quindi il rubinetto dà $12 + 2 = 14$ L.» È sbagliato. A un passo di 2 min sulla retta superiore non corrisponde un passo di 2 L su quella inferiore. Corrisponde un passo di $2 \times 1.5 = 3$ L, quindi il rubinetto dà $12 + 3 = 15$ L in 10 minuti. Le due rette hanno scale diverse. Quello che resta uguale nelle due rette è il fattore, non la quantità che si aggiunge.
:::

::: check chk:dnl-finding
1. Una stampante stampa 45 pagine in 3 minuti. Usa una doppia retta dei numeri per trovare le pagine in 1 minuto, in 4 minuti e in 7 minuti.
2. 8 m di corda hanno una massa di 2 kg. Trova la massa di 12 m di corda sommando i pezzi.
3. Una pianta cresce 6 cm in 4 settimane a ritmo costante. Leo dice che in 6 settimane cresce 8 cm. Trova la lunghezza giusta e di' che cosa ha sbagliato.
:::
