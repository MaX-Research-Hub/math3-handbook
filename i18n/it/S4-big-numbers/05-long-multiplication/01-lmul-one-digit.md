---
title: Un numero grande per un numero di una cifra
source: content/S4-big-numbers/05-long-multiplication/01-lmul-one-digit.md
source_hash: "dd4f5ebd"
translator: agent
reviewed_by: ""
---

In S3 hai trovato $4 \times 23$ con una griglia. Hai diviso 23 in 20 e 3, hai moltiplicato ogni parte per 4 e hai sommato le parti: $80 + 12 = 92$. Lo stesso metodo funziona anche con i numeri di tre e quattro cifre. Le parti sono più tante, ma ognuna è facile.

## Scomponi il numero

Un negozio mette 246 matite in ogni scatola. Quante matite ci sono in 3 scatole? Dobbiamo calcolare $3 \times 246$.

Il numero 246 è 2 centinaia, 4 decine e 6 unità, quindi $246 = 200 + 40 + 6$. Disegna una griglia con una parte per ogni posizione, come nella @fig:s4-lmul-grid-three (a). Poi moltiplica ogni parte per 3.

- 3 volte 2 centinaia sono 6 centinaia: $3 \times 200 = 600$.
- 3 volte 4 decine sono 12 decine: $3 \times 40 = 120$.
- 3 volte 6 unità sono 18 unità: $3 \times 6 = 18$.

Somma le parti: $600 + 120 + 18 = 738$. Quindi 3 scatole contengono 738 matite.

::: figure fig:s4-lmul-grid-three {fig=s4-lmul-grid-three width=1}
$3 \times 246$ in due modi. (a) La griglia ha una parte per ogni cifra di 246. Le parti contengono 600, 120 e 18. (b) Lo stesso prodotto in colonna. Le cifre piccole sono i riporti: decine e centinaia.
:::

## Gli stessi passaggi in colonna

In colonna facciamo gli stessi passaggi in forma breve e cominciamo dalle unità. Guarda la @fig:s4-lmul-grid-three (b).

1. *Unità.* $3 \times 6 = 18$. Sono 1 decina e 8 unità. Scrivi 8 nella colonna delle unità e riporta 1 decina: scrivi un 1 piccolo sopra la colonna delle decine.
2. *Decine.* $3 \times 4 = 12$ decine, e con la decina riportata fanno 13 decine. Sono 1 centinaio e 3 decine. Scrivi 3 nella colonna delle decine e riporta 1 centinaio.
3. *Centinaia.* $3 \times 2 = 6$ centinaia, e con il centinaio riportato fanno 7 centinaia. Scrivi 7.

La risposta è 738, la stessa della griglia. I riporti contengono gli stessi numeri della griglia: il 18 della griglia dà 8 unità e 1 decina, e il 120 dà 2 decine e 1 centinaio.

::: proposition prop:lmul-one-digit (Moltiplica ogni posizione)
Per moltiplicare un numero per un numero di una cifra, moltiplica ogni posizione del numero e somma le parti. In colonna, comincia dalle unità. In ogni colonna, moltiplica e poi aggiungi il riporto. Scrivi la cifra delle unità del risultato nella colonna e riporta il resto alla colonna successiva, a sinistra.
:::

::: proof (Perché funziona)
Un numero è la somma delle sue posizioni, come $246 = 200 + 40 + 6$. Nella griglia della @fig:s4-lmul-grid-three, 3 righe di 246 sono 3 righe di 200, 3 righe di 40 e 3 righe di 6. Quindi il prodotto è la somma delle tre parti. In colonna, una parte che nella sua posizione vale 10 o più è troppo grande per una sola cifra. Dieci di una posizione fanno 1 della posizione successiva, quindi le riportiamo a sinistra. Nessuna parte si perde e nessuna parte viene contata due volte.
:::

## Quattro cifre

I passaggi non cambiano quando il numero ha quattro cifre. C'è una posizione in più, le migliaia.

::: example ex:lmul-1475 (Tre riporti)
Calcola $6 \times 1475$. Guarda la @fig:s4-lmul-col-four (a).

- Unità: $6 \times 5 = 30$. Scrivi 0 e riporta 3 decine.
- Decine: $6 \times 7 = 42$, e $42 + 3 = 45$. Scrivi 5 e riporta 4 centinaia.
- Centinaia: $6 \times 4 = 24$, e $24 + 4 = 28$. Scrivi 8 e riporta 2 migliaia.
- Migliaia: $6 \times 1 = 6$, e $6 + 2 = 8$. Scrivi 8.

Quindi $6 \times 1475 = 8850$.
:::

::: figure fig:s4-lmul-col-four {fig=s4-lmul-col-four width=0.85}
Due prodotti in colonna. (a) $6 \times 1475 = 8850$, con tre riporti. (b) $4 \times 307 = 1228$. Le 0 decine di 307 danno 0 decine, quindi le decine sono solo le 2 del riporto.
:::

::: example ex:lmul-307 (Uno 0 nel numero in alto)
Calcola $4 \times 307$. Guarda la @fig:s4-lmul-col-four (b).

- Unità: $4 \times 7 = 28$. Scrivi 8 e riporta 2 decine.
- Decine: $4 \times 0 = 0$, e $0 + 2 = 2$. Scrivi 2. Non c'è niente da riportare.
- Centinaia: $4 \times 3 = 12$. Scrivi 12.

Quindi $4 \times 307 = 1228$. Controlla con le posizioni: $4 \times 300 = 1200$ e $4 \times 7 = 28$, e $1200 + 28 = 1228$.
:::

::: pitfall pit:lmul-lost-carry (Lo 0 non cancella il riporto)
Ben trova $4 \times 307 = 1208$. Nelle decine dice «4 volte 0 è 0» e scrive 0. Ma ha dimenticato le 2 decine riportate da $4 \times 7 = 28$. Prima moltiplica e poi aggiungi sempre il riporto: $0 + 2 = 2$. Un altro errore è aggiungere prima il riporto: $0 + 2 = 2$, poi $4 \times 2 = 8$. Il riporto viene da un prodotto già fatto, quindi si aggiunge dopo aver moltiplicato.
:::

::: check chk:lmul-one-digit
1. Calcola $5 \times 342$ con una griglia e in colonna.
2. Calcola $7 \times 1268$ in colonna. Scrivi i riporti.
3. Ben trova $4 \times 509 = 2006$. Trova il suo errore e trova la risposta giusta.
:::
