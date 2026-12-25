---
title: Distanze e figure
source: content/S10-integers-and-rational-numbers/11-coordinate-plane/04-distances-and-shapes.md
source_hash: "c34e382f"
translator: agent
reviewed_by: ""
---

Sulla mappa della città, il parco si trova in $(-3, 2)$ e la scuola in $(3, 2)$. Tutti e due sono 2 segnali a nord del municipio, sulla stessa strada che va da est a ovest. Quanto è lungo il percorso a piedi dal parco alla scuola lungo quella strada? Il parco sta 3 segnali a ovest della strada che va da nord a sud, e la scuola 3 segnali a est. Quindi il percorso è di $3 + 3 = 6$ segnali, cioè 600 metri. Il Capitolo 4 ha dato una regola per questa distanza su una retta dei numeri: la [[distance-between-numbers|distanza tra due numeri]] $a$ e $c$ è $|a - c|$. La stessa regola vale nel piano, lungo una retta orizzontale o verticale.

::: proposition prop:quad-distance (Distanza lungo una linea della griglia)
1. Due punti $(a, b)$ e $(c, b)$ con la stessa seconda coordinata stanno su una retta orizzontale. La distanza tra loro è $|a - c|$.
2. Due punti $(a, b)$ e $(a, d)$ con la stessa prima coordinata stanno su una retta verticale. La distanza tra loro è $|b - d|$.
:::

::: proof
La retta orizzontale per i due punti sta all'altezza $b$. Spostiamola verso il basso di $b$ unità, o verso l'alto se $b$ è negativo, finché cade sull'asse $x$. I due punti diventano i numeri $a$ e $c$ sull'asse $x$, e la distanza tra loro non cambia. Sull'asse $x$, che è una retta dei numeri, la distanza tra $a$ e $c$ è $|a - c|$ per il Capitolo 4. La retta verticale si sposta nello stesso modo sull'asse $y$. I punti diventano $b$ e $d$, quindi la distanza è $|b - d|$.
:::

L'ordine dei due punti non conta, perché $|a - c| = |c - a|$. Il valore assoluto rende la distanza positiva, anche quando il primo punto è a destra del secondo.

::: example ex:quad-distance (Distanze lungo le linee della griglia)
1. Da $(-3, 2)$ a $(3, 2)$: le seconde coordinate sono uguali, quindi la distanza è $|-3 - 3| = |-6| = 6$.
2. Da $(4, -5)$ a $(4, 1)$: le prime coordinate sono uguali, quindi la distanza è $|-5 - 1| = |-6| = 6$.
3. Da $(-7, 0)$ a $(-2, 0)$: la distanza è $|-7 - (-2)| = |-5| = 5$.
4. Da $(1.5, -2)$ a $(1.5, -4.5)$: la distanza è $|-2 - (-4.5)| = |2.5| = 2.5$.
:::

::: example ex:quad-distance-non (Un controesempio)
Ben calcola la distanza da $(-3, 2)$ a $(3, 2)$ come $3 - 3 = 0$. Ha dimenticato il segno meno di $-3$. Una distanza di 0 vorrebbe dire che i due punti sono lo stesso punto, invece stanno da parti opposte dell'asse $y$. La differenza delle prime coordinate è $-3 - 3 = -6$, e la distanza è il suo valore assoluto, 6.
:::

La regola vale solo per due punti su una stessa retta orizzontale o su una stessa retta verticale. I punti $(0, 0)$ e $(3, 4)$ non stanno né sull'una né sull'altra, e la loro distanza non è $|0 - 3|$ né $|0 - 4|$. La loro distanza è 5, ma la regola per calcolarla arriva in S12, con il teorema di Pitagora.

## Rettangoli nel piano

Un rettangolo con i lati lungo le linee della griglia ha i vertici in quattro punti come $(-3, -2)$, $(4, -2)$, $(4, 1)$ e $(-3, 1)$. La @fig:quad-rectangle lo mostra. I suoi lati passano da un quadrante a un altro, ma la regola della distanza dà comunque tutte le lunghezze.

::: figure fig:quad-rectangle {fig=s10-quad-rectangle width=0.7}
Il rettangolo con vertici $(-3, -2)$, $(4, -2)$, $(4, 1)$ e $(-3, 1)$. Il lato inferiore ha lunghezza $|-3 - 4| = 7$ e il lato destro ha lunghezza $|-2 - 1| = 3$.
:::

::: example ex:quad-method-rectangle (Area e perimetro passo per passo)
Calcola l'area e il perimetro del rettangolo con vertici $(-3, -2)$, $(4, -2)$, $(4, 1)$ e $(-3, 1)$.

Passo 1. Prendi il lato inferiore, da $(-3, -2)$ a $(4, -2)$. Le seconde coordinate sono uguali, quindi il lato è orizzontale. La sua lunghezza è $|-3 - 4| = 7$ unità.

Passo 2. Prendi il lato destro, da $(4, -2)$ a $(4, 1)$. Le prime coordinate sono uguali, quindi il lato è verticale. La sua lunghezza è $|-2 - 1| = 3$ unità.

Passo 3. L'area è $7 \times 3 = 21$ unità quadrate. Controlla contando: il rettangolo copre 7 colonne e 3 righe di quadratini.

Passo 4. Il perimetro è $2 \times (7 + 3) = 20$ unità.
:::

## Grafici sotto zero

Il piano mostra anche come cambia una misura. Una stazione meteorologica misura la temperatura ogni 3 ore in una giornata d'inverno. All'ora 0, cioè a mezzanotte, ci sono $-4$ °C. All'ora 3 ci sono $-6$ °C, all'ora 6 $-5$ °C e all'ora 9 $-1$ °C. All'ora 12 ci sono 3 °C, all'ora 15 4 °C, all'ora 18 1 °C e all'ora 21 $-2$ °C. Ogni misura dà un punto: il tempo in orizzontale, la temperatura in verticale. Quindi il primo punto è $(0, -4)$ e il secondo è $(3, -6)$. La @fig:quad-temperature mostra gli otto punti, uniti da segmenti.

::: figure fig:quad-temperature {fig=s10-quad-temperature width=0.85}
La temperatura in una giornata d'inverno, misurata ogni 3 ore. Il tempo in ore è in orizzontale e la temperatura in °C è in verticale. I punti sotto l'asse del tempo sono gli istanti in cui la temperatura era sotto 0.
:::

Il grafico usa solo il quadrante I, il quadrante IV e gli assi, perché il tempo non è mai negativo. Il punto più basso, $(3, -6)$, indica la misura più fredda. Tra l'ora 9 e l'ora 12 la linea attraversa l'asse del tempo: la temperatura passa da sotto 0 a sopra 0. L'aumento dall'ora 3 all'ora 15 è $4 - (-6) = 10$ gradi.

::: pitfall pit:quad-scale (Leggere la scala di ciascun asse)
Nel grafico della temperatura, un'unità in orizzontale vale 3 ore, ma un'unità in verticale vale 1 grado. I due assi di un grafico possono avere scale diverse. Leggi sempre i numeri sugli assi prima di leggere un punto. Nel piano delle prime tre sezioni entrambi gli assi hanno la stessa unità, così le distanze in orizzontale e in verticale si possono confrontare.
:::

::: check chk:quad-distances-and-shapes
1. Calcola la distanza da $(-6, 3)$ a $(2, 3)$ e da $(-1, -8)$ a $(-1, -2)$.
2. Un rettangolo ha vertici $(-2, -1)$, $(3, -1)$, $(3, 4)$ e $(-2, 4)$. Calcola la sua area e il suo perimetro.
3. Nel grafico della temperatura, a quali ore misurate la temperatura era sotto 0?
4. La regola di questa sezione può dare la distanza da $(1, 1)$ a $(2, 3)$? Spiega perché.
:::
