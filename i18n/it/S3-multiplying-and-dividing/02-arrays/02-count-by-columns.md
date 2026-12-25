---
title: Contare per colonne
source: content/S3-multiplying-and-dividing/02-arrays/02-count-by-columns.md
source_hash: "b7258388"
translator: agent
reviewed_by: ""
---

Uno schieramento ha delle righe, e ha anche delle colonne. Puoi contare lo stesso schieramento in due modi. La @fig:arr-count mostra le sedie dello spettacolo come gettoni, 3 righe di 5. In (a), Lan conta per righe: 5, 10, 15. In (b), Kim conta per colonne. Ogni colonna ha 3 sedie, e ci sono 5 colonne: 3, 6, 9, 12, 15.

::: figure fig:arr-count {fig=s3-arr-count width=1}
Uno schieramento, due modi di contare. (a) Per righe: 3 righe di 5. (b) Per colonne: 5 colonne di 3.
:::

Entrambe le ragazze trovano 15 sedie. Contano le stesse sedie, quindi devono trovare lo stesso numero. Lan scrive $3 \times 5 = 15$. Kim scrive $5 \times 3 = 15$.

::: proposition prop:arr-columns (Righe o colonne)
Uno schieramento con 3 righe di 5 ha anche 5 colonne di 3. Quindi $3 \times 5$ e $5 \times 3$ contano le stesse cose, e $3 \times 5 = 5 \times 3$.
:::

::: proof (Perché funziona)
Ogni sedia si trova in una riga e in una colonna. Quando conti per righe, conti ogni sedia una volta. Quando conti per colonne, conti ogni sedia una volta. Quindi entrambi i conti danno il numero delle sedie.
:::

Il Capitolo 4 mostra che questo vale per ogni moltiplicazione. Per ora, usalo per scegliere il conto più facile. Per 4 righe di 10, conta per righe, di dieci in dieci: 10, 20, 30, 40. È più veloce di 10 colonne di 4.

::: example ex:arr-muffins (Una teglia per muffin)
Una teglia per muffin ha 2 righe di 6 posti. Conta di sei in sei, 2 passi: 6, 12. Oppure conta le colonne: ci sono 6 colonne di 2, quindi conta di due in due: 2, 4, 6, 8, 10, 12. Tutti e due i modi danno 12 posti.
:::

::: pitfall pit:arr-corner-twice (Conta ogni elemento una volta)
Ben conta i punti della prima riga di uno schieramento di 3 righe di 4, e poi i punti della prima colonna: $4 + 3 = 7$. Ma il punto nell'angolo è stato contato due volte, e molti altri punti nemmeno una. Conta tutte le righe, oppure tutte le colonne.
:::

::: check chk:arr-columns
1. Uno schieramento ha 4 righe di 2. Quante colonne ci sono? Quante in ogni colonna?
2. Scrivi due moltiplicazioni per uno schieramento di 2 righe di 10. Quanti sono in tutto?
3. Qual è il conto più veloce per 5 righe di 2: per righe o per colonne?
:::
