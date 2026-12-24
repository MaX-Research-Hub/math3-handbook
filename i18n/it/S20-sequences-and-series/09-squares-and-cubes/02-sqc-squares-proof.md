---
title: "Due dimostrazioni per la somma dei quadrati"
source: content/S20-sequences-and-series/09-squares-and-cubes/02-sqc-squares-proof.md
source_hash: "7123d0fd"
translator: agent
reviewed_by: ""
---

Una pila di palline a base quadrata ha un nome. I fruttivendoli la fanno con le arance, e nelle vecchie fortezze la si faceva con le palle di cannone.

::: definition def:sqc-pyramidal (Numero piramidale quadrato)
Per un numero intero $n \ge 1$, l'$n$-esimo **numero piramidale quadrato** è
$$ P_n = 1^2 + 2^2 + \dots + n^2 = \sum_{k=1}^{n} k^2. $$
È il numero di palline in una piramide con $n$ strati, in cui lo strato numero $k$ a partire dall'alto è un quadrato di $k$ per $k$ palline.
:::

La @fig:sqc-layers mostra gli strati di una piramide con 4 strati.

::: figure fig:sqc-layers {fig=s20-sqc-layers width=0.6}
I quattro strati di una piramide con 4 strati, visti dall'alto. Contengono 1, 4, 9 e 16 palline, quindi la piramide contiene $P_4 = 30$ palline.
:::

I primi numeri piramidali quadrati sono 1, 5, 14, 30, 55, 91. Ciascuno è una somma dei primi [[square-number|numeri quadrati]], come i numeri triangolari sono le somme dei numeri interi.

## Una dimostrazione per induzione

::: theorem thm:sqc-squares (La somma dei primi n quadrati)
Per ogni numero intero $n \ge 1$,
$$ 1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}. $$
:::

::: proof
Usiamo la [[mathematical-induction|dimostrazione per induzione]], come nel @thm:dmn-principle. Sia $P(n)$ l'enunciato del teorema.

[[induction-base|Passo base]]. Per $n = 1$ il primo membro è $1^2 = 1$, e il secondo membro è $\frac{1 \cdot 2 \cdot 3}{6} = 1$.

[[induction-step|Passo induttivo]]. Sia $n \ge 1$ e supponiamo che $1^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$. È l'[[induction-assumption|ipotesi induttiva]]. Dobbiamo dimostrare che $1^2 + \dots + n^2 + (n + 1)^2 = \frac{(n + 1)(n + 2)(2n + 3)}{6}$. Per l'ipotesi induttiva, il primo membro è
$$ \frac{n(n + 1)(2n + 1)}{6} + (n + 1)^2 = \frac{(n + 1)\left(n(2n + 1) + 6(n + 1)\right)}{6} = \frac{(n + 1)(2n^2 + 7n + 6)}{6}. $$
Poiché $(n + 2)(2n + 3) = 2n^2 + 7n + 6$, si ottiene proprio il secondo membro.

Per induzione, $P(n)$ è vero per ogni $n \ge 1$.
:::

Nel passo, abbiamo raccolto il fattore comune $n + 1$ prima di moltiplicare. Così i numeri restano piccoli e compare il fattore $n + 1$ che serve al secondo membro. Cerca i fattori comuni del nuovo termine e della somma precedente prima di sviluppare.

La dimostrazione per induzione conferma la formula, ma non ci dice da dove venga la formula. La dimostrazione successiva mostra perché compare il fattore $2n + 1$.

## Tre triangoli di numeri

Scrivi il numero $k$ nella riga $k$ di un triangolo, $k$ volte. Per $n = 4$ le righe sono $1$; $2, 2$; $3, 3, 3$; $4, 4, 4, 4$. La riga numero $k$ contiene $k \cdot k = k^2$, quindi la somma di tutto il triangolo è $P_n$. Ora ruota il triangolo in modo che un altro lato sia in basso, e ruotalo ancora una volta (@fig:sqc-triangles).

::: figure fig:sqc-triangles {fig=s20-sqc-triangles width=0.95}
Tre triangoli di numeri per $n = 4$. In (a) la riga numero $k$ contiene $k$ volte il numero $k$. I triangoli (b) e (c) sono il triangolo (a) ruotato, quindi anche in questi la somma è $1 + 4 + 9 + 16 = 30$. In (d) ogni posizione contiene la somma dei tre numeri in quella posizione, e tale somma è sempre 9.
:::

::: proposition prop:sqc-three (Tre triangoli)
Per ogni numero intero $n \ge 1$, $3P_n = (2n + 1)\,T_n$.
:::

::: proof
Numeriamo le posizioni del triangolo con la riga $i$ dall'alto e la posizione $j$ nella riga, con $1 \le j \le i \le n$. Ci sono $1 + 2 + \dots + n = T_n$ posizioni. Riempiamo tre triangoli:
$$ A(i, j) = i, \qquad B(i, j) = n - (i - j), \qquad C(i, j) = n - (j - 1). $$
In $A$, il numero $k$ riempie la riga $k$, quindi compare $k$ volte. In $B$, il numero $k$ riempie le posizioni con $i - j = n - k$. Sono le posizioni $(n - k + j, j)$ per $j = 1, \dots, k$, quindi anche qui $k$ compare $k$ volte. In $C$, il numero $k$ riempie le posizioni con $j = n - k + 1$, che sono le righe $i = n - k + 1, \dots, n$: di nuovo $k$ posizioni. Quindi la somma di ogni triangolo è $\sum_{k=1}^{n} k \cdot k = P_n$.

In ogni posizione, $A + B + C = i + n - i + j + n - j + 1 = 2n + 1$. Quindi i tre triangoli sovrapposti hanno $T_n$ posizioni con somma $2n + 1$ in ciascuna, e $3P_n = (2n + 1)T_n$.
:::

Dividendo per 3 e sostituendo $T_n = \frac{n(n + 1)}{2}$ si ottiene $P_n = \frac{(2n + 1)n(n + 1)}{6}$, che è di nuovo il @thm:sqc-squares. Questa dimostrazione spiega anche il rapporto $\frac{P_n}{T_n} = \frac{2n + 1}{3}$ che abbiamo visto nella @fig:sqc-ratio.

## Somme su una parte dell'intervallo

Con la formula e la @prop:sig-split, possiamo sommare i quadrati su qualsiasi intervallo di numeri interi.

::: example ex:sqc-part-range (Quadrati da 11 a 20)
Per la @prop:sig-split,
$$ \sum_{k=11}^{20} k^2 = P_{20} - P_{10} = 2870 - 385 = 2485. $$
La seconda somma si ferma a 10, un numero prima dell'inizio dell'intervallo.
:::

::: example ex:sqc-pile-top (Una pila senza il vertice)
Lan ha una pila di arance che ha come strato più basso un quadrato di 12 per 12 e come strato più alto un quadrato di 5 per 5. Manca la cima della piramide, cioè gli strati da 1 a 4. La pila contiene $P_{12} - P_4 = \frac{12 \cdot 13 \cdot 25}{6} - 30 = 650 - 30 = 620$ arance.
:::

## Una piramide che è un quadrato

Le palline di una piramide quadrata si possono disporre di nuovo come un unico quadrato piatto? Per $n = 1$, sì: una pallina. Per $n = 24$,
$$ P_{24} = \frac{24 \cdot 25 \cdot 49}{6} = 4 \cdot 25 \cdot 49 = 4900 = 70^2. $$
Quindi una piramide di 24 strati contiene lo stesso numero di palline di un quadrato di 70 per 70. La @fig:sqc-cannonball mostra che nessun altro $n$ fino a 30 funziona. Nel 1875 Édouard Lucas chiese se esistono altri valori di $n$, e la risposta è no. La dimostrazione richiede molto più di questo libro: G. N. Watson diede la prima dimostrazione completa nel 1918 [@pletser2014].

::: figure fig:sqc-cannonball {fig=s20-sqc-cannonball width=0.8}
Per $n$ da $1$ a $30$, la parte decimale di $\sqrt{P_n}$. Per esempio, $\sqrt{P_2} = \sqrt5 = 2.236\dots$, quindi la barra per $n = 2$ ha altezza $0.236\dots$. La parte decimale è 0 solo per $n = 1$ e $n = 24$, dove $P_n$ è un quadrato.
:::

::: check chk:sqc-squares-proof
1. Calcola $P_{30}$ con il @thm:sqc-squares.
2. Calcola $\sum_{k=21}^{30} k^2$.
3. Nel triangolo $B$ della dimostrazione della @prop:sqc-three con $n = 5$, quale numero si trova nella posizione $i = 5$, $j = 2$?
4. Verifica con i numeri che $3P_6 = 13 \cdot T_6$.
:::
