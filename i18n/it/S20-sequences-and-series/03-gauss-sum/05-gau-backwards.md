---
title: "Dalla somma al numero di termini"
source: content/S20-sequences-and-series/03-gauss-sum/05-gau-backwards.md
source_hash: "62bf8cca"
translator: agent
reviewed_by: ""
---

Finora conoscevamo il numero di termini e trovavamo la somma. Spesso la domanda va al contrario. Quanti termini di $1 + 2 + 3 + \dots$ servono per superare 1000? Quante persone c'erano, se ci sono state 66 strette di mano? La somma di una progressione aritmetica è un'espressione di secondo grado in $n$, quindi queste domande portano a un'[[quadratic-equation|equazione di secondo grado]] in $n$.

## Trovare il numero di termini

::: example ex:gau-reach (Superare 1000)
Quanti termini di $1 + 2 + 3 + \dots$ dobbiamo sommare per raggiungere almeno 1000?

Serve $\frac{n(n + 1)}{2} \ge 1000$, quindi $n^2 + n - 2000 \ge 0$. L'equazione $n^2 + n - 2000 = 0$ ha la soluzione positiva
$$ n = \frac{-1 + \sqrt{1 + 8000}}{2} = \frac{-1 + \sqrt{8001}}{2} \approx 44.2, $$
per la [[quadratic-formula|formula risolutiva]]. Le somme crescono con $n$, quindi il primo numero intero dopo la soluzione è la risposta: $n = 45$. Verifica: $T_{44} = 990$ è troppo piccolo e $T_{45} = 1035$ è abbastanza grande.
:::

::: example ex:gau-exact (Una somma di valore noto)
Quanti termini di $3 + 7 + 11 + \dots$ danno 820?

Qui $a_1 = 3$ e $d = 4$, quindi per il @thm:gau-sum
$$ S_n = \frac{n\left(6 + 4(n - 1)\right)}{2} = n(2n + 1). $$
Risolviamo $2n^2 + n - 820 = 0$. Il discriminante è $1 + 8 \cdot 820 = 6561 = 81^2$, quindi $n = \frac{-1 \pm 81}{4}$, cioè 20 oppure $-20.5$. Il numero di termini è un numero intero maggiore o uguale a 1, quindi $n = 20$. Verifica: $a_{20} = 3 + 19 \cdot 4 = 79$ e $\frac{20(3 + 79)}{2} = 820$.
:::

::: pitfall pit:gau-roots (Non ogni soluzione è una risposta)
Una soluzione dell'equazione risponde alla domanda solo se è un numero intero $n \ge 1$ e solo se i termini hanno senso. Se $1 + 2 + \dots + n = 100$, allora $n^2 + n - 200 = 0$. Il suo discriminante 801 non è un quadrato, quindi nessun numero intero $n$ dà la somma 100. Le somme passano da $T_{13} = 91$ a $T_{14} = 105$.
:::

::: example ex:gau-logs (Una catasta di legna)
Kenji impila 200 ceppi di legna. La fila in fondo ne ha 20, e ogni fila ne ha uno in meno rispetto a quella sotto, come nella @fig:gau-logs. Quante file ci sono?

Le file formano una progressione aritmetica con $a_1 = 20$ e $d = -1$, quindi
$$ S_n = \frac{n\left(40 - (n - 1)\right)}{2} = \frac{n(41 - n)}{2}. $$
Da $S_n = 200$ si ottiene $n^2 - 41n + 400 = 0$, quindi $(n - 16)(n - 25) = 0$. Entrambe le soluzioni sono numeri interi positivi. Ma una catasta di 25 file avrebbe $20 - 24 = -4$ ceppi nella fila in cima, e questo è impossibile. Quindi la catasta ha 16 file, e nella fila in cima ci sono $20 - 15 = 5$ ceppi.
:::

::: figure fig:gau-logs {fig=s20-gau-logs width=0.7}
Una catasta più piccola dello stesso tipo: 8 ceppi nella fila in fondo e uno in meno in ogni fila successiva. Le sue 4 file contengono $8 + 7 + 6 + 5 = \frac{4(8 + 5)}{2} = 26$ ceppi.
:::

## Strette di mano

Ogni persona in una stanza stringe la mano una volta a ogni altra persona. Quante strette di mano ci sono? La @fig:gau-handshakes (a) mostra 6 persone come punti su una circonferenza, e ogni stretta di mano come un segmento tra due punti.

::: figure fig:gau-handshakes {fig=s20-gau-handshakes width=0.9}
(a) Sei persone e le 15 strette di mano tra loro, con $5 + 4 + 3 + 2 + 1 = 15$. (b) I 6 lati e le 9 diagonali di un esagono. Le diagonali sono le strette di mano della parte (a), tolti i 6 lati.
:::

::: proposition prop:gau-handshakes (Strette di mano)
Se ogni persona tra $n$ stringe la mano una volta a ogni altra, ci sono $\frac{n(n - 1)}{2}$ strette di mano.
:::

::: proof
Mettiamo le persone in fila. La prima stringe la mano alle $n - 1$ persone dopo di lei. La seconda stringe la mano alle $n - 2$ persone dopo di lei, e così via. L'ultima non ha nessuno dopo di sé. Così si conta ogni stretta di mano una volta sola, per la persona che viene prima nella fila. Quindi in tutto sono $(n - 1) + (n - 2) + \dots + 1 + 0 = T_{n - 1} = \frac{(n - 1)n}{2}$.
:::

C'è una seconda dimostrazione. Ognuna delle $n$ persone stringe $n - 1$ mani, e questo dà $n(n - 1)$. Ma così si conta ogni stretta di mano due volte, una per ciascuna delle due persone che la fanno.

Se ci sono state 66 strette di mano, allora $n(n - 1) = 132$. L'equazione $n^2 - n - 132 = 0$ si scomponi come $(n - 12)(n + 11) = 0$, quindi le persone erano 12.

## Diagonali di un poligono

Una [[diagonal|diagonale]] di un [[polygon|poligono]] unisce due vertici che non sono vicini. Nella @fig:gau-handshakes (b) i segmenti tra i 6 vertici di un esagono sono le 15 strette di mano della parte (a). Sei di questi sono lati, quindi l'esagono ha $15 - 6 = 9$ diagonali. Allo stesso modo, un poligono con $n$ vertici ha
$$ \frac{n(n - 1)}{2} - n = \frac{n(n - 3)}{2} $$
diagonali. Quale poligono ha 35 diagonali? Da $n(n - 3) = 70$ si ottiene $n^2 - 3n - 70 = 0$, quindi $(n - 10)(n + 7) = 0$ e $n = 10$.

::: check chk:gau-backwards
1. Quanti termini di $1 + 2 + 3 + \dots$ dobbiamo sommare per raggiungere almeno 500?
2. Quanti termini di $5 + 7 + 9 + \dots$ danno 192?
3. A una festa ci sono state 45 strette di mano. Quante persone c'erano?
4. Esiste un poligono con 30 diagonali?
:::
