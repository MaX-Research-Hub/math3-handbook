---
title: "La sezione aurea"
source: content/S20-sequences-and-series/07-recursion-fibonacci/05-rcs-golden.md
source_hash: "a9c945d2"
translator: agent
reviewed_by: ""
---

I numeri di Fibonacci crescono in fretta, ma con regolarità. Dividi ogni numero di Fibonacci per quello che lo precede. La tabella mostra i rapporti $F_{n+1} / F_n$.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $F_{n+1} / F_n$ | $\frac11$ | $\frac21$ | $\frac32$ | $\frac53$ | $\frac85$ | $\frac{13}{8}$ | $\frac{21}{13}$ | $\frac{34}{21}$ | $\frac{55}{34}$ | $\frac{89}{55}$ |
| decimale | 1 | 2 | 1.5 | 1.6667 | 1.6 | 1.625 | 1.6154 | 1.6190 | 1.6176 | 1.6182 |

I rapporti salgono e scendono, con salti sempre più piccoli. La @fig:rcs-ratios mostra che i rapporti si stabilizzano vicino al numero 1.618.

::: figure fig:rcs-ratios {fig=s20-rcs-ratios width=0.75}
I rapporti $F_{n+1} / F_n$ da $n = 1$ a $12$. Si dispongono sui due lati della linea tratteggiata a $\phi \approx 1.618$, a turno sopra e sotto, e a ogni passo si avvicinano.
:::

## Il numero a cui tendono i rapporti

Sia $x_n = F_{n+1} / F_n$. Dividi la regola $F_{n+2} = F_{n+1} + F_n$ per $F_{n+1}$:
$$ x_{n+1} = \frac{F_{n+2}}{F_{n+1}} = 1 + \frac{F_n}{F_{n+1}} = 1 + \frac{1}{x_n}. $$
Quindi i rapporti seguono a loro volta una regola ricorsiva: sono le iterate della funzione $g(x) = 1 + \frac1x$, a partire da $x_1 = 1$. Se i rapporti si stabilizzano vicino a un numero $x$, allora $x$ deve essere un punto fisso di $g$, con $x = 1 + \frac1x$. Moltiplichiamo per $x$:
$$ x^2 = x + 1, \qquad x^2 - x - 1 = 0. $$
Per il @thm:qf-formula, questa [[quadratic-equation|equazione di secondo grado]] ha per soluzioni $\frac{1 + \sqrt5}{2}$ e $\frac{1 - \sqrt5}{2}$. I rapporti sono positivi, quindi solo la prima soluzione può essere il loro limite.

::: definition def:rcs-golden (Sezione aurea)
La **sezione aurea** è il numero
$$ \phi = \frac{1 + \sqrt5}{2} \approx 1.6180339887. $$
È la soluzione positiva di $x^2 = x + 1$. Scriviamo $\psi = \frac{1 - \sqrt5}{2} \approx -0.6180339887$ per l'altra soluzione.
:::

Le due soluzioni hanno somma $\phi + \psi = 1$ e prodotto $\phi\psi = -1$. Quindi $\psi = -\frac{1}{\phi}$ e $\phi - 1 = \frac{1}{\phi}$. In decimali, $\frac{1}{\phi} \approx 0.618$ e $\phi^2 = \phi + 1 \approx 2.618$: i tre numeri hanno le stesse cifre dopo la virgola.

Un rettangolo con lati in rapporto $\phi : 1$ è un rettangolo aureo. Se si toglie un quadrato, il rettangolo che resta ha lati $1$ e $\phi - 1 = \frac1\phi$. Il suo rapporto è di nuovo $\phi : 1$. La @fig:rcs-rectangle mostra i tagli. I rettangoli fatti di quadrati nella @fig:rcs-squares sono vicini a rettangoli aurei: $\frac{13}{8} = 1.625$.

::: figure fig:rcs-rectangle {fig=s20-rcs-rectangle width=0.5}
Un rettangolo aureo con lati $\phi$ e 1. Si toglie un quadrato di lato 1. Il rettangolo che resta è di nuovo aureo, e così si può tagliare più volte.
:::

Il nome è più recente del numero. Euclide, nel Libro VI degli *Elementi*, divide un segmento in «estrema e media ragione»: il tutto sta alla parte maggiore come la parte maggiore sta alla parte minore. Questo rapporto è $\phi$. Keplero scrisse in una lettera del 1609 che i rapporti tra numeri di Fibonacci vicini si avvicinano a questo rapporto. Il termine «sezione aurea» appare a stampa nel 1835, in un libro di Martin Ohm [@oconnor2001gr].

## La formula di Binet

Le potenze di $\phi$ e $\psi$ seguono la regola di Fibonacci. Moltiplicando $\phi^2 = \phi + 1$ per $\phi^n$ si ottiene $\phi^{n+2} = \phi^{n+1} + \phi^n$. Lo stesso vale per $\psi$. Se ne ricava una formula esplicita per i numeri di Fibonacci.

::: theorem thm:rcs-binet (Formula di Binet)
Per ogni $n \ge 1$,
$$ F_n = \frac{\phi^n - \psi^n}{\sqrt5}. $$
:::

::: proof
Sia $G_n = \frac{\phi^n - \psi^n}{\sqrt5}$. Allora $G_1 = \frac{\phi - \psi}{\sqrt5} = \frac{\sqrt5}{\sqrt5} = 1$. Inoltre $\phi^2 - \psi^2 = (\phi - \psi)(\phi + \psi) = \sqrt5 \cdot 1$, quindi $G_2 = 1$. E
$$ G_{n+1} + G_n = \frac{(\phi^{n+1} + \phi^n) - (\psi^{n+1} + \psi^n)}{\sqrt5} = \frac{\phi^{n+2} - \psi^{n+2}}{\sqrt5} = G_{n+2}. $$
Quindi $(G_n)$ ha i primi termini 1 e 1 e segue la regola di Fibonacci. Per la @prop:rcs-two-start, $G_n = F_n$ per ogni $n$. Il Capitolo 8 scrive questo ragionamento come una dimostrazione per induzione.
:::

La formula è sorprendente: le radici di 5 si semplificano, e ogni $G_n$ è un numero intero. Jacques Binet pubblicò la formula nel 1843, in una memoria sulle equazioni alle differenze lineari [@binet1843]. Abraham de Moivre la conosceva già prima, nel 1718 [@oconnor2015bi].

Poiché $|\psi| < 1$, le potenze $\psi^n$ diventano piccole rapidamente: $|\psi^n| / \sqrt5 < \frac12$ per ogni $n \ge 1$. Quindi $F_n$ è il numero intero più vicino a $\frac{\phi^n}{\sqrt5}$. La @fig:rcs-binet mostra quanto è piccola la distanza.

::: figure fig:rcs-binet {fig=s20-rcs-binet width=0.75}
I numeri di Fibonacci $F_n$ da $n = 1$ a $10$ come quadrati sull'asse, e i numeri $\frac{\phi^n}{\sqrt5}$ come punti, all'altezza $\frac{\phi^n}{\sqrt5} - F_n$ sopra o sotto i quadrati. Queste distanze cambiano segno a ogni passo e diventano sempre più piccole.
:::

::: example ex:rcs-f30 (Un numero di Fibonacci da una potenza)
Su una calcolatrice, $\phi^{30} / \sqrt5 \approx 832\,040.0000002$. Il numero intero più vicino è $F_{30} = 832\,040$. La regola di Fibonacci dà lo stesso numero dopo 28 addizioni.
:::

La formula di Binet ci dice anche perché i rapporti si stabilizzano vicino a $\phi$. L'@exr:rcs-gap mostra che $F_{n+1} - \phi F_n = \psi^n$. Dividiamo per $F_n$:
$$ \frac{F_{n+1}}{F_n} - \phi = \frac{\psi^n}{F_n}. $$
Le potenze $\psi^n$ diventano piccole e gli $F_n$ diventano grandi, quindi la distanza da $\phi$ diventa piccola. Il segno di $\psi^n$ cambia a ogni passo. Per questo i rapporti sono a turno sopra e sotto $\phi$, come nella @fig:rcs-ratios.

::: pitfall pit:rcs-rounding (Non arrotondare la sezione aurea troppo presto)
Con $\phi \approx 1.618$, il valore di $\phi^{30} / \sqrt5$ è circa $831\,516$, e il numero intero più vicino non è $F_{30}$. L'arrotondamento cambia $\phi$ di circa $0.002\,\%$ del suo valore. La potenza $\phi^{30}$ moltiplica 30 fattori $\phi$, quindi la variazione cresce fino a circa $0.06\,\%$, che qui è circa 500. Per trovare $F_{30}$ con la formula, usa $\phi$ con almeno 8 cifre dopo la virgola.
:::

::: check chk:rcs-golden
1. Calcola $F_{13} / F_{12}$ con quattro cifre decimali. È sopra o sotto $\phi$?
2. Dimostra che $\phi^2 = \phi + 1$ elevando al quadrato $\frac{1 + \sqrt5}{2}$.
3. Usa $\phi^2 = \phi + 1$ per scrivere $\phi^3$ e $\phi^4$ nella forma $a\phi + b$.
4. Usa la formula di Binet con una calcolatrice per calcolare $F_{20}$.
:::
