---
title: Polinomi
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/02-poly-polynomials.md
source_hash: "f6105e73"
translator: agent
reviewed_by: ""
---

Torniamo alla scatola dell'introduzione. Il suo volume è $V = x(30 - 2x)(20 - 2x)$ cm³ e nella Sezione 4 dimostriamo che questo prodotto vale $4x^3 - 100x^2 + 600x$. La seconda forma è una somma di tre [[monomial|monomi]]. Per ogni taglio $x$ possiamo calcolare il volume con una qualsiasi delle due forme. La tabella dà i volumi per i numeri interi $x$ da 0 a 10.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $V$ | 0 | 504 | 832 | 1008 | 1056 | 1000 | 864 | 672 | 448 | 216 | 0 |

Il volume cresce da 0, ha il suo massimo vicino a $x = 4$ e poi torna a 0 in $x = 10$. La @fig:poly-volume mostra i punti della tabella e la curva che li attraversa. Il taglio migliore è un po' inferiore a 4 cm: per $x = 3.9$ il volume è circa $1056.3$ cm³, un po' più di $1056$. Per trovare esattamente il taglio migliore serve l'analisi, che arriva in un volume successivo. Per i polinomi di grado 2, nel Capitolo 10 si trova il valore massimo usando solo l'algebra.

::: figure fig:poly-volume {fig=s15-poly-volume width=0.85}
Il volume $V = 4x^3 - 100x^2 + 600x$ della scatola per $0 \le x \le 10$. I punti sono i valori della tabella. Il punto più alto è in $x = 4$; la curva ha il massimo un po' più a sinistra, vicino a $x = 3.9$.
:::

## Polinomi

::: definition def:poly-polynomial (Polinomio)
Un **polinomio** nella lettera $x$ è una somma di monomi in $x$. I monomi sono i *termini* del polinomio. Un singolo monomio è un polinomio con un solo termine.
:::

Quindi $4x^3 - 100x^2 + 600x$, $x^2 + 1$, $\frac{1}{2}x - 3$, $5x^4$ e il numero 7 sono polinomi. Una differenza come $x^2 - 3x$ è comunque una somma: $x^2 - 3x = x^2 + (-3x)$. Perciò il segno davanti a un termine appartiene al termine stesso. I termini di $x^2 - 3x + 2$ sono $x^2$, $-3x$ e $2$.

::: example ex:poly-not-polynomial
Queste espressioni non sono polinomi.

(a) $x^2 + \dfrac{1}{x}$. Il termine $\frac{1}{x} = x^{-1}$ non è un monomio.

(b) $\sqrt{x} + 1$. Il termine $\sqrt{x}$ non è un monomio (@ex:poly-not-monomial).

Invece $\frac{x^2 + 2x}{3} = \frac{1}{3}x^2 + \frac{2}{3}x$ è un polinomio. Una divisione per un numero è una moltiplicazione per un numero. Una lettera al denominatore, invece, non è ammessa.
:::

La @fig:poly-tiles mostra un polinomio con le tessere. Un quadrato grande di lato $x$ ha area $x^2$, una striscia lunga $x$ per 1 ha area $x$ e un quadratino ha area 1. Due quadrati grandi, tre strisce lunghe e un quadratino rappresentano $2x^2 + 3x + 1$.

::: figure fig:poly-tiles {fig=s15-poly-tiles width=0.8}
Tessere per il polinomio $2x^2 + 3x + 1$: due quadrati $x$ per $x$, tre strisce $x$ per 1 e un quadrato 1 per 1. Le tessere dello stesso tipo rappresentano termini simili.
:::

## Forma normale, grado e coefficiente direttore

Un polinomio può avere forme diverse. Le forme $3x + x^2 - x + 4$ e $x^2 + 2x + 4$ sono uguali per ogni $x$, ma la seconda è più breve e più facile da leggere. Scegliamo allora una forma sola per tutti.

::: definition def:poly-standard-form (Forma normale)
Un polinomio in $x$ è in **forma normale** quando ha al massimo un termine per ogni potenza di $x$ e nessun termine con coefficiente 0. Inoltre i termini sono disposti in ordine di potenze di $x$ decrescenti. Un polinomio in forma normale si scrive quindi
$$ a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0, $$
con $a_n \ne 0$, dove alcuni degli altri coefficienti $a_{n-1}, \ldots, a_0$ possono essere 0 e in tal caso si omettono.
:::

Per portare un polinomio in forma normale si riducono i termini simili, si tolgono i termini con coefficiente 0 e si mettono in ordine gli altri. I numerini in $a_n, \ldots, a_0$ sono etichette: $a_k$ è il coefficiente di $x^k$.

::: example ex:poly-standard-form
(a) $3x + x^2 - x + 4 = x^2 + (3 - 1)x + 4 = x^2 + 2x + 4$.

(b) $5 - 2x^3 + 7x - x^2 + 2x^3 = -x^2 + 7x + 5$. La somma di $-2x^3$ e $2x^3$ è 0, quindi nella forma normale non c'è alcun termine in $x^3$.

(c) $x^4 - 1$ è in forma normale. I coefficienti di $x^3$, $x^2$ e $x$ sono 0, per cui non scriviamo questi termini.

(d) $2x - x^2$ non è in forma normale, perché le potenze non sono decrescenti. La sua forma normale è $-x^2 + 2x$.
:::

::: definition def:poly-degree (Grado di un polinomio)
Sia $p$ un polinomio diverso da 0. Scrivi $p$ in forma normale $a_nx^n + \cdots + a_1x + a_0$ con $a_n \ne 0$. Il **grado del polinomio** $p$ è $n$, il più grande esponente tra i suoi termini. Il termine $a_nx^n$ è il *termine principale*, il numero $a_n$ è il **coefficiente direttore** e $a_0$ è il *termine noto*. Il polinomio 0 non ha grado.
:::

Per $V = 4x^3 - 100x^2 + 600x$ il grado è 3, il termine principale è $4x^3$, il coefficiente direttore è 4 e il termine noto è 0. Per $-x^2 + 7x + 5$ il grado è 2 e il coefficiente direttore è $-1$.

::: pitfall pit:poly-degree-first
Trova il grado solo dopo aver scritto il polinomio in forma normale. Il polinomio $x^3 + 2x - x^3$ sembra avere grado 3, ma la sua forma normale è $2x$, quindi il suo grado è 1. Il polinomio $(x + 1) - (x - 1)$ è il numero 2, quindi il suo grado è 0.
:::

I polinomi di grado piccolo hanno un nome. Un polinomio di grado 0 è un numero diverso da 0, una *costante*. Un polinomio di grado 1, $ax + b$ con $a \ne 0$, è *lineare*. Un polinomio di grado 3 è *cubico*, cioè di terzo grado. Il grado 2 è quello principale di questo libro.

::: definition def:poly-quadratic (Polinomio di secondo grado)
Un **polinomio di secondo grado** in $x$ è un polinomio di grado 2. In forma normale si scrive
$$ ax^2 + bx + c, \qquad a \ne 0. $$
:::

Quindi $x^2$, $2x^2 - 3x + 1$, $-x^2 + 4$ e $\frac{1}{2}x^2 + x$ sono polinomi di secondo grado. Il polinomio $0x^2 + 3x + 1 = 3x + 1$ non è di secondo grado: è lineare. Ecco perché nella definizione c'è la condizione $a \ne 0$. Il nome viene dal latino *quadratus*, «quadrato», perché $x^2$ è l'area di un quadrato di lato $x$.

::: example ex:poly-names
| Polinomio | Forma normale | Grado | Coefficiente direttore | Termine noto | Nome |
| --- | --- | --- | --- | --- | --- |
| $5 - 2x$ | $-2x + 5$ | 1 | $-2$ | 5 | lineare |
| $x(x + 3)$ | $x^2 + 3x$ | 2 | 1 | 0 | di secondo grado |
| $3 - x^2 + x^3$ | $x^3 - x^2 + 3$ | 3 | 1 | 3 | cubico |
| $\frac{1}{2}$ | $\frac{1}{2}$ | 0 | $\frac{1}{2}$ | $\frac{1}{2}$ | costante |

Per $x(x + 3)$ abbiamo usato la proprietà distributiva per ottenere la forma normale. La Sezione 4 mostra come moltiplicare due polinomi qualsiasi.
:::

## Valori di un polinomio

Spesso diamo un nome a un polinomio, per esempio $p$, e scriviamo $p(x)$ per ricordare la sua lettera. Per un numero $r$, il numero $p(r)$ è il *valore* di $p$ in $r$: metti $r$ al posto di ogni $x$ e calcola. Per $p(x) = x^2 - 3x + 2$,
$$ p(0) = 2, \quad p(1) = 1 - 3 + 2 = 0, \quad p(-2) = 4 + 6 + 2 = 12, \quad p\!\left(\tfrac{1}{2}\right) = \tfrac{1}{4} - \tfrac{3}{2} + 2 = \tfrac{3}{4}. $$
Il termine noto è sempre il valore in 0: $p(0) = a_0$, perché tutti gli altri termini hanno come fattore $x$.

Per un polinomio lungo c'è un modo veloce di calcolare un valore. Raccogli la $x$ più volte:
$$ 4x^3 - 100x^2 + 600x = \left((4x - 100)x + 600\right)x. $$
Per trovare $V(3)$ parti da 4, moltiplica per 3 e aggiungi $-100$, moltiplica per 3 e aggiungi 600, poi moltiplica per 3:
$$ 4 \cdot 3 - 100 = -88, \quad -88 \cdot 3 + 600 = 336, \quad 336 \cdot 3 = 1008. $$
Bastano così tre moltiplicazioni. Si chiama schema di Horner e i computer lo usano per i polinomi di grado elevato.

::: example ex:poly-value
Sia $p(x) = 2x^3 - 5x^2 + x - 4$. Per trovare $p(3)$ con la forma annidata $\left((2x - 5)x + 1\right)x - 4$:
$$ 2 \cdot 3 - 5 = 1, \quad 1 \cdot 3 + 1 = 4, \quad 4 \cdot 3 - 4 = 8. $$
Quindi $p(3) = 8$. Il modo abituale dà lo stesso risultato: $54 - 45 + 3 - 4 = 8$.
:::

::: pitfall pit:poly-negative-value
Quando sostituisci un numero negativo in un polinomio, usa le parentesi. Per $p(x) = x^2 - 3x + 2$ e $x = -2$ scrivi $p(-2) = (-2)^2 - 3(-2) + 2 = 4 + 6 + 2 = 12$. Senza parentesi, $-2^2$ significa $-(2^2) = -4$, che qui è sbagliato.
:::

## Polinomi uguali

Due polinomi in forma normale con gli stessi coefficienti hanno lo stesso valore per ogni numero. Vale anche il viceversa? Se due polinomi hanno lo stesso valore per ogni numero, hanno gli stessi coefficienti?

Per i polinomi lineari la risposta è sì. Supponi che $ax + b$ e $cx + d$ abbiano lo stesso valore per ogni $x$. Con $x = 0$ si ottiene $b = d$. Con $x = 1$ si ottiene $a + b = c + d$, e quindi $a = c$. Nel Capitolo 6 dimostriamo che un'equazione di secondo grado ha al massimo due soluzioni, e da questo segue che la risposta è sì anche per i polinomi di secondo grado (@exr:poly-equal-quadratic). La risposta è sì per tutti i polinomi, ma in questo libro non dimostriamo il caso generale.

Possiamo quindi confrontare i coefficienti. Se $ax^2 + bx + c = 2x^2 - 5$ per ogni $x$, allora $a = 2$, $b = 0$ e $c = -5$.

::: check chk:poly-polynomials
1. Scrivi $4 - x + 3x^2 - 2x^2 + x$ in forma normale. Scrivi il suo grado, il suo coefficiente direttore e il suo termine noto.
2. $\frac{x^2 - 4}{2}$ è un polinomio? $\frac{2}{x^2 - 4}$ è un polinomio?
3. Per quali valori di $k$ il polinomio $(k - 1)x^2 + 3x - 2$ è di secondo grado?
4. Sia $p(x) = x^3 - 2x + 5$. Calcola $p(0)$, $p(2)$ e $p(-1)$.
:::
