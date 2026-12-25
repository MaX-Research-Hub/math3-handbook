---
title: Più significa meno
source: content/S9-ratio-and-rate/11-inverse-proportion/01-more-means-less.md
source_hash: "75af57d4"
translator: agent
reviewed_by: ""
---

Mai sforna 12 biscotti e li divide in parti uguali tra le sue amiche. Se vengono 2 amiche, ognuna riceve 6 biscotti. Se vengono 3 amiche, ognuna ne riceve 4. Se vengono 6 amiche, ognuna ne riceve solo 2. La @fig:ivp-cookies mostra i quattro modi di dividere i 12 biscotti. In ogni schema una riga è la parte di un'amica.

::: figure fig:ivp-cookies {fig=s9-ivp-cookies width=1}
Dodici biscotti divisi in parti uguali. (a) 2 amiche ne ricevono 6 ciascuna. (b) 3 amiche ne ricevono 4 ciascuna. (c) 4 amiche ne ricevono 3 ciascuna. (d) 6 amiche ne ricevono 2 ciascuna. Il numero di righe per il numero di biscotti in una riga è sempre 12.
:::

Più amiche ci sono, più piccola è la parte di ciascuna. Ma le parti non diventano più piccole a caso. Il numero dei biscotti non cambia, quindi il numero delle amiche per la grandezza di una parte è sempre 12. È l'idea di tutto il capitolo.

## Due tipi di variazione

Nel Capitolo 9 hai incontrato la [[proportional-relationship|proporzionalità diretta]]. Lì, quando una grandezza si moltiplica per 2, anche l'altra si moltiplica per 2. Per i biscotti succede il contrario. Passa da 2 amiche a 4 amiche: il numero delle amiche si moltiplica per 2 e la parte passa da 6 a 3, quindi si divide per 2. Passa da 2 amiche a 6 amiche: il numero delle amiche si moltiplica per 3 e la parte passa da 6 a 2, quindi si divide per 3.

::: example ex:ivp-cookie-table (La tabella dei biscotti)
| Amiche | 1 | 2 | 3 | 4 | 6 | 12 |
| --- | --- | --- | --- | --- | --- | --- |
| Biscotti per ciascuna | 12 | 6 | 4 | 3 | 2 | 1 |
| Prodotto | 12 | 12 | 12 | 12 | 12 | 12 |

Leggi la tabella da sinistra a destra. I numeri della prima riga aumentano e quelli della seconda diminuiscono. L'ultima riga resta sempre uguale: è il numero dei biscotti che Mai ha sfornato.
:::

::: proposition prop:ivp-fair-share (Una divisione in parti uguali)
Una quantità $T$ viene divisa in parti uguali tra $n$ persone. Allora ogni persona riceve $T \div n$, e il numero delle persone moltiplicato per la grandezza di una parte è $T$, per ogni numero di persone.
:::

::: proof
Dividere in parti uguali significa fare $n$ parti uguali, una per ogni persona. Quindi ogni parte è $T \div n$. Rimetti insieme le $n$ parti: $n$ parti uguali di $T \div n$ formano di nuovo la quantità intera, quindi $n \times (T \div n) = T$. Il ragionamento non usa il valore di $n$, quindi vale per ogni numero di persone.
:::

## Più significa meno, ma non sempre in questo modo

In molte storie, quando una quantità cresce, l'altra diminuisce. Non tutte sono come quella dei biscotti. Eccone una che sembra uguale ma è diversa.

::: example ex:ivp-tank (Un controesempio: il serbatoio d'acqua)
Un serbatoio contiene 60 litri d'acqua. Da un rubinetto in basso escono 10 litri al minuto. Dopo 1 minuto restano 50 litri, dopo 2 minuti 40 litri, e dopo 6 minuti il serbatoio è vuoto. La @fig:ivp-tank mostra l'acqua che resta.

Quando il tempo aumenta, l'acqua che resta diminuisce. Ma moltiplica le due grandezze: dopo 1 minuto, $1 \times 50 = 50$; dopo 2 minuti, $2 \times 40 = 80$; dopo 3 minuti, $3 \times 30 = 90$. Il prodotto cambia. Qui l'acqua non viene divisa tra i minuti. Ogni minuto se ne va la stessa quantità, 10 litri, quindi l'acqua che resta diminuisce per sottrazione, non per divisione.
:::

::: figure fig:ivp-tank {fig=s9-ivp-tank width=0.85}
L'acqua che resta in un serbatoio da 60 L che perde 10 L ogni minuto. I punti stanno su una retta che scende e incontra tutti e due gli assi. Il tempo moltiplicato per l'acqua che resta non è lo stesso per tutti i punti.
:::

Quindi le parole «più significa meno» non bastano. Devi cercare che cosa resta uguale. Per i biscotti, il prodotto resta uguale. Per il serbatoio, resta uguale la somma tra l'acqua che resta e l'acqua uscita: è sempre 60 litri.

::: example ex:ivp-more-or-less (Più o meno?)
Per ogni storia, di' se quando la prima grandezza aumenta la seconda aumenta o diminuisce.

1. Il numero di pullman per una gita scolastica, e il numero di studenti in ogni pullman. Più pullman ci sono, meno studenti ci sono in ognuno.
2. La velocità di un'auto, e il tempo per un viaggio di 100 km. Più è alta la velocità, meno tempo serve.
3. Il numero di pagine che hai letto in un libro, e il numero di pagine che restano. Più pagine leggi, meno pagine restano.
4. Il numero di biglietti che compri, e il costo. Più biglietti compri, più alto è il costo.

Nelle storie 1 e 2 una quantità totale viene divisa. Nella storia 3 due parti formano un totale. Nella storia 4 le grandezze crescono insieme. Le verifiche della @sec:direct-or-inverse servono a distinguere queste storie.
:::

::: pitfall pit:ivp-not-every-less (Tempo doppio, metà acqua?)
Leo guarda il serbatoio della @fig:ivp-tank. Dice: «Dopo 3 minuti nel serbatoio ci sono 30 L. Con il tempo doppio l'acqua è la metà, quindi dopo 6 minuti ci sono 15 L.» Ma dopo 6 minuti il serbatoio è vuoto. La regola «una raddoppia, l'altra si dimezza» vale solo quando il prodotto è fisso. Prima di dimezzare, scopri che cosa resta uguale.
:::

::: check chk:ivp-more-less
1. Ventiquattro adesivi si dividono in parti uguali. Quanti ne riceve ogni persona, se le persone sono 3? E se sono 4? E se sono 8?
2. Una candela è lunga 20 cm e brucia 2 cm ogni ora. Fai una tabella della lunghezza che resta dopo 0, 1, 2 e 3 ore. La lunghezza moltiplicata per il tempo è la stessa ogni volta?
3. Una classe di 30 studenti lavora in gruppi uguali. Fai una tabella con il numero di gruppi e il numero di studenti per gruppo, con gruppi da 2, 3, 5, 6 e 10. Che cosa resta uguale?
:::
