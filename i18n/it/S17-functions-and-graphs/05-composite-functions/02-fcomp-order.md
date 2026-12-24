---
title: "L'ordine delle macchine"
source: content/S17-functions-and-graphs/05-composite-functions/02-fcomp-order.md
source_hash: "5e03cafc"
translator: agent
reviewed_by: ""
---

Infila le calze e poi le scarpe. L'altro ordine dà un risultato diverso. Le macchine in fila si comportano allo stesso modo: in generale, $g \circ f$ e $f \circ g$ sono funzioni diverse. In questa sezione vediamo quanto conta l'ordine e quando invece non conta.

## L'ordine conta

Nell'@ex:fcomp-formulas le funzioni $f(x) = x + 3$ e $g(x) = x^2$ hanno dato $(g \circ f)(x) = (x + 3)^2$ e $(f \circ g)(x) = x^2 + 3$. Sono funzioni diverse. La @fig:fcomp-order mostra i loro grafici. Il primo grafico è la parabola $y = x^2$ traslata di 3 unità a sinistra. Il secondo è la stessa parabola traslata di 3 unità verso l'alto.

::: figure fig:fcomp-order {fig=s17-fcomp-order width=0.7}
I grafici di $y = (x + 3)^2$ (tratto pieno) e di $y = x^2 + 3$ (tratteggiato). Si incontrano in un punto, $(-1, 4)$.
:::

Le due funzioni coincidono in un solo ingresso. L'equazione $(x + 3)^2 = x^2 + 3$ dà $x^2 + 6x + 9 = x^2 + 3$, quindi $6x = -6$ e $x = -1$. In entrambi i casi il valore è 4. Due funzioni sono uguali soltanto se hanno lo stesso dominio e lo stesso valore per ogni ingresso. Un valore comune non basta.

A volte l'ordine non conta. Due macchine che sommano numeri commutano: sommare 2 e poi 5 dà lo stesso risultato di sommare 5 e poi 2. Per le funzioni lineari possiamo stabilire esattamente quando l'ordine non conta.

::: proposition prop:fcomp-linear-commute (Quando le funzioni lineari commutano)
Siano $f(x) = ax + b$ e $g(x) = cx + d$. Allora $f \circ g = g \circ f$ esattamente quando $b(c - 1) = d(a - 1)$.
:::

::: proof
Per ogni $x$,
$$ (f \circ g)(x) = a(cx + d) + b = acx + ad + b, \qquad (g \circ f)(x) = c(ax + b) + d = acx + bc + d. $$
Entrambe le funzioni hanno dominio $\mathbb{R}$ e i coefficienti di $x$ sono uguali. Quindi le funzioni sono uguali esattamente quando $ad + b = bc + d$. Questa equazione equivale a $b - bc = d - ad$, cioè $b(1 - c) = d(1 - a)$. Moltiplicando entrambi i membri per $-1$ si ottiene $b(c - 1) = d(a - 1)$.
:::

Ne seguono tre casi. Le due macchine $x + b$ e $x + d$ commutano, perché con $a = c = 1$ entrambi i membri valgono 0. Le due macchine $ax$ e $cx$ commutano, perché $b = d = 0$. Le macchine $x + 1$ e $2x$ non commutano: qui $a = 1$, $b = 1$, $c = 2$ e $d = 0$, quindi il membro di sinistra è 1 e quello destro è 0. Infatti $2x + 1 \ne 2(x + 1)$.

::: example ex:fcomp-commute (Trovare la compagna)
Trova tutti i numeri $d$ tali che $f(x) = 3x - 4$ e $g(x) = 5x + d$ commutino.

Per la @prop:fcomp-linear-commute con $a = 3$, $b = -4$ e $c = 5$, la condizione è $-4 \cdot 4 = d \cdot 2$, quindi $d = -8$. Verifica: $f(g(x)) = 3(5x - 8) - 4 = 15x - 28$ e $g(f(x)) = 5(3x - 4) - 8 = 15x - 28$.
:::

## Tre macchine in fila

Con tre funzioni $f$, $g$ e $h$ possiamo comporne in due modi. Possiamo formare prima $g \circ f$ e poi applicare $h$. Oppure possiamo formare prima $h \circ g$ e applicarla dopo $f$. Entrambi i modi danno la stessa funzione.

::: theorem thm:fcomp-assoc (Legge associativa)
Siano $f$, $g$ e $h$ funzioni. Allora $h \circ (g \circ f) = (h \circ g) \circ f$.
:::

::: proof
Dimostriamo che le due funzioni hanno lo stesso dominio e gli stessi valori.

Un numero $x$ appartiene al dominio di $h \circ (g \circ f)$ esattamente quando $x$ appartiene al dominio di $g \circ f$ e $(g \circ f)(x)$ appartiene al dominio di $h$. Per la @def:fcomp-composition, questo significa tre cose: $x$ appartiene al dominio di $f$, $f(x)$ appartiene al dominio di $g$ e $g(f(x))$ appartiene al dominio di $h$.

Un numero $x$ appartiene al dominio di $(h \circ g) \circ f$ esattamente quando $x$ appartiene al dominio di $f$ e $f(x)$ appartiene al dominio di $h \circ g$. La seconda condizione significa che $f(x)$ appartiene al dominio di $g$ e $g(f(x))$ appartiene al dominio di $h$. Sono le stesse tre condizioni, quindi i domini sono uguali.

Per ogni $x$ in questo dominio,
$$ \big(h \circ (g \circ f)\big)(x) = h\Big(g\big(f(x)\big)\Big) = \big((h \circ g) \circ f\big)(x). $$
Quindi le due funzioni sono uguali.
:::

Grazie al @thm:fcomp-assoc scriviamo $h \circ g \circ f$ senza parentesi. Significa: prima $f$, poi $g$, poi $h$. Allo stesso modo, una fila di quattro o più macchine non richiede parentesi.

La funzione $\mathrm{id}(x) = x$ con dominio $\mathbb{R}$ è la funzione identità. Restituisce ogni ingresso senza modificarlo. Per ogni funzione $f$ vale $f \circ \mathrm{id} = f$ e $\mathrm{id} \circ f = f$. L'identità ha per la composizione lo stesso ruolo del numero 1 per la moltiplicazione. Sarà importante nel Capitolo 6.

## Composizione e simmetria

Nell'@exr:eo-compose del Capitolo 3 dimostri che $f \circ g$ è pari quando la funzione interna $g$ è pari, qualunque sia la funzione esterna $f$. Il motivo è breve: $(f \circ g)(-x) = f(g(-x)) = f(g(x))$. Mostri anche che la composizione di due funzioni dispari è una funzione dispari. Per esempio, $\sqrt{x^2 + 1}$ è pari, poiché la sua funzione interna $x^2 + 1$ è pari. La funzione $(x^3 - x)^3$ è dispari, poiché è la composizione delle funzioni dispari $u^3$ e $x^3 - x$.

::: pitfall pit:fcomp-order (Leggere da destra a sinistra)
In $g \circ f$ la funzione a destra agisce per prima. Un errore comune consiste nel leggere $g \circ f$ da sinistra a destra, come «prima $g$, poi $f$». Per evitarlo, scrivi il valore: $(g \circ f)(x) = g(f(x))$. Le parentesi più interne agiscono per prime.
:::

::: check chk:fcomp-order
1. Siano $f(x) = 2x$ e $g(x) = x - 3$. Trova le formule di $f \circ g$ e $g \circ f$. Per quali $x$ coincidono?
2. Le funzioni $f(x) = 4x + 3$ e $g(x) = -2x - 3$ commutano?
3. Siano $f(x) = x + 1$, $g(x) = x^2$ e $h(x) = \frac1x$. Trova una formula per $h \circ g \circ f$ e per $f \circ g \circ h$.
:::
