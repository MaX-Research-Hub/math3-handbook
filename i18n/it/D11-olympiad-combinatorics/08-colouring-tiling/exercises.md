---
title: Esercizi
source: content/D11-olympiad-combinatorics/08-colouring-tiling/exercises.md
source_hash: "8fe9f309"
translator: agent
reviewed_by: ""
---

::: exercise exr:tile-two-cells {level=1}
Quale di queste scacchiere può essere ricoperta con domino? (a) La scacchiera $8 \times 8$ privata delle caselle $(0, 0)$ e $(3, 4)$. (b) La scacchiera $8 \times 8$ privata delle caselle $(0, 0)$ e $(3, 5)$. (c) La scacchiera $7 \times 7$ privata della casella $(0, 1)$.
:::

::: exercise exr:tile-odd-tour {level=1}
(a) Una torre si muove su una scacchiera con un numero dispari di caselle, una casella alla volta in riga o in colonna. Dimostra che non può visitare ogni casella una volta sola e tornare al punto di partenza con un ultimo passo. (b) Dimostra che la scacchiera $5 \times 5$ non ha un giro chiuso del cavallo.
:::

::: exercise exr:tile-ten-by-ten {level=1}
(a) La scacchiera $10 \times 10$ può essere ricoperta con barre $1 \times 4$? (b) Può essere ricoperta con tetramini a T? (c) La scacchiera $10 \times 12$ può essere ricoperta con mattoni $2 \times 4$?
:::

::: exercise exr:tile-five-tetrominoes {level=1}
Prendi i cinque tetramini del @chk:tile-polyominoes, uno per tipo: la barra, il quadrato, la T, la L e la S. Insieme hanno 20 caselle. Dimostra che non possono ricoprire la scacchiera $4 \times 5$. Usa la colorazione a scacchiera.
:::

::: exercise exr:tile-tromino-four {level=1}
Usa la dimostrazione del @thm:tile-tromino per ricoprire la scacchiera $4 \times 4$ privata della casella $(1, 2)$ con tromini a L. Elenca le caselle di ogni tromino.
:::

::: exercise exr:tile-two-by-ten {level=1}
Calcola $T(2, n)$ per $n = 1, \dots, 10$. Quante delle tassellazioni della scacchiera $2 \times 10$ non usano alcun domino verticale? Quante ne usano esattamente due?
:::

::: exercise exr:tile-three-table {level=1}
Usa le ricorrenze della @prop:tile-three-by-n per trovare $f(n)$ e $g(n)$ per $n \le 10$. Verifica che $g(n) = 0$ per $n$ pari e $f(n) = 0$ per $n$ dispari, e spiega entrambi i fatti contando le caselle.
:::

::: exercise exr:tile-five-by-five {level=2}
Dimostra che la scacchiera $5 \times 5$ privata di una casella può essere ricoperta con domino esattamente quando la casella tolta è scura, cioè quando $x + y$ è pari. Usa un cammino attraverso tutte le caselle che percorre le righe alternando i due versi.
:::

::: exercise exr:tile-monomino-build {level=2}
Ricopri la scacchiera $8 \times 8$ con 21 barre $1 \times 3$ e una singola casella in $(2, 2)$, come promette l'@ex:tile-monomino. Parti dal blocco $5 \times 5$ delle caselle $(x, y)$ con $x, y \le 4$. Spiega perché anche le altre tre posizioni funzionano.
:::

::: exercise exr:tile-replace {level=2}
Un pavimento rettangolare è coperto con tessere di due tipi, quadrati $2 \times 2$ e barre $1 \times 4$, che possono essere orientate in due modi. Una tessera si rompe e l'unica tessera di riserva è dell'altro tipo. Dimostra che il pavimento non può essere ricoperto di nuovo con la tessera di riserva al posto di quella rotta. Considera le caselle $(x, y)$ con $x$ e $y$ entrambi pari.
:::

::: exercise exr:tile-l-tetromino {level=2}
Un tetramino a L è una barra di tre caselle con un'altra casella accanto a un estremo, ad angolo retto. Dimostra che se la scacchiera $m \times n$ può essere ricoperta con tetramini a L, allora $8$ divide $mn$. Colora le colonne, oppure le righe, alternando scuro e chiaro.
:::

::: exercise exr:tile-seven-monomino {level=2}
La scacchiera $7 \times 7$ è coperta con 16 barre $1 \times 3$ e una singola casella. (a) Usa il metodo dell'@ex:tile-monomino per dimostrare che la casella singola è una delle nove caselle $(x, y)$ con $x$ e $y$ in $\{0, 3, 6\}$. (b) Trova tassellazioni con la casella singola in $(0, 0)$ e in $(3, 3)$.
:::

::: exercise exr:tile-four-by-n {level=2 compute=true}
Usa il programma `examples/D11/tiling` per calcolare $T(4, n)$ per $n \le 10$. Verifica che $a_n = T(4, n)$ soddisfa $a_n = a_{n-1} + 5 a_{n-2} + a_{n-3} - a_{n-4}$ per $4 \le n \le 10$. Poi calcola $T(5, 10)$, $T(6, 6)$ e $T(8, 8)$, e confronta gli ultimi due con l'@eq:tile-kasteleyn.
:::

::: exercise exr:tile-three-closed {level=2}
Sia $t_k = T(3, 2k)$. Usa $t_k = 4 t_{k-1} - t_{k-2}$ con $t_0 = 1$ e $t_1 = 3$ per dimostrare che
$$ t_k = \frac{(3 + \sqrt3)(2 + \sqrt3)^k + (3 - \sqrt3)(2 - \sqrt3)^k}{6}. $$
Verifica la formula per $k = 2$, e spiega perché $t_k$ è l'intero più vicino a $(3 + \sqrt3)(2 + \sqrt3)^k / 6$.
:::

::: exercise exr:tile-kasteleyn-two {level=2}
Per $m = 2$ l'@eq:tile-kasteleyn diventa $T(2, n) = \prod_{k=1}^{\lceil n/2 \rceil} \left(1 + 4 \cos^2 \frac{\pi k}{n + 1}\right)$. Verificala per $n = 1, 2, 3, 4$ con un calcolo esatto. Per $n = 4$ usa $\cos \frac{\pi}{5} = \frac{1 + \sqrt5}{4}$ e $\cos \frac{2\pi}{5} = \frac{\sqrt5 - 1}{4}$.
:::

::: exercise exr:tile-gomory-general {level=3}
Sia $m \ge 2$ pari e $n \ge 2$. Dimostra che la scacchiera $m \times n$ ha un cammino chiuso attraverso tutte le caselle con passi tra caselle vicine. Deduci che la scacchiera privata di una casella scura e una chiara può essere ricoperta con domino.
:::

::: exercise exr:tile-tromino-five {level=3}
Dimostra che la scacchiera $5 \times 5$ privata della casella $(x, y)$ può essere ricoperta con tromini a L esattamente quando $x$ e $y$ sono entrambi pari. Per la necessità, considera le nove caselle con entrambe le coordinate pari. Per la sufficienza, usa le simmetrie della scacchiera per ridurre a tre caselle.
:::

::: exercise exr:tile-integer-side-complex {level=3}
Trova una seconda dimostrazione del @thm:tile-integer-side con il peso complesso $f(x, y) = e^{2\pi i (x + y)}$. Dimostra che l'integrale di $f$ su un rettangolo $[a, b] \times [c, d]$ è 0 esattamente quando $b - a$ oppure $d - c$ è un intero.
:::

::: exercise exr:tile-bars-box {level=3}
Una scatola di $a \times b \times c$ cubi unitari è riempita con barre di $1 \times 1 \times k$ cubi, nelle tre direzioni. Dimostra che $k$ divide $a$, $b$ oppure $c$. Usa il peso $\omega^{x + y + z}$ della @sec:tile-weights.
:::

::: exercise exr:tile-l-tetromino-sufficient {level=3}
Dimostra che per $m, n \ge 2$ la scacchiera $m \times n$ può essere ricoperta con tetramini a L esattamente quando $8$ divide $mn$. Usa l'@exr:tile-l-tetromino, le tassellazioni delle scacchiere $2 \times 4$ e $3 \times 8$, e il fatto che ogni intero $m \ge 2$ è una somma di 2 e 3.
:::

::: exercise exr:tile-hooks {level=4 source=imo2004}
Un gancio è una figura di sei caselle: una riga di tre caselle, un'altra casella sotto ciascun estremo della riga, e un'altra ancora sotto quella di sinistra delle ultime due. Rotazioni e riflessioni di un gancio sono ancora ganci. Trova tutte le scacchiere $m \times n$ che possono essere ricoperte con ganci. È il Problema 3 delle XLV Olimpiadi Internazionali di Matematica, tenutesi ad Atene nel 2004.
:::

## Approfondimento

- Una colorazione dimostra che una tassellazione non esiste, e una costruzione dimostra che esiste. Discuti con un amico quale delle due metà è stata più difficile nella @prop:tile-solitaire, nel @thm:tile-tromino e nell'@exr:tile-tromino-five, e perché.
- Insegna la scacchiera mutilata dell'@ex:tile-mutilated e poi il @thm:tile-gomory a un amico con una vera scacchiera e due monete. Lascia che il tuo amico metta le monete e disegnate insieme il cammino chiuso.
- Un piccolo progetto: estendi il programma `examples/D11/tiling` per contare le tassellazioni di una scacchiera con alcune caselle tolte. Trova il numero di tassellazioni con domino della scacchiera $8 \times 8$ privata di due caselle di colore opposto, per alcune scelte delle caselle. Poi confronta i conteggi con $T(8, 8)$.
