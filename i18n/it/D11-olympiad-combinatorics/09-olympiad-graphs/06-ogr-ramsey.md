---
title: Problemi di Ramsey alle Olimpiadi
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/06-ogr-ramsey.md
source_hash: "7c82a611"
translator: agent
reviewed_by: ""
---

D1 ha risolto il problema della festa: ogni colorazione degli archi di $K_6$ con due colori ha un triangolo [[monochromatic|monocromatico]] (@thm:r33). Ha dimostrato inoltre che ogni colorazione degli archi di $K_{17}$ con tre colori ne ha uno (@prop:ram-r333). Questi sono enunciati sui [[ramsey-number|numeri di Ramsey]], $R(3, 3) = 6$ e $R(3, 3, 3) \le 17$. I problemi olimpici li travestono da lettere, amicizie o segmenti colorati, e poi chiedono un po' di più. Questa sezione risolve tre problemi di questo tipo.

## Diciassette scienziati

::: proposition prop:ogr-scientists (IMO 1964, Problema 4)
Diciassette persone si scrivono lettere a vicenda, ognuna a tutte le altre. Le lettere trattano solo tre argomenti, e due persone qualsiasi si scrivono sempre dello stesso argomento. Allora esistono tre persone che si scrivono a vicenda dello stesso argomento.
:::

::: proof
Considera le persone come vertici di $K_{17}$ e colora ogni arco con l'argomento delle due persone. Scegli una persona $v$. I 16 archi uscenti da $v$ hanno tre colori, e $16 = 3 \cdot 5 + 1$, quindi per il [[pigeonhole-principle|principio dei cassetti]] almeno 6 di essi hanno lo stesso colore, diciamo quello del primo argomento. Sia $A$ l'insieme di sei persone a cui $v$ scrive del primo argomento. Se due persone di $A$ si scrivono anch'esse del primo argomento, formano con $v$ un triangolo di quell'argomento. Altrimenti gli archi interni ad $A$ usano solo gli altri due argomenti, e per il @thm:r33 le sei persone di $A$ contengono un triangolo di un solo argomento.
:::

La @fig:ogr-scientists mostra i due passi. La dimostrazione è quella della @prop:ram-r333, raccontata nelle parole del problema. Diciassette è il numero minimo che funziona: Greenwood e Gleason [@greenwood1955] colorarono gli archi di $K_{16}$ con tre colori senza alcun triangolo monocromatico.

::: figure fig:ogr-scientists {fig=d11-ogr-scientists}
Primo riquadro: una persona $v$ e le altre 16. I colori degli archi sono gli argomenti, con 6, 5 e 5 archi, e i sei archi del primo argomento terminano nelle persone cerchiate. Secondo riquadro: le sei persone cerchiate. Gli archi tra loro usano gli altri due argomenti, e compare un triangolo di un solo argomento (spesso).
:::

## Quanti triangoli di un colore

Il problema della festa promette un triangolo monocromatico in $K_6$, e in realtà ce ne sono sempre due (@exr:ram-goodman). La stessa idea li conta per ogni $n$.

Colora gli archi di $K_n$ con due colori. In un vertice $v$, due archi di colori diversi formano un angolo misto. Un triangolo di un colore non ha angoli misti. Un triangolo con due colori ha esattamente due angoli misti: i suoi archi hanno colori $x, x, y$, e i due angoli in cui l'arco di colore $y$ incontra un arco di colore $x$ sono misti.

::: proposition prop:ogr-goodman (Goodman)
Ogni colorazione degli archi di $K_n$ con due colori ha almeno
$$ \binom{n}{3} - \frac{n}{2} \left\lfloor \frac{(n - 1)^2}{4} \right\rfloor $$ {#eq:ogr-goodman}
triangoli monocromatici.
:::

::: proof
Sia $T$ il numero di triangoli con due colori. Contiamo gli angoli misti in due modi. Contando per triangoli, ce ne sono esattamente $2T$. Contando per vertici, un vertice con $r$ archi del primo colore e $b = n - 1 - r$ del secondo ha $r b$ angoli misti. Per interi con $r + b = n - 1$, il prodotto $r b$ è massimo quando $r$ e $b$ differiscono al più di 1, quindi $r b \le \lfloor (n - 1)^2/4 \rfloor$. Quindi
$$ 2T \le n \left\lfloor \frac{(n - 1)^2}{4} \right\rfloor , $$
e il numero di triangoli monocromatici è $\binom{n}{3} - T$, almeno la stima nell'@eq:ogr-goodman.
:::

Per $n = 6$ la stima è $20 - 3 \cdot 6 = 2$, cioè l'@exr:ram-goodman. La colorazione nel secondo riquadro della @fig:ogr-scientists ha esattamente due triangoli monocromatici, quindi la stima è raggiunta. Per $n = 3, 4, \dots, 9$ la stima, arrotondata per eccesso all'intero, è $0, 0, 0, 2, 4, 8, 12$. Una ricerca su tutte le colorazioni conferma che questi sono i minimi effettivi. Goodman [@goodman1959] dimostrò che la stima arrotondata è il minimo esatto per ogni $n$. La stima è circa $\binom{n}{3}/4$, quindi circa un quarto di tutti i triangoli ha un colore, qualunque sia la colorazione. L'@exr:ogr-goodman-sharp costruisce colorazioni che la raggiungono per $n$ pari.

## Nove punti nello spazio

::: proposition prop:ogr-imo1992 (IMO 1992, Problema 3)
Sono dati nove punti nello spazio, a quattro a quattro non complanari. Ogni coppia di punti è unita da un segmento, e ogni segmento è colorato di rosso o di blu oppure lasciato non colorato. Il più piccolo $n$ tale che ogni colorazione di esattamente $n$ segmenti abbia un triangolo con tutti i lati di un colore è $n = 33$.
:::

La condizione sui piani serve solo a garantire che i 36 segmenti siano distinti, e il problema riguarda $K_9$. Ci sono due parti: 33 segmenti colorati danno sempre un triangolo così, 32 segmenti colorati non sempre.

::: proof
Siano esattamente 33 i segmenti colorati, quindi esattamente 3 quelli non colorati. Per ogni segmento non colorato, togli uno dei suoi estremi. Così togli al più 3 punti, quindi ne restano almeno 6, e ogni segmento tra loro è colorato. Per il @thm:r33 essi contengono un triangolo di un colore.

Per 32 segmenti, parti dalla colorazione di $K_5$ in cui i lati di un pentagono regolare sono rossi e le sue diagonali sono blu. Non ha alcun triangolo monocromatico, come si è visto in D1: ogni classe di colore è un ciclo di lunghezza 5. Ora dividi i nove punti in cinque gruppi, $\{1, 2\}$, $\{3, 4\}$, $\{5, 6\}$, $\{7, 8\}$ e $\{9\}$, e colloca i gruppi nei cinque vertici del pentagono, in questo ordine attorno ad esso. Lascia non colorati i 4 segmenti interni a un gruppo, e dai a ogni altro segmento il colore del lato del pentagono tra i due gruppi. Così sono colorati $36 - 4 = 32$ segmenti. Un triangolo con tutti e tre i lati colorati ha i vertici in tre gruppi diversi, quindi ha i colori di un triangolo del pentagono, che non sono tutti uguali.
:::

La @fig:ogr-nine-points mostra l'esempio.

::: figure fig:ogr-nine-points {fig=d11-ogr-nine-points}
Primo riquadro: un pentagono regolare i cui lati hanno un colore e le cui diagonali hanno l'altro. Non ha alcun triangolo di un colore. Secondo riquadro: nove punti in cinque gruppi nei vertici del pentagono. I segmenti grigi tratteggiati all'interno dei gruppi sono non colorati, e ogni altro segmento prende il colore del lato del pentagono tra i suoi gruppi. Dei 36 segmenti, 32 sono colorati, e nessun triangolo ha un solo colore.
:::

Il trucco dell'esempio è comune: espandi ogni vertice di una buona colorazione in un gruppo, e lascia liberi gli archi interni ai gruppi. Lo stesso trucco mostra che il numero 6 nel @thm:r33 non può essere abbassato, a partire dal pentagono stesso.

::: check chk:ogr-ramsey
1. Nella @prop:ogr-scientists, perché non basta prendere 16 persone? (Usa il risultato di Greenwood e Gleason.)
2. Calcola l'@eq:ogr-goodman per $n = 7$, e arrotondala per eccesso.
3. Nella @prop:ogr-imo1992, perché 34 segmenti colorati danno anch'essi un triangolo di un colore?
4. Nell'esempio con 32 segmenti, i punti 1, 3 e 5 appartengono a tre gruppi diversi. Quali sono i colori del triangolo 1, 3, 5?
:::
