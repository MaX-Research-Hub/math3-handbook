---
title: "Ogni termine è la media dei suoi vicini"
source: content/S20-sequences-and-series/02-arithmetic-sequences/04-ari-middle.md
source_hash: "4a8919dc"
translator: agent
reviewed_by: ""
---

Prendiamo tre termini vicini di una progressione aritmetica, come $11, 15, 19$. Il termine centrale è esattamente a metà tra gli altri due: $15 = \frac{11 + 19}{2}$. Questo vale in ogni progressione aritmetica e fornisce un secondo criterio.

## Il termine centrale

::: proposition prop:ari-mean (Il termine centrale)
Tre numeri $a, b, c$ sono termini vicini di una progressione aritmetica, in questo ordine, se e solo se
$$ b = \frac{a + c}{2}. $$
:::

::: proof
I numeri $a, b, c$ sono termini vicini di una progressione aritmetica esattamente quando i due passi sono uguali, $b - a = c - b$. Aggiungiamo $a + b$ a entrambi i membri: si ottiene $2b = a + c$, e quindi $b = \frac{a + c}{2}$.
:::

Quindi il termine centrale è la [[mean|media]] dei suoi due vicini. La media di due numeri è chiamata anche media aritmetica, e questo spiega il nome della progressione. Su una retta dei numeri, $b$ è il punto medio di $a$ e $c$, come nella @fig:ari-mean (a).

::: figure fig:ari-mean {fig=s20-ari-mean width=1}
(a) Tre termini vicini $a, b, c$ su una retta dei numeri: $b$ è il punto medio, con un passo $d$ su ciascun lato. (b) I termini $2, 3.5, 5, 6.5, 8, 9.5$ accoppiati a partire dai due estremi. Ogni coppia ha somma 11.5.
:::

Dalla @prop:ari-mean ricaviamo un criterio per un'intera successione: una successione è aritmetica esattamente quando ogni termine dal secondo in poi è la media dei suoi due vicini. Infatti $a_n = \frac{a_{n-1} + a_{n+1}}{2}$ significa $a_n - a_{n-1} = a_{n+1} - a_n$, quindi tutte le differenze sono uguali.

::: example ex:ari-three-numbers (Tre numeri)
Tre numeri formano una progressione aritmetica. La loro somma è 27 e il loro prodotto è 585. Trovali.

Chiamiamo $a$ il numero centrale e $d$ il passo, così i numeri sono $a - d, a, a + d$. Questa scelta rende facile la somma: $(a - d) + a + (a + d) = 3a = 27$, quindi $a = 9$. Il prodotto è $(9 - d) \cdot 9 \cdot (9 + d) = 9(81 - d^2) = 585$. Quindi $81 - d^2 = 65$, $d^2 = 16$, e $d = 4$ oppure $d = -4$. Entrambi danno i numeri $5, 9, 13$, in un ordine o nell'altro.
:::

## Coppie a partire dai due estremi

Nella @fig:ari-mean (b) il primo e l'ultimo termine hanno somma 11.5, e così anche il secondo e il quinto, e il terzo e il quarto. Spostarsi di una posizione da ciascun estremo aggiunge $d$ da un lato e sottrae $d$ dall'altro, quindi la somma resta invariata.

::: proposition prop:ari-pairs (Coppie con la stessa somma)
In una progressione aritmetica, se $m + n = k + l$, allora $a_m + a_n = a_k + a_l$. In particolare, $a_{n-j} + a_{n+j} = 2a_n$ per $1 \le j < n$.
:::

::: proof
Per la @prop:ari-nth,
$$ a_m + a_n = 2a_1 + (m - 1)d + (n - 1)d = 2a_1 + (m + n - 2)d. $$
Il secondo membro dipende solo da $m + n$. Quindi $a_k + a_l = 2a_1 + (k + l - 2)d$ è lo stesso numero quando $k + l = m + n$. Per la seconda affermazione, la somma degli indici $n - j$ e $n + j$ è $n + n$.
:::

In un elenco $a_1, a_2, \dots, a_N$, le coppie $a_1 + a_N$, $a_2 + a_{N-1}$, $a_3 + a_{N-2}$, e così via, hanno tutte la stessa somma, perché la somma dei loro indici è $N + 1$. Il Capitolo 3 trasforma questo fatto in un modo veloce per sommare un intero elenco.

## Inserire numeri tra due numeri

A volte conosciamo due estremi e vogliamo passi uguali tra loro. Vogliamo inserire $k$ numeri tra $a$ e $b$ in modo che i $k + 2$ numeri formino una progressione aritmetica. Da $a$ a $b$ ci sono quindi $k + 1$ passi, così per la @prop:ari-two-terms,
$$ d = \frac{b - a}{k + 1}. $$
Per esempio, per inserire 4 numeri tra 3 e 18 si prende $d = \frac{18 - 3}{5} = 3$. I numeri sono $6, 9, 12, 15$. Con $k = 1$ si ottiene $d = \frac{b - a}{2}$, e l'unico numero intermedio è $a + \frac{b - a}{2} = \frac{a + b}{2}$, la media della @prop:ari-mean.

::: example ex:ari-stairs (Passi uguali)
I piani di una casa distano 315 cm. Un muratore vuole una rampa di 18 gradini, tutti della stessa altezza. Quanto è alto ogni gradino, e a che altezza sopra il piano inferiore si trova la sommità del gradino 10?

Le altezze dei gradini formano una progressione aritmetica da 0 (il piano inferiore) a 315 (il piano superiore), con 18 passi in mezzo. Quindi ogni gradino è alto $\frac{315}{18} = 17.5$ cm (@fig:ari-stairs). La sommità del gradino $n$ si trova a $17.5n$ cm sopra il pavimento, e la sommità del gradino 10 si trova a 175 cm.
:::

::: figure fig:ari-stairs {fig=s20-ari-stairs width=0.55}
Una rampa di 18 gradini uguali da un piano all'altro, 315 cm più in alto. Ogni gradino è alto 17.5 cm, e le altezze delle sommità dei gradini formano una progressione aritmetica.
:::

::: check chk:ari-middle
1. Trova $x$ affinché $7, x, 21$ sia parte di una progressione aritmetica.
2. $\frac13, \frac12, \frac23$ sono termini vicini di una progressione aritmetica?
3. In una progressione aritmetica, $a_3 + a_{15} = 50$. Trova $a_9$ e $a_7 + a_{11}$.
4. Inserisci 3 numeri tra $-2$ e 10 per formare una progressione aritmetica.
:::
