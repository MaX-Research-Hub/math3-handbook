---
title: I quartili
source: content/S13-data-and-chance/04-range-quartiles/02-spr-quartiles.md
source_hash: "210152b2"
translator: agent
reviewed_by: ""
---

La mediana divide i dati in ordine in due metà. Se tagliamo ancora ogni metà nella sua mediana, otteniamo quattro parti con circa lo stesso numero di valori. I due nuovi tagli sono i quartili. Insieme alla mediana, mostrano dove si trovano il quarto inferiore, la metà centrale e il quarto superiore dei dati.

## Mediane delle metà

::: definition def:spr-quartiles (Quartile inferiore e superiore) {lean="none: the school rule for quartiles as the medians of the lower and upper halves of data in order, with the median left out of both halves when the number of values is odd"}
Metti in ordine gli $n$ valori. La metà inferiore è formata dai primi $\dfrac{n}{2}$ valori quando $n$ è pari, e dai primi $\dfrac{n - 1}{2}$ valori quando $n$ è dispari. La metà superiore è formata dagli ultimi valori, nello stesso numero. Quando $n$ è dispari, il valore centrale non appartiene a nessuna delle due metà. Il quartile inferiore è la mediana della metà inferiore, e il quartile superiore è la mediana della metà superiore. Insieme sono i **quartili** dei dati.
:::

La @fig:spr-quartiles mostra entrambi i casi. Con 11 valori, la mediana è il sesto valore, 10. La metà inferiore è 3, 5, 6, 8, 9, con mediana 6, e la metà superiore è 12, 13, 15, 18, 20, con mediana 15. Con 10 valori, le metà hanno 5 valori ciascuna, e i quartili sono 5 e 13.

::: figure fig:spr-quartiles {fig=s13-spr-quartiles width=1}
I quartili dei dati in ordine. (a) 11 valori: la mediana 10 è esclusa da entrambe le metà, e i quartili sono 6 e 15. (b) 10 valori: la mediana 9 si trova tra le due metà, e i quartili sono 5 e 13.
:::

Scriviamo il quartile inferiore come $Q_1$ e il quartile superiore come $Q_3$. La mediana è in mezzo, e a volte viene scritta $Q_2$. Questi nomi sono abbreviazioni di «primo quartile» e «terzo quartile».

::: proposition prop:spr-order (I cinque numeri sono in ordine)
Per dati qualsiasi, il valore minimo $\leq Q_1 \leq$ la mediana $\leq Q_3 \leq$ il valore massimo.
:::

::: proof
Ogni valore della metà inferiore è almeno il valore minimo dei dati. La mediana di numeri che sono tutti almeno $a$ è almeno $a$, perché è uno di essi o la media di due di essi. Quindi $Q_1$ è almeno il valore minimo. Ogni valore della metà inferiore si trova al centro o prima del centro dei dati, quindi è al massimo la mediana. Allo stesso modo, $Q_1$, che è la mediana di questi valori, è al massimo la mediana dei dati. Lo stesso ragionamento, applicato alla metà superiore, dà la mediana $\leq Q_3 \leq$ il valore massimo.
:::

::: example ex:spr-homework (I quartili dei tempi di studio)
Dodici alunni scrivono i minuti di studio fatti la sera prima: 31, 25, 44, 20, 35, 28, 40, 22, 33, 27, 37, 30. Trova i quartili.

Passo 1. Metti in ordine i valori: 20, 22, 25, 27, 28, 30, 31, 33, 35, 37, 40, 44.

Passo 2. Ci sono 12 valori, quindi la mediana è la media del sesto e del settimo: $(30 + 31) \div 2 = 30.5$.

Passo 3. La metà inferiore è 20, 22, 25, 27, 28, 30. La sua mediana è $(25 + 27) \div 2 = 26$, quindi $Q_1 = 26$.

Passo 4. La metà superiore è 31, 33, 35, 37, 40, 44. La sua mediana è $(35 + 37) \div 2 = 36$, quindi $Q_3 = 36$.
:::

Circa un quarto degli alunni ha studiato meno di 26 minuti, e circa un quarto ha studiato più di 36 minuti. La metà centrale ha studiato da 26 a 36 minuti.

Le calcolatrici, i fogli di calcolo e altri libri usano regole leggermente diverse per i quartili. Per esempio, alcuni includono la mediana in entrambe le metà quando $n$ è dispari. Con dati piccoli, le risposte possono differire un po'. Con dati grandi sono vicine. In questo libro usiamo sempre la regola della definizione.

::: example ex:spr-not-quarter-points (Un controesempio: dividere in quattro il campo di variazione)
Ben divide in quattro parti uguali il tratto da 20 a 44 dei tempi di studio, nei punti 26, 32 e 38. Chiama 26 e 38 i quartili. Ma i quartili contano i valori: un quarto dei dati si trova sotto $Q_1$. I punti di Ben misurano lunghezze sulla retta dei numeri. Qui il vero quartile superiore è 36, non 38, e la mediana è 30.5, non 32.
:::

::: pitfall pit:spr-median-in-half (La mediana dentro una metà)
Con 11 valori, Sam inserisce la mediana 10 in entrambe le metà della @fig:spr-quartiles (a). La sua metà inferiore è 3, 5, 6, 8, 9, 10, con mediana 7, quindi ottiene $Q_1 = 7$. In questo libro il valore centrale di una lista dispari non appartiene a nessuna delle due metà, e $Q_1 = 6$.
:::

::: check chk:spr-quartiles
1. Trova la mediana e i quartili di 4, 7, 8, 10, 12, 15, 16, 19.
2. Trova la mediana e i quartili di 2, 3, 3, 5, 6, 8, 9, 11, 14.
3. Il quartile inferiore può essere uguale alla mediana? Fai un esempio.
4. Circa quale frazione dei dati si trova tra i due quartili?
:::
