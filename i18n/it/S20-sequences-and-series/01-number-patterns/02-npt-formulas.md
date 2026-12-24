---
title: "Una formula per l'n-esimo termine"
source: content/S20-sequences-and-series/01-number-patterns/02-npt-formulas.md
source_hash: "4dca0cc2"
translator: agent
reviewed_by: ""
---

Lan ha 5 monete e ne aggiunge 3 ogni settimana. La regola di passo «parti da 5 e aggiungi 3» dà 5, 8, 11, 14, ... Per trovare il termine della settimana 100, la regola di passo richiede 99 addizioni. Una formula lo dà in una riga.

## Formule

Una formula che dà il termine $a_n$ a partire dal suo indice $n$ è una formula per l'**n-esimo termine**. Per le monete di Lan, $a_n = 3n + 2$. Ogni passo aggiunge 3, e $3 \cdot 1 + 2 = 5$ è il primo termine. Quindi $a_{100} = 302$, senza bisogno dei termini precedenti.

Una formula è una [[general-rule|regola generale]] di S8, scritta con l'indice $n$. Ecco alcune formule e i loro primi termini.

| formula | $a_1$ | $a_2$ | $a_3$ | $a_4$ | $a_5$ |
|---|---|---|---|---|---|
| $a_n = 2n - 1$ | 1 | 3 | 5 | 7 | 9 |
| $a_n = n^2$ | 1 | 4 | 9 | 16 | 25 |
| $a_n = \frac1n$ | 1 | $\frac12$ | $\frac13$ | $\frac14$ | $\frac15$ |
| $a_n = (-1)^n$ | $-1$ | 1 | $-1$ | 1 | $-1$ |
| $a_n = \frac{n}{n + 1}$ | $\frac12$ | $\frac23$ | $\frac34$ | $\frac45$ | $\frac56$ |

La potenza $(-1)^n$ vale 1 per $n$ pari e $-1$ per $n$ dispari. È uno strumento utile per i segni che cambiano a ogni passo.

::: example ex:npt-guess (Dai termini a una formula)
Trova una formula per l'$n$-esimo termine di ciascuna successione.

(a) $4, 7, 10, 13, \dots$ (b) $1, -\frac12, \frac13, -\frac14, \dots$ (c) $2, 6, 12, 20, 30, \dots$

(a) Ogni termine è 3 in più del termine precedente. Quindi $a_n$ è $3n$ più un numero fisso, e $a_1 = 4$ dà $a_n = 3n + 1$.

(b) Senza i segni, i termini sono $\frac1n$. Il segno è $+$ per $n$ dispari e $-$ per $n$ pari, e $(-1)^{n+1}$ fa proprio questo. Quindi $a_n = \frac{(-1)^{n+1}}{n}$.

(c) I termini sono $1 \cdot 2$, $2 \cdot 3$, $3 \cdot 4$, $4 \cdot 5$ e $5 \cdot 6$. Quindi $a_n = n(n + 1)$.
:::

Ogni risposta dell'@ex:npt-guess è coerente con i termini che vediamo. È una buona ipotesi, ma non è l'unica regola possibile. La @sec:npt-many-rules torna su questa domanda.

## Il grafico di una successione

Una successione è una funzione, quindi ha un grafico. Il grafico di $(a_n)$ è l'insieme dei punti $(n, a_n)$. Per ogni numero intero $n$ c'è un solo punto, quindi il grafico è una fila di punti separati, non una linea né una curva.

::: example ex:npt-dots
Disegna la successione $a_n = n^2 - 6n + 10$ per $n = 1, \dots, 7$.

I termini sono $a_1 = 1 - 6 + 10 = 5$, $a_2 = 2$, $a_3 = 1$, $a_4 = 2$, $a_5 = 5$, $a_6 = 10$ e $a_7 = 17$. La @fig:npt-dots mostra i sette punti.
:::

::: figure fig:npt-dots {fig=s20-npt-dots width=0.6}
La successione $a_n = n^2 - 6n + 10$ come sette punti. La parabola tratteggiata $y = x^2 - 6x + 10$ li attraversa, ma solo i punti appartengono alla successione.
:::

La parabola di S15 è il grafico di una funzione su tutti i numeri reali. La successione usa solo i suoi valori in $1, 2, 3, \dots$ Il punto $(2.5, 1.25)$ sta sulla parabola, ma non è un punto della successione, perché 2.5 non è una posizione.

## Un numero è un termine?

Una formula risponde anche alla domanda opposta: dato un numero, è un termine della successione? Il numero $c$ è un termine quando l'equazione $a_n = c$ ha una soluzione $n$ che è un numero intero $1, 2, 3, \dots$

::: example ex:npt-is-term-linear
100 e 101 sono termini della successione $a_n = 3n + 2$?

L'equazione $3n + 2 = 100$ dà $n = \frac{98}{3}$, che non è un numero intero. Quindi 100 non è un termine. L'equazione $3n + 2 = 101$ dà $n = 33$, quindi $101 = a_{33}$. La @fig:npt-term-test mostra i termini vicino a 100: il numero 100 cade tra $a_{32} = 98$ e $a_{33} = 101$.
:::

::: figure fig:npt-term-test {fig=s20-npt-term-test width=0.9}
I termini $a_n = 3n + 2$ da $a_{28} = 86$ a $a_{34} = 104$ su una retta dei numeri. Distano 3 l'uno dall'altro. Il punto vuoto in 100 sta tra due termini, quindi 100 non è un termine.
:::

Per una formula di secondo grado, l'equazione è un'[[quadratic-equation|equazione di secondo grado]] in $n$. Può avere due soluzioni, ma solo una soluzione intera $n \ge 1$ è una posizione.

::: example ex:npt-is-term-quad
132 e 100 sono termini della successione $a_n = n^2 + n$?

Per 132 risolviamo $n^2 + n - 132 = 0$. Si scomponi come $(n - 11)(n + 12) = 0$, quindi $n = 11$ oppure $n = -12$ (per il @thm:zp-zero-product). Solo $n = 11$ è una posizione, quindi $132 = a_{11}$.

Per 100 risolviamo $n^2 + n - 100 = 0$. La formula risolutiva dà $n = \frac{-1 \pm \sqrt{401}}{2}$ (per il @thm:qf-formula). Poiché $20^2 = 400 < 401 < 441 = 21^2$, il numero $\sqrt{401}$ non è intero, e nessuna delle due soluzioni è un numero intero. Quindi 100 non è un termine. Lo vediamo anche dai termini: $a_9 = 90$ e $a_{10} = 110$, e i termini crescono, quindi nessun termine è 100.
:::

::: pitfall pit:npt-shift (Il termine successivo non è il termine più 1)
Per $a_n = n^2$, Kenji scrive $a_{n+1} = n^2 + 1$. Questo è sbagliato. Il simbolo $a_{n+1}$ significa: sostituisci $n + 1$ al posto di $n$ nella formula. Quindi $a_{n+1} = (n + 1)^2 = n^2 + 2n + 1$. Allo stesso modo $a_{2n} = (2n)^2 = 4n^2$, non $2n^2$. Metti prima tra parentesi il nuovo indice, poi calcola.
:::

::: check chk:npt-formulas
1. Scrivi i primi quattro termini di $a_n = 5n - 3$ e di $b_n = \frac{(-1)^n}{n^2}$.
2. Trova una formula per l'$n$-esimo termine di $6, 11, 16, 21, \dots$ e di $\frac12, \frac14, \frac18, \frac1{16}, \dots$
3. 200 è un termine di $a_n = 4n - 3$? E 201?
4. Sia $a_n = n^2 - n$. Scrivi $a_{n+1}$ e $a_{2n}$ come formule in $n$.
:::
