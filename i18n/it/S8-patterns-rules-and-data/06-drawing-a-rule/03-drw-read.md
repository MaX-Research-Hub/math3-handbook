---
title: Leggi il grafico di una regola
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/03-drw-read.md
source_hash: "c797a99f"
translator: agent
reviewed_by: ""
---

Il taxi di Lan del Capitolo 4 costa 3 alla partenza e 2 per ogni chilometro. La sua regola è $2k + 3$. Lan segna i prezzi da 0 a 8 km e disegna la linea che passa per i punti. La @fig:drw-read mostra il suo grafico. Un disegno così è il grafico della regola.

::: figure fig:drw-read {fig=s8-drw-read width=0.9}
Il grafico deli prezzi del taxi, $2k + 3$. In avanti (linea guida continua): 6 km costano 15. All'indietro (linea guida tratteggiata): un prezzo di 11 corrisponde a una corsa di 4 km.
:::

Per leggere il grafico in avanti, parti dall'entrata sulla linea orizzontale. Sali dritto fino alla linea della regola, poi va' dritto di lato fino alla linea verticale. Lì leggi l'uscita. Per 6 km, il prezzo è 15. Controlla con la regola: $2 \times 6 + 3 = 15$.

Per leggere il grafico all'indietro, parti dall'uscita sulla linea verticale. Va' dritto di lato fino alla linea della regola, poi scendi dritto. Un prezzo di 11 dà 4 km. È la macchina al contrario del Capitolo 4, fatta con un disegno.

::: example ex:drw-read-half (Tra i punti)
I taxi misurano la distanza in decimi di chilometro. Una corsa di 2.5 km è a metà tra 2 e 3 km sul grafico, e il suo prezzo è a metà tra 7 e 9: 8. Controlla: $2 \times 2.5 + 3 = 8$.
:::

::: example ex:drw-read-far (Oltre la tabella)
La linea del grafico può continuare oltre l'ultimo punto. Lan appoggia il righello sui punti e prolunga la linea. A 10 km legge 23. La regola conferma: $2 \times 10 + 3 = 23$.
:::

::: pitfall pit:drw-read-scale (Leggi la scala)
La linea verticale ha un passo di 2. Ben conta i quadretti e dice che 6 km costano 7.5, perché il punto è alto 7.5 quadretti. Leggi il numero sulla scala, non il numero di quadretti.
:::

::: check chk:drw-read
1. Usa la @fig:drw-read per trovare il prezzo per 3 km e per 7 km. Controlla con la regola.
2. Quale corsa costa 13?
3. Perché la linea deli prezzi del taxi non parte dall'origine?
:::
