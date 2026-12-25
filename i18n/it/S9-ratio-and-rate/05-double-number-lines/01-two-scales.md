---
title: Due scale in un disegno
source: content/S9-ratio-and-rate/05-double-number-lines/01-two-scales.md
source_hash: "23a11c5d"
translator: agent
reviewed_by: ""
---

Una ciclista pedala a passo costante. Percorre 10 km ogni 2 ore. Una tabella dei rapporti elenca le coppie: 2 h e 10 km, 4 h e 20 km, 6 h e 30 km. Una doppia retta dei numeri mostra le stesse coppie come tacche su due rette, una sotto l'altra.

## Due rette con 0 sotto 0

::: definition def:dnl-double-number-line (Doppia retta dei numeri) {lean="none: the name of a picture; the proposition of this section states the fact about the numbers"}
Una **doppia retta dei numeri** è un disegno di due quantità in un rapporto. Ha due rette dei numeri parallele, una per ogni quantità, con lo 0 della retta superiore esattamente sopra lo 0 della retta inferiore. Ogni tacca sulla retta superiore sta esattamente sopra la tacca del valore corrispondente sulla retta inferiore. Ogni retta ha la sua scala, e su ogni retta le distanze delle tacche dallo 0 sono proporzionali ai valori.
:::

L'ultima frase è la regola che fa funzionare il disegno. Sulla retta superiore della ciclista, 4 h sta a una distanza da 0 doppia di quella di 2 h. Quindi sulla retta inferiore 20 km deve stare a una distanza da 0 doppia di quella di 10 km. Il pannello (a) della @fig:dnl-uneven rispetta questa regola. Il pannello (b) la viola.

::: figure fig:dnl-uneven {fig=s9-dnl-uneven width=1}
(a) Una doppia retta dei numeri per 10 km ogni 2 ore. Ogni passo di 2 h sulla retta superiore sta sopra un passo di 10 km sulla retta inferiore, e 4 h stanno sopra 20 km. (b) Gli stessi numeri disegnati male. Lo 0 dei chilometri non è sotto lo 0 delle ore, e i passi non sono uguali, quindi il disegno non mostra nessun rapporto.
:::

Nel pannello (b) il numero 10 si trova un po' a destra di 2, e il numero 20 si trova a sinistra di 4. Niente nel disegno dice che 4 ore corrispondono a 20 km. Chi scende in verticale da 4 h trova un numero tra 20 e 30, che è sbagliato. Una doppia retta dei numeri va disegnata con cura, altrimenti dà risposte sbagliate.

## Come disegnarne una

La @fig:dnl-build mostra i tre passi per una situazione: 6 m di stoffa costano 9.

::: figure fig:dnl-build {fig=s9-dnl-build width=1}
Tre passi per disegnare una doppia retta dei numeri per 6 m di stoffa che costano 9. (1) Disegna due rette e metti 0 sotto 0. (2) Segna la coppia che conosci: 6 m sopra 9. (3) Dividi il tratto da 0 a 6 m in passi uguali, e dividi il tratto da 0 a 9 negli stessi punti.
:::

1. Disegna due rette della stessa lunghezza, una sotto l'altra. Scrivi il nome di ogni quantità alla sua estremità sinistra. Metti 0 all'estremità sinistra di entrambe le rette.
2. Segna la coppia che conosci. Qui 6 m corrispondono a un prezzo di 9, quindi metti 6 sulla retta superiore e 9 sulla retta inferiore, nello stesso punto.
3. Dividi il tratto da 0 alla coppia nota in passi uguali. Ogni tacca che fai è su entrambe le rette. Nella @fig:dnl-build ci sono 3 passi uguali, quindi ogni passo è $6 \div 3 = 2$ m sulla retta superiore e $9 \div 3 = 3$ sulla retta inferiore.

Dopo il passo 3 puoi leggere nuove coppie: 2 m costano 3 e 4 m costano 6. Abbiamo scelto 3 passi perché 6 e 9 sono entrambi multipli di 3. Con 2 passi uguali, il prezzo sotto 3 m è la metà di 9, che non è un numero intero. Quindi qui 3 passi vanno meglio.

::: example ex:dnl-juice (Succo d'arancia)
Dieci arance danno 750 mL di succo. Disegna una doppia retta dei numeri e trova il succo di 2, 4 e 6 arance.

Metti 0 sotto 0. Segna 10 arance sopra 750 mL. Dividi il tratto in 5 passi uguali, perché 10 arance sono 5 passi di 2 arance. Un passo sulla retta inferiore è $750 \div 5 = 150$ mL. Quindi 2 arance danno 150 mL, 4 arance danno 300 mL e 6 arance danno 450 mL. Verifica: $6 \times 75 = 450$, e $10 \times 75 = 750$, quindi ogni arancia dà 75 mL in entrambe le coppie.
:::

## Perché le coppie stanno nello stesso rapporto

La @fig:dnl-steps mostra il riso dell'inizio del capitolo su una doppia retta dei numeri più lunga. Il passo da 0 a 3 kg sulla retta superiore corrisponde al passo da 0 a 8 sulla retta inferiore.

::: figure fig:dnl-steps {fig=s9-dnl-steps width=1}
Passi uguali su entrambe le rette. Ogni passo di 3 kg sulla retta superiore sta sopra un passo di 8 sulla retta inferiore, quindi 6 kg stanno sopra 16 e 9 kg stanno sopra 24. Mezzo passo è 1.5 kg sopra 4.
:::

Ogni salto di 3 kg sulla retta superiore corrisponde a un salto di 8 sulla retta inferiore. Dopo 2 salti sei a 6 kg e 16. Dopo 3 salti sei a 9 kg e 24. Mezzo salto è 1.5 kg e 4. Ogni coppia che puoi leggere è formata da salti interi e mezzi salti, quindi ogni coppia è nel rapporto $3 : 8$.

::: proposition prop:dnl-same-ratio (Le coppie di una doppia retta dei numeri)
Su una doppia retta dei numeri, la coppia nota è $a$ sopra $b$, con $a$ e $b$ maggiori di 0. Allora ogni coppia $x$ sopra $y$ nel disegno è nello stesso rapporto $a : b$: $y = \tfrac{b}{a} \times x$.
:::

::: proof
Sulla retta superiore il tratto da 0 ad $a$ sia lungo $L$, così $a$ si trova alla posizione $L$. Le distanze delle tacche dallo 0 sono proporzionali ai valori, quindi il valore $x$ si trova alla posizione $\tfrac{x}{a} \times L$. Sulla retta inferiore il valore $b$ è alla stessa posizione $L$, quindi il valore $y$ si trova alla posizione $\tfrac{y}{b} \times L$. Una coppia è formata da due valori nella stessa posizione, quindi $\tfrac{x}{a} \times L = \tfrac{y}{b} \times L$. Dividiamo entrambi i membri per $L$ e otteniamo $\tfrac{x}{a} = \tfrac{y}{b}$. Poi moltiplichiamo entrambi i membri per $b$ e otteniamo $y = \tfrac{b}{a} \times x$. Il numero $\tfrac{x}{a}$ dice quante copie della coppia nota servono per arrivare a $x$, e lo stesso numero di copie di $b$ dà $y$.
:::

La dimostrazione usa entrambe le regole della definizione: 0 sotto 0, e distanze proporzionali ai valori. Se una regola non vale, come nel pannello (b) della @fig:dnl-uneven, la dimostrazione non vale e le coppie non stanno nello stesso rapporto.

Il numero $\tfrac{b}{a}$ è la quantità sulla retta inferiore per 1 unità sulla retta superiore. Per la ciclista della @fig:dnl-uneven è $\tfrac{10}{2} = 5$, quindi pedala 5 km ogni ora. Nel disegno è il valore sotto la tacca 1 della retta superiore.

::: pitfall pit:dnl-not-zero (Una doppia retta dei numeri inizia da 0 su entrambe le rette)
Mai disegna una doppia retta dei numeri per un taxi. Si pagano 5 alla partenza e poi 2 per ogni chilometro. Mai mette 0 km sopra 0 e 4 km sopra 13. Poi legge 8 km sopra 26. Ma una corsa di 8 km costa in realtà $5 + 8 \times 2 = 21$. Il disegno è sbagliato, perché 0 km non costano 0: appena si sale si pagano 5. Prezzo e distanza non stanno in un rapporto costante, quindi nessuna doppia retta dei numeri va bene. Prima di disegnarne una, chiediti: 0 della prima quantità corrisponde a 0 della seconda, e il doppio della prima corrisponde al doppio della seconda?
:::

::: check chk:dnl-two-scales
1. Una ricetta usa 4 tazze di latte ogni 6 uova. Disegna una doppia retta dei numeri con 0, 2 e 4 tazze sulla retta superiore. Quali numeri di uova stanno sotto le tacche?
2. Per un corridore a passo costante, Leo disegna 0 km sopra 0 min, 5 km sopra 20 min e 10 km sopra 30 min. Che cosa c'è di sbagliato?
3. Un rubinetto dà 18 L in 3 minuti. Usa una doppia retta dei numeri per trovare l'acqua in 1 minuto.
:::
