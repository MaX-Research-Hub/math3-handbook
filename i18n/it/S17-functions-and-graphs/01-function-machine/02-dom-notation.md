---
title: "La notazione $f(x)$"
source: content/S17-functions-and-graphs/01-function-machine/02-dom-notation.md
source_hash: "7b3f95f5"
translator: agent
reviewed_by: ""
---

Il nome $f(x)$ è breve e contiene molte informazioni. Indica insieme la funzione $f$, l'input $x$ e l'output. In questa sezione impariamo a leggerlo, a inserirvi numeri ed espressioni e a evitare l'equivoco più comune.

## Valori

Sia $f$ una funzione e $a$ un elemento del suo dominio. L'output $f(a)$ è il **valore di una funzione** $f$ in $a$, o semplicemente il valore di $f$ in $a$. Si legge $f(a)$ come «$f$ di $a$». Le parentesi non indicano un prodotto: $f(a)$ non è $f$ moltiplicato per $a$.

::: example ex:dom-values
Sia $f(x) = x^2 - 2x$ per ogni $x$ reale. Allora
$$ f(3) = 9 - 6 = 3, \qquad f(-1) = 1 + 2 = 3, \qquad f(0) = 0, \qquad f\left(\tfrac12\right) = \tfrac14 - 1 = -\tfrac34. $$
Gli input 3 e $-1$ danno lo stesso valore 3. Nel grafico di $f$ (@fig:dom-height), il valore $f(a)$ è l'altezza del grafico sopra il punto $a$ dell'asse delle $x$. Un valore negativo è una profondità sotto l'asse.
:::

::: figure fig:dom-height
Il grafico di $f(x) = x^2 - 2x$. Il valore $f(3) = 3$ è l'altezza del grafico sopra 3, e $f(-1) = 3$ è l'altezza sopra $-1$. Il valore $f\left(\frac12\right) = -\frac34$ è una profondità sotto l'asse.
:::

La lettera $x$ nella regola è solo un segnaposto. Le regole $f(x) = x^2 - 2x$, $f(t) = t^2 - 2t$ e $f(u) = u^2 - 2u$ descrivono una funzione. Possiamo anche scrivere la regola con una casella vuota:
$$ f(\square) = \square^2 - 2\,\square. $$
Per trovare un valore, si inserisce la stessa cosa in ogni casella.

## Espressioni come input

La casella può contenere un'espressione, non solo un numero. Allora il valore è un'espressione a sua volta.

::: example ex:dom-substitute
Sia di nuovo $f(x) = x^2 - 2x$. Inserisci l'espressione in ogni posizione di $x$, con le parentesi.

(a) $f(a + 1) = (a + 1)^2 - 2(a + 1) = a^2 + 2a + 1 - 2a - 2 = a^2 - 1$.

(b) $f(2x) = (2x)^2 - 2(2x) = 4x^2 - 4x$.

(c) $f(-x) = (-x)^2 - 2(-x) = x^2 + 2x$.

(d) $f(x + h) = (x + h)^2 - 2(x + h) = x^2 + 2xh + h^2 - 2x - 2h$.
:::

Le parentesi sono importanti. Senza di esse, $f(-x)$ potrebbe diventare $-x^2 - 2 \cdot -x$, che ha il primo termine sbagliato. Il quadrato di $-x$ è $(-x)^2 = x^2$, non $-x^2$.

::: pitfall pit:dom-not-linear ($f(a + b)$ non è $f(a) + f(b)$)
Per la maggior parte delle funzioni, $f(a + b)$ è diverso da $f(a) + f(b)$. Per $f(x) = x^2$ si ottiene $f(1 + 2) = f(3) = 9$, ma $f(1) + f(2) = 1 + 4 = 5$. Allo stesso modo $f(2x)$ di solito non è $2f(x)$: qui $f(2x) = 4x^2$. Non spostare una funzione attraverso una somma o un prodotto. Inserisci l'input intero nella regola.
:::

Alcune funzioni hanno effettivamente questa proprietà. La proposizione seguente le individua tutte tra le regole lineari.

::: proposition prop:dom-additive (Regole lineari che rispettano le somme)
Siano $m$ e $c$ numeri e sia $f(x) = mx + c$ per ogni $x$ reale. Allora l'equazione
$$ f(a + b) = f(a) + f(b) $$
vale per tutti i numeri reali $a$ e $b$ esattamente quando $c = 0$. Quando $c = 0$, vale anche $f(ka) = k f(a)$ per ogni $k$ e $a$ reali.
:::

::: proof
Per ogni $a$ e $b$,
$$ f(a + b) - f(a) - f(b) = m(a + b) + c - (ma + c) - (mb + c) = -c. $$
Se $c = 0$, la differenza è 0 per ogni $a$ e $b$, quindi l'equazione vale. Se $c \ne 0$, la differenza è $-c \ne 0$ per ogni $a$ e $b$, quindi l'equazione non vale, per esempio per $a = b = 0$. Infine, se $c = 0$ allora $f(ka) = mka = k(ma) = k f(a)$.
:::

Quindi la funzione $x \mapsto 3x$ rispetta le somme, mentre $x \mapsto 3x + 1$ no: $f(0 + 0) = 1$, ma $f(0) + f(0) = 2$.

## La variazione di una funzione

L'espressione $f(x + h) - f(x)$ è la variazione del valore quando l'input passa da $x$ a $x + h$. Divisa per $h$, dà la variazione per ogni unità di input.

::: example ex:dom-difference
Sia $f(x) = x^2$ e $h \ne 0$. Allora
$$ \frac{f(x + h) - f(x)}{h} = \frac{x^2 + 2xh + h^2 - x^2}{h} = \frac{2xh + h^2}{h} = 2x + h. $$
Per $x = 1$ e $h = 2$ si ottiene $4$. I punti $(1, 1)$ e $(3, 9)$ appartengono al grafico e la retta che li passa ha pendenza $\frac{9 - 1}{3 - 1} = 4$ (@fig:dom-secant).
:::

::: figure fig:dom-secant
Il grafico di $y = x^2$ e la retta per i suoi punti $(1, 1)$ e $(3, 9)$. L'input varia di $h = 2$, il valore varia di $8$, e la pendenza della retta è $\frac{8}{2} = 4 = 2 \cdot 1 + 2$.
:::

Quindi il rapporto è la pendenza della retta per due punti del grafico. Nella S14, Capitolo 2, la pendenza di una retta era la stessa per ogni coppia di punti. Per $y = x^2$ la pendenza $2x + h$ dipende dai punti: il grafico non è una retta. L'analisi del N1 studia questo rapporto quando $h$ tende a 0.

## Risolvere $f(x) = c$

Una domanda sui valori va dall'input all'output. La domanda inversa va dall'output agli input: per quali $x$ è $f(x) = c$?

::: example ex:dom-solve
Sia $f(x) = x^2 - 2x$. Quali input danno il valore 3? Risolviamo $x^2 - 2x = 3$, cioè $x^2 - 2x - 3 = 0$, oppure $(x - 3)(x + 1) = 0$. La proprietà del prodotto nullo della S15, Capitolo 6, dà $x = 3$ oppure $x = -1$. Questo è coerente con l'@ex:dom-values. Quali input danno $-2$? L'equazione $x^2 - 2x + 2 = 0$ ha discriminante $4 - 8 < 0$, quindi nessun input dà $-2$.
:::

La domanda inversa può non avere risposta, averne una o averne molte. Non è un difetto: la definizione di funzione richiede un output per ogni input, non un input per ogni output.

## Funzioni a parole

Una funzione non ha bisogno di una formula. La sua regola può essere una frase, purché la frase dia esattamente un output per ogni input.

::: example ex:dom-divisors
Per ogni intero positivo $n$, sia $d(n)$ il numero dei divisori positivi di $n$. I divisori di 12 sono 1, 2, 3, 4, 6 e 12, quindi $d(12) = 6$. Inoltre $d(1) = 1$, $d(7) = 2$ e $d(9) = 3$. Il dominio è l'insieme dei numeri interi positivi. Il valore $d(n) = 2$ significa che $n$ è un numero primo. Nessuna formula semplice dà $d(n)$, ma la frase è una regola completa.
:::

::: example ex:dom-fare
Un taxi applica 10 all'avvio e 2 per ogni chilometro o frazione di chilometro. Una corsa di 3 km costa $10 + 2 \cdot 3 = 16$. Una corsa di 3,2 km conta come 4 chilometri avviati e costa 18. La tariffa è una funzione della distanza. La sua regola è una frase con la parola «avviato». Il Capitolo 4 scrive regole di questo tipo con la funzione parte intera.
:::

::: check chk:dom-notation
1. Sia $g(x) = 3 - x^2$. Calcola $g(2)$, $g(-2)$, $g(0.5)$ e $g(a - 1)$.
2. Per $f(x) = 2x + 5$, confronta $f(1 + 4)$ con $f(1) + f(4)$. Spiega la differenza con la @prop:dom-additive.
3. Per $f(x) = 3x^2$ e $h \ne 0$, semplifica $\frac{f(x + h) - f(x)}{h}$.
4. Per $g(x) = 3 - x^2$, quali input danno il valore $-6$? Quali danno il valore 4?
:::
