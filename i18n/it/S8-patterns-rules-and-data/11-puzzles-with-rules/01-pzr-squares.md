---
title: Quadrati con somme uguali
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/01-pzr-squares.md
source_hash: "f3d206f5"
translator: agent
reviewed_by: ""
---

Un quadrato ha 8 linee: 3 righe, 3 colonne e 2 diagonali. Kim vuole che la somma sia la stessa su tutte le 8 linee. Quanto deve essere questa somma?

::: proposition prop:pzr-fifteen (La somma di ogni linea)
Quando i numeri da 1 a 9 riempiono il quadrato e tutte le sue linee hanno la stessa somma, ogni linea dà 15 e il numero al centro è 5.
:::

::: proof
Le 3 righe contengono tutti e 9 i numeri una volta ciascuna. Il loro totale è $1 + 2 + \dots + 9 = 45$. Quindi le 3 righe si dividono 45 in parti uguali, e ogni riga dà $45 \div 3 = 15$.

Ora guarda le 4 linee che passano per il centro: la riga centrale, la colonna centrale e le 2 diagonali. Insieme danno $4 \times 15 = 60$. Contengono ogni numero una volta, ma il numero centrale $m$ quattro volte, cioè tre volte in più. Quindi $45 + 3 \times m = 60$. Quindi $3 \times m = 15$ e $m = 5$.
:::

Con il 5 al centro, i due estremi di ogni linea che passa per il centro sommati danno $15 - 5 = 10$. Quindi le coppie sono 1 e 9, 2 e 8, 3 e 7, 4 e 6. La @fig:pzr-square mostra un quadrato risolto.

::: figure fig:pzr-square {fig=s8-pzr-square width=0.9}
(a) Un quadrato risolto: ciascuna delle 8 linee dà 15. (b) Le caselle dello stesso colore sono i due estremi di una linea che passa per il centro. Insieme danno 10.
:::

::: example ex:pzr-complete (Completa il quadrato)
Un quadrato ha 4 in alto a sinistra, 2 in alto a destra e 5 al centro. Completalo.

Nella riga in alto, in mezzo, ci vuole $15 - 4 - 2 = 9$. Ogni numero sul bordo e quello opposto rispetto al centro fanno 10. Quindi 6 va in basso a destra, 8 in basso a sinistra e 1 in basso al centro. Nella riga centrale vanno 3 e 7: la colonna a sinistra $4 + 3 + 8$ fa 15, quindi 3 va a sinistra. Viene il quadrato della @fig:pzr-square.
:::

::: pitfall pit:pzr-diagonal (Dimenticare le diagonali)
Il quadrato di Lan ha la somma 15 su ogni riga e ogni colonna. Ma una diagonale dà 12. Controlla tutte le 8 linee e non dimenticare le 2 diagonali.
:::

::: check chk:pzr-squares
1. Nel quadrato della @fig:pzr-square, aggiungi 10 a ogni numero. Qual è ora la somma di ogni linea?
2. I numeri da 2 a 10 riempiono un quadrato e tutte le linee hanno la stessa somma. Qual è questa somma? Qual è il numero centrale?
3. Il numero 1 può stare al centro di un quadrato con i numeri da 1 a 9? Spiega.
:::
