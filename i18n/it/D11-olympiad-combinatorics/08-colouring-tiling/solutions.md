---
title: Soluzioni
source: content/D11-olympiad-combinatorics/08-colouring-tiling/solutions.md
source_hash: "fab670bb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tile-chessboard
1. La casella $(0, 0)$ è scura e la casella $(0, 7)$ è chiara, quindi per il @thm:tile-gomory la prima scacchiera può essere ricoperta. La casella $(2, 6)$ è scura, come $(0, 0)$. La seconda scacchiera ha 30 caselle scure e 32 caselle chiare, quindi per la @prop:tile-balance non può essere ricoperta.
2. Il cammino è $c_0 = (0, 0)$, $c_1 = (1, 0)$, e così via fino a $c_7 = (7, 0)$, poi $c_8 = (7, 1)$ e $c_9 = (6, 1)$. Le caselle tolte sono $c_{13} = (2, 1)$ e $c_{38} = (5, 5)$, quindi $i = 13$ e $j = 38$. I due pezzi del cammino chiuso hanno rispettivamente $38 - 13 - 1 = 24$ e $64 - 24 - 2 = 38$ caselle, entrambi pari.
3. I colori si alternano lungo il cammino, quindi due caselle dello stesso colore hanno $j - i$ pari. Allora i pezzi hanno $j - i - 1$ e $64 - (j - i) - 1$ caselle, entrambi dispari, e un cammino con un numero dispari di caselle non si può dividere in domino.
:::

::: answer chk:tile-more-colours
1. La scacchiera $6 \times 10$: non con barre di 4, poiché 4 non divide né 6 né 10, ma con barre di 6, poiché 6 divide 6. La scacchiera $8 \times 9$: con barre di 4, poiché 4 divide 8, ma non con barre di 6. La scacchiera $10 \times 15$: con nessuna delle due.
2. L'angolo ha le caselle $(u, v)$ con $0 \le u \le 2$ e $0 \le v \le 1$. Il colore $r - 1 = 1$ è in $(1, 0)$ e $(0, 1)$, e il colore $t = 3$ è solo in $(2, 1)$.
3. No. Per il @cor:tile-bricks, 8 dovrebbe dividere 12 o 15, e non divide nessuno dei due.
:::

::: answer chk:tile-polyominoes
1. La barra, il quadrato, la L e la S coprono ciascuna 2 caselle scure. La T ne copre 3 oppure 1, a seconda della posizione.
2. La casella tolta $(3, 0)$ si trova nel quarto inferiore destro. Il tromino centrale copre le caselle centrali degli altri tre quarti: $(1, 1)$, $(1, 2)$ e $(2, 2)$.
3. La scacchiera $4 \times 6$ ha 24 caselle, e 8 non divide 24, quindi non soddisfa la condizione. La scacchiera $4 \times 8$ la soddisfa e può essere ricoperta: dividila in due scacchiere $4 \times 4$ e usa la @fig:tile-t-tetromino. La scacchiera $6 \times 8$ soddisfa la condizione, ma per il teorema di Walkup non può essere ricoperta, poiché 4 non divide 6.
:::

::: answer chk:tile-weights
1. Con $k = 4$ si ha $\omega = i$, e $i^6 = -1$. Il peso è $(-1 - 1)^2 / (i - 1)^2 = 4 / (-2i) = 2i$, che non è 0. Quindi la scacchiera $6 \times 6$ non può essere ricoperta con barre $1 \times 4$, come mostrato dalla @fig:tile-strips.
2. $G([0, 0.3]) = 0.3$ e $G([0, 0.8]) = 0.5 - 0.3 = 0.2$, quindi $D = 0.3 \cdot 0.2 = 0.06$. L'intervallo $[0.25, 1.25]$ ha lunghezza 1, quindi $G = 0$, e $D = 0$.
3. Spostare un rettangolo non ne cambia le lunghezze dei lati. Ogni tessera ha ancora un lato di lunghezza intera dopo lo spostamento, e il secondo paragrafo della dimostrazione dà $D = 0$ per essa.
:::

::: answer chk:tile-moves
1. Nel blocco $4 \times 4$ la somma $x + y$ assume i valori $0, 1, \dots, 6$ su rispettivamente $1, 2, 3, 4, 3, 2, 1$ caselle. Quindi $a_0 = 1 + 4 + 1 = 6$, $a_1 = 2 + 3 = 5$ e $a_2 = 3 + 2 = 5$. Qui $a_0 - a_1$ è dispari e $a_1 - a_2$ è pari. La posizione finale $1, 0, 0$ ha le stesse parità, quindi la colorazione non vieta un pezzo. Mostra che l'ultimo pezzo si trova su una casella di colore 0, e $(3, 3)$ ha questo colore.
2. Il salto da $(0, 0)$ a $(2, 0)$ toglie $(1, 0)$ e lascia $(2, 0)$, $(0, 1)$ e $(1, 1)$. Il salto da $(0, 1)$ a $(2, 1)$ toglie $(1, 1)$ e lascia $(2, 0)$ e $(2, 1)$. Il salto da $(2, 1)$ a $(2, -1)$ toglie $(2, 0)$ e lascia un pezzo in $(2, -1)$.
3. Un cavallo su una riga esterna finisce comunque su una riga interna. Ma ci sono $2n$ caselle esterne e $3n$ caselle interne, quindi i successori delle caselle esterne sono solo $2n$ delle $3n$ caselle interne. Alcune caselle interne hanno successori interni, e le caselle esterne e interne non devono necessariamente alternarsi.
:::

::: answer chk:tile-counting
1. $T(2, 7) = F_8 = 21$. Da $T(3, 4) = 11$ e $T(3, 6) = 41$ ottieni $T(3, 8) = 4 \cdot 41 - 11 = 153$.
2. Le caselle libere sono le righe 0 e 2, e non sono vicine. Quindi ciascuna di esse contiene la metà sinistra di un domino orizzontale, e l'unico profilo rimasto è $\{0, 2\}$.
3. Con $m = n = 2$ c'è un solo fattore, $4 \cos^2 \frac{\pi}{3} + 4 \cos^2 \frac{\pi}{3} = 1 + 1 = 2$. Infatti la scacchiera $2 \times 2$ ha due tassellazioni.
:::

## Esercizi

::: solution exr:tile-two-cells
(a) Sì. La casella $(0, 0)$ è scura e $(3, 4)$ è chiara, poiché $3 + 4$ è dispari, quindi si applica il @thm:tile-gomory. (b) No. Entrambe le caselle sono scure, poiché $3 + 5$ è pari, quindi restano 30 caselle scure e 32 caselle chiare, e la @prop:tile-balance vieta una tassellazione. (c) No. La scacchiera $7 \times 7$ ha 25 caselle scure e 24 caselle chiare, e $(0, 1)$ è chiara. Quindi restano 25 caselle scure e 23 caselle chiare.
:::

::: solution exr:tile-odd-tour
(a) Ogni passo va a una casella vicina e cambia il colore. Una passeggiata chiusa che visita ciascuna delle $N$ caselle una volta ha $N$ passi, e dopo $N$ cambi di colore torna al colore di partenza. Quindi $N$ è pari. (b) Una mossa del cavallo cambia $x + y$ di 1 o di 3, quindi cambia anch'essa il colore. Lo stesso ragionamento mostra che un giro chiuso ha un numero pari di caselle, e $5 \times 5 = 25$ è dispari.
:::

::: solution exr:tile-ten-by-ten
(a) No, per il @thm:tile-bars, poiché 4 non divide 10. (b) No. Una tassellazione avrebbe $100 / 4 = 25$ tessere, un numero dispari, e la @prop:tile-t-tetromino richiede un numero pari. (c) Sì. Dividi le 10 righe in 5 strisce di 2 righe, e ogni striscia in 3 mattoni di 2 righe e 4 colonne.
:::

::: solution exr:tile-five-tetrominoes
La scacchiera $4 \times 5$ ha 10 caselle scure e 10 caselle chiare. La barra, il quadrato, la L e la S coprono ciascuna 2 caselle scure, e la T ne copre 3 oppure 1. Quindi le cinque tessere coprono $8 + 3 = 11$ oppure $8 + 1 = 9$ caselle scure, mai 10.
:::

::: solution exr:tile-two-by-ten
I valori sono $1, 2, 3, 5, 8, 13, 21, 34, 55, 89$. Una tassellazione senza domino verticali ha due domino orizzontali in ogni coppia di colonne $2j, 2j + 1$, ed esiste esattamente una tassellazione così. Una tassellazione con esattamente due domino verticali ha le altre 8 colonne in 4 blocchi di due domino orizzontali. È una successione di 6 blocchi, due dei quali domino verticali, quindi ce ne sono $\binom{6}{2} = 15$.
:::

::: solution exr:tile-tromino-four
La casella $(1, 2)$ si trova nel quarto superiore sinistro. Il tromino centrale copre le caselle centrali degli altri quarti: $(1, 1)$, $(2, 1)$ e $(2, 2)$. Ogni quarto meno una casella è allora un tromino. I cinque tromini sono $\{(1, 1), (2, 1), (2, 2)\}$, $\{(0, 0), (1, 0), (0, 1)\}$, $\{(2, 0), (3, 0), (3, 1)\}$, $\{(3, 2), (2, 3), (3, 3)\}$ e $\{(0, 2), (0, 3), (1, 3)\}$.
:::

::: solution exr:tile-three-table
Per $n = 0, 1, \dots, 10$ i valori di $f(n)$ sono $1, 0, 3, 0, 11, 0, 41, 0, 153, 0, 571$. Per $n = 1, \dots, 10$ i valori di $g(n)$ sono $1, 0, 4, 0, 15, 0, 56, 0, 209, 0$. La scacchiera intera ha $3n$ caselle, che è dispari per $n$ dispari, quindi $f(n) = 0$. La scacchiera meno una casella ha $3n - 1$ caselle, che è dispari per $n$ pari, quindi $g(n) = 0$.
:::

::: solution exr:tile-five-by-five
La scacchiera ha 13 caselle scure e 12 caselle chiare. Se la casella tolta è chiara, restano 13 caselle scure e 11 caselle chiare, e nessuna tassellazione esiste.

Ora sia la casella tolta scura. Numera le caselle lungo il cammino $c_0, c_1, \dots, c_{24}$: la riga 0 da sinistra a destra, la riga 1 da destra a sinistra, e così via. Le caselle consecutive sono vicine, quindi i colori si alternano lungo il cammino, e $c_0 = (0, 0)$ è scura. Quindi le caselle scure sono le $c_i$ con $i$ pari. Togli $c_i$ con $i$ pari. Le caselle $c_0, \dots, c_{i-1}$ formano un cammino di $i$ caselle, e $c_{i+1}, \dots, c_{24}$ formano un cammino di $24 - i$ caselle. Entrambi i numeri sono pari, quindi ogni cammino si divide in domino, due caselle consecutive alla volta.
:::

::: solution exr:tile-monomino-build
Dividi il blocco $5 \times 5$ meno $(2, 2)$ in quattro rettangoli di $2 \times 3$ caselle, ruotando attorno al centro: le caselle con $x \le 2$, $y \le 1$; con $x \ge 3$, $y \le 2$; con $x \ge 2$, $y \ge 3$; e con $x \le 1$, $y \ge 2$. Questi quattro insiemi sono disgiunti e insieme contengono tutte le 24 caselle del blocco tranne $(2, 2)$. Ogni rettangolo è due barre di 3. Le colonne 5, 6, 7 formano una scacchiera di 3 colonne e 8 righe, che è 8 barre nelle righe. Le caselle con $x \le 4$ e $y \ge 5$ formano una scacchiera di 5 colonne e 3 righe, che è 5 barre nelle colonne. Questo dà $8 + 8 + 5 = 21$ barre.

Le riflessioni della scacchiera rispetto alle sue linee centrali mandano $(2, 2)$ in $(5, 2)$, $(2, 5)$ e $(5, 5)$, e mandano una tassellazione in una tassellazione. Quindi anche le altre tre posizioni funzionano.
:::

::: solution exr:tile-replace
Chiama una casella pari quando $x$ e $y$ sono entrambi pari. Un quadrato $2 \times 2$ copre le caselle con $x \in \{a, a + 1\}$ e $y \in \{b, b + 1\}$, ed esattamente una di esse è pari. Una barra $1 \times 4$ su una riga $y$ non copre alcuna casella pari quando $y$ è dispari e due caselle pari quando $y$ è pari; una barra su una colonna si comporta allo stesso modo. Quindi se una tassellazione del pavimento usa $s$ quadrati, il numero $N$ di caselle pari del pavimento è $s$ più un numero pari, e $s \equiv N \pmod 2$. Questo vale per ogni tassellazione del pavimento. Lo scambio cambia $s$ di 1, quindi il nuova tassellazione darebbe $s \pm 1 \equiv N$, e questo è falso.
:::

::: solution exr:tile-l-tetromino
Una tassellazione ha $mn / 4$ tessere, quindi 4 divide $mn$, e $m$ o $n$ è pari. Sia il numero $n$ di colonne pari; altrimenti usa le righe. Colora la colonna $x$ di scuro quando $x$ è pari. Un tetramino a L la cui barra sta su una colonna copre tre caselle di un colore e la sua quarta casella si trova nella colonna successiva, dell'altro colore. Un tetramino a L la cui barra sta su una riga copre le colonne $x$, $x + 1$, $x + 2$, quindi due caselle del colore di $x$ e una dell'altro. La sua quarta casella si trova nella colonna $x$ o $x + 2$, del colore di $x$. Quindi ogni tessera copre tre caselle di un colore e una dell'altro.

Siano $a$ le tessere che coprono tre caselle scure e $b$ quelle che ne coprono una. La scacchiera ha $3a + b$ caselle scure e $a + 3b$ caselle chiare. Poiché $n$ è pari, questi numeri sono uguali, quindi $a = b$. La scacchiera ha $4(a + b) = 8a$ caselle, e 8 divide $mn$.
:::

::: solution exr:tile-seven-monomino
(a) Il colore $(x + y) \bmod 3$ è 0 su 17 caselle e 1 e 2 su 16 caselle ciascuno. Le 16 barre coprono 16 caselle di ciascun colore, quindi la casella singola ha $x + y \equiv 0 \pmod 3$. La riflessione $(x, y) \mapsto (6 - x, y)$ manda la tassellazione in una tassellazione, quindi anche $6 - x + y \equiv 0$, cioè $x - y \equiv 0 \pmod 3$. Allora $2x \equiv 0$, quindi $x \equiv 0$ e $y \equiv 0 \pmod 3$, e $x, y \in \{0, 3, 6\}$.

(b) Per $(0, 0)$: due barre coprono la colonna 0 sopra la casella singola, e le colonne da 1 a 6 formano una scacchiera di 6 colonne e 7 righe, due barre per ogni riga. Questo dà $2 + 14 = 16$ barre. Per $(3, 3)$: quattro rettangoli di $4 \times 3$ caselle girano attorno al centro: le caselle con $x \le 3$, $y \le 2$; con $x \ge 4$, $y \le 3$; con $x \ge 3$, $y \ge 4$; e con $x \le 2$, $y \ge 3$. Contengono tutte le caselle tranne $(3, 3)$, e ognuno è quattro barre.
:::

::: solution exr:tile-four-by-n
Il programma dà $T(4, n) = 1, 1, 5, 11, 36, 95, 281, 781, 2245, 6336, 18061$ per $n = 0, \dots, 10$. Per esempio $11 + 5 \cdot 5 + 1 - 1 = 36$ e $6336 + 5 \cdot 2245 + 781 - 281 = 18061$. Dà anche $T(5, 10) = 185921$, $T(6, 6) = 6728$ e $T(8, 8) = 12988816$, e il prodotto dell'@eq:tile-kasteleyn, calcolato in virgola mobile e arrotondato, dà gli stessi ultimi due numeri.
:::

::: solution exr:tile-three-closed
Il polinomio caratteristico $x^2 - 4x + 1$ ha radici $2 \pm \sqrt3$, quindi $t_k = A (2 + \sqrt3)^k + B (2 - \sqrt3)^k$. Da $t_0 = 1$ ottieni $A + B = 1$, e da $t_1 = 3$ ottieni $2(A + B) + \sqrt3 (A - B) = 3$, quindi $A - B = 1/\sqrt3 = \sqrt3/3$. Allora $A = (3 + \sqrt3)/6$ e $B = (3 - \sqrt3)/6$. Per $k = 2$, $(3 + \sqrt3)(7 + 4\sqrt3) = 33 + 19\sqrt3$, e con il termine coniugato la somma è $66/6 = 11$. Poiché $0 < 2 - \sqrt3 < 1$, il secondo termine sta tra 0 e $(3 - \sqrt3)/6 < 0.22$. Quindi $t_k$ è il primo termine più un numero positivo minore di $\frac12$, ed è l'intero più vicino al primo termine.
:::

::: solution exr:tile-kasteleyn-two
Per $n = 1$: $\cos \frac{\pi}{2} = 0$, e il prodotto è 1. Per $n = 2$: $4 \cos^2 \frac{\pi}{3} = 1$, e il prodotto è 2. Per $n = 3$: $4 \cos^2 \frac{\pi}{4} = 2$ e $\cos \frac{\pi}{2} = 0$, e il prodotto è $3 \cdot 1 = 3$. Per $n = 4$: $4 \cos^2 \frac{\pi}{5} = \frac{(1 + \sqrt5)^2}{4} = \frac{3 + \sqrt5}{2}$ e $4 \cos^2 \frac{2\pi}{5} = \frac{3 - \sqrt5}{2}$. Il prodotto è $\frac{5 + \sqrt5}{2} \cdot \frac{5 - \sqrt5}{2} = \frac{20}{4} = 5$. I valori $1, 2, 3, 5$ sono $F_2, \dots, F_5$.
:::

::: solution exr:tile-gomory-general
Numera le righe $0, \dots, m - 1$ e le colonne $0, \dots, n - 1$. Parti da $(0, 0)$ e cammina lungo la riga 0 fino a $(n - 1, 0)$. Poi cammina attraverso le righe da 1 a $m - 1$ solo nelle colonne da 1 a $n - 1$: la riga 1 da destra a sinistra, la riga 2 da sinistra a destra, e così via. Poiché $m - 1$ è dispari, la riga $m - 1$ va da destra a sinistra e finisce in $(1, m - 1)$. Passa a $(0, m - 1)$, cammina giù per la colonna 0 fino a $(0, 1)$, e torna a $(0, 0)$. Questo cammino chiuso visita ogni casella una volta. Per $n = 2$ le righe da 1 a $m - 1$ sono caselle singole della colonna 1, e il cammino funziona comunque.

Ora ripeti la dimostrazione del @thm:tile-gomory. I colori si alternano lungo il cammino chiuso. Togliere una casella scura e una chiara lo spezza in due cammini, e le due caselle tolte $c_i$ e $c_j$ hanno $j - i$ dispari. Quindi i due cammini hanno $j - i - 1$ e $mn - (j - i) - 1$ caselle, entrambi pari, poiché $mn$ è pari. Dividi ogni cammino in domino.
:::

::: solution exr:tile-tromino-five
Chiama una casella pari quando entrambe le coordinate sono pari. Ci sono 9 caselle pari. Un tromino a L sta dentro un blocco $2 \times 2$, e ogni blocco $2 \times 2$ contiene esattamente una casella pari, quindi ogni tromino copre al massimo una casella pari. Una tassellazione della scacchiera meno una casella ha 8 tromini, che coprono al massimo 8 caselle pari. Quindi la casella tolta è pari.

Le rotazioni e le riflessioni della scacchiera mandano le caselle pari nell'angolo $(0, 0)$, nel punto medio $(2, 0)$ di un lato, o nel centro $(2, 2)$. Per il centro, dividi la scacchiera meno $(2, 2)$ in quattro rettangoli di $2 \times 3$ caselle attorno al centro, come nell'@exr:tile-monomino-build, e dividi ogni rettangolo in due tromini a L. Per l'angolo, funzionano gli otto tromini $\{(1, 0), (2, 0), (2, 1)\}$, $\{(3, 0), (4, 0), (4, 1)\}$, $\{(0, 1), (0, 2), (1, 1)\}$, $\{(3, 1), (3, 2), (4, 2)\}$, $\{(1, 2), (1, 3), (2, 2)\}$, $\{(0, 3), (0, 4), (1, 4)\}$, $\{(2, 3), (2, 4), (3, 3)\}$ e $\{(3, 4), (4, 3), (4, 4)\}$. Per il punto medio di un lato, funzionano gli otto tromini $\{(0, 0), (1, 0), (1, 1)\}$, $\{(3, 0), (4, 0), (4, 1)\}$, $\{(0, 1), (0, 2), (1, 2)\}$, $\{(2, 1), (2, 2), (3, 1)\}$, $\{(3, 2), (4, 2), (4, 3)\}$, $\{(0, 3), (0, 4), (1, 3)\}$, $\{(1, 4), (2, 3), (2, 4)\}$ e $\{(3, 3), (3, 4), (4, 4)\}$.
:::

::: hint exr:tile-integer-side-complex
Calcola $\int_a^b e^{2\pi i x} \, dx = \frac{e^{2\pi i b} - e^{2\pi i a}}{2\pi i}$, che è 0 esattamente quando $e^{2\pi i (b - a)} = 1$, cioè quando $b - a$ è un intero. L'integrale di $f$ su $[a, b] \times [c, d]$ è il prodotto di questo integrale con lo stesso integrale su $[c, d]$. Quindi ogni tessera ha integrale 0, il rettangolo grande ha integrale 0 come somma, e uno dei suoi due fattori è 0.
:::

::: solution exr:tile-bars-box
Per $k = 1$ non c'è niente da dimostrare, quindi sia $k \ge 2$ e sia $\omega$ come nella @sec:tile-weights. Dai al cubo $(x, y, z)$ il peso $\omega^{x + y + z}$. Una barra in una delle tre direzioni ha peso $\omega^{x + y + z}(1 + \omega + \dots + \omega^{k-1}) = 0$, dove $(x, y, z)$ è il suo primo cubo. La scatola ha peso
$$ \frac{(\omega^a - 1)(\omega^b - 1)(\omega^c - 1)}{(\omega - 1)^3}, $$
il prodotto di tre somme geometriche. Per la @prop:tile-weights, in tre dimensioni con la stessa dimostrazione, questo è 0. Quindi uno tra $\omega^a$, $\omega^b$, $\omega^c$ è 1, e $k$ divide $a$, $b$ o $c$.
:::

::: solution exr:tile-l-tetromino-sufficient
La necessità è nell'@exr:tile-l-tetromino. Per la sufficienza servono due piccole tassellazioni. La scacchiera $2 \times 4$, con 4 colonne e 2 righe, si copre con le due tessere $\{(0, 0), (1, 0), (2, 0), (0, 1)\}$ e $\{(1, 1), (2, 1), (3, 1), (3, 0)\}$. La scacchiera $3 \times 8$, con 8 colonne e 3 righe, si copre con le sei tessere $\{(0, 0), (0, 1), (0, 2), (1, 2)\}$, $\{(1, 0), (2, 0), (3, 0), (1, 1)\}$, $\{(4, 0), (5, 0), (6, 0), (6, 1)\}$, $\{(7, 0), (7, 1), (7, 2), (6, 2)\}$, $\{(2, 2), (3, 2), (4, 2), (2, 1)\}$ e $\{(3, 1), (4, 1), (5, 1), (5, 2)\}$.

Ora 8 divida $mn$. Se un lato è pari e l'altro è divisibile per 4, la scacchiera è divisa in scacchiere $2 \times 4$, ruotate se serve. Altrimenti un lato è dispari, diciamo $m$, e allora 8 divide $n$. Scrivi $m = 3 + 2j$: è possibile, poiché $m \ge 3$. Dividi la scacchiera in una striscia di 3 righe e $j$ strisce di 2 righe. La striscia di 3 righe è divisa in scacchiere $3 \times 8$, e ogni striscia di 2 righe in scacchiere $2 \times 4$.
:::
