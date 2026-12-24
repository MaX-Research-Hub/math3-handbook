---
title: "Trovare l'immagine"
source: content/S17-functions-and-graphs/01-function-machine/05-dom-range.md
source_hash: "cc0e83e6"
translator: agent
reviewed_by: ""
---

Il dominio chiede quali ingressi una funzione accetta. L'immagine chiede quali uscite dà. Il dominio di solito si ricava subito dalla formula. L'immagine richiede più lavoro, perché dobbiamo decidere per ogni numero $y$ se qualche ingresso lo dà. In questa sezione troviamo immagini con l'algebra e dimostriamo che le nostre risposte sono complete.

## L'immagine come insieme di equazioni risolvibili

Per la @def:dom-range, un numero $y$ appartiene all'immagine di $f$ quando $f(x) = y$ per almeno un $x$ nel dominio. Quindi l'immagine è l'insieme dei numeri $y$ per cui l'equazione $f(x) = y$ ha una soluzione nel dominio.

Questo dà un metodo in due parti.

1. Dimostra che ogni valore $f(x)$ appartiene a un insieme $R$. Questa è un'affermazione su tutti gli ingressi.
2. Dimostra che ogni $y$ in $R$ è un valore: risolvi $f(x) = y$ e controlla che la soluzione appartenga al dominio.

Allora l'immagine è esattamente $R$. La Parte 1 da sola dà solo «l'immagine è una parte di $R$». La Parte 2 da sola dà solo «$R$ è una parte dell'immagine». Una risposta completa richiede entrambe.

::: example ex:dom-range-interval
Trova l'immagine di $f(x) = 2x + 3$ con dominio $[0, 4]$.

Parte 1. Sia $0 \le x \le 4$. Allora $0 \le 2x \le 8$ e $3 \le 2x + 3 \le 11$. Quindi ogni valore appartiene a $[3, 11]$.

Parte 2. Sia $3 \le y \le 11$. L'equazione $2x + 3 = y$ ha soluzione $x = \frac{y - 3}{2}$. Da $0 \le y - 3 \le 8$ si ottiene $0 \le x \le 4$, quindi $x$ appartiene al dominio.

L'immagine è $[3, 11]$.
:::

::: example ex:dom-range-square
Trova l'immagine di $f(x) = x^2$ su $\mathbb{R}$.

Parte 1. Un quadrato non è mai negativo, quindi ogni valore appartiene a $[0, \infty)$. Parte 2. Sia $y \ge 0$. Allora $x = \sqrt{y}$ è un numero reale e $f(\sqrt{y}) = y$. Quindi l'immagine è $[0, \infty)$.
:::

## Immagini delle funzioni di secondo grado

Per una funzione di secondo grado, la forma canonica di S15, Capitolo 9, dà l'immagine (@def:par-vertex-form).

::: proposition prop:dom-quadratic-range (L'immagine di una funzione di secondo grado)
Sia $f(x) = a(x - p)^2 + q$ con $a \ne 0$, su dominio $\mathbb{R}$. Se $a > 0$, l'immagine di $f$ è $[q, \infty)$. Se $a < 0$, l'immagine è $(-\infty, q]$.
:::

::: proof
Sia $a > 0$. Parte 1: $(x - p)^2 \ge 0$, quindi $a(x - p)^2 \ge 0$ e $f(x) \ge q$. Parte 2: sia $y \ge q$. Allora $\frac{y - q}{a} \ge 0$ e $x = p + \sqrt{\frac{y - q}{a}}$ è un numero reale con
$$ f(x) = a \cdot \frac{y - q}{a} + q = y. $$
Quindi l'immagine è $[q, \infty)$. Per $a < 0$ gli stessi passi valgono con le disuguaglianze invertite: $a(x - p)^2 \le 0$, quindi $f(x) \le q$, e per $y \le q$ il numero $\frac{y - q}{a}$ è di nuovo almeno 0.
:::

::: example ex:dom-range-vertex
La funzione $f(x) = x^2 - 4x + 5$ su $\mathbb{R}$ ha forma canonica $(x - 2)^2 + 1$. Per la @prop:dom-quadratic-range la sua immagine è $[1, \infty)$. Il valore minimo 1 si ha in $x = 2$.
:::

Su un dominio più piccolo l'immagine è più piccola, e il vertice conta ancora.

::: example ex:dom-range-on-interval
Trova l'immagine di $f(x) = (x - 2)^2 + 1$ con dominio $[0, 5]$ (@fig:dom-range, pannello (a)).

Parte 1. Per $0 \le x \le 5$ si ha $-2 \le x - 2 \le 3$, quindi $0 \le (x - 2)^2 \le 9$. Per il limite superiore: se $x - 2 \ge 0$ allora $(x - 2)^2 \le 3^2$, e se $x - 2 < 0$ allora $(x - 2)^2 = (2 - x)^2 \le 2^2$. Quindi $1 \le f(x) \le 10$.

Parte 2. Sia $1 \le y \le 10$. Allora $x = 2 + \sqrt{y - 1}$ soddisfa $f(x) = y$, e $2 \le x \le 2 + 3 = 5$. Quindi $x$ appartiene al dominio. L'immagine è $[1, 10]$.
:::

::: figure fig:dom-range {fig=s17-dom-range width=1}
L'immagine come ombra del grafico sull'asse $y$. (a) $f(x) = (x - 2)^2 + 1$ su $[0, 5]$: i valori agli estremi sono 5 e 10, ma l'immagine è $[1, 10]$, per via del vertice $(2, 1)$. (b) $f(x) = \frac{x}{x^2 + 1}$ su $\mathbb{R}$: il grafico resta tra le rette tratteggiate $y = -\frac12$ e $y = \frac12$ e le tocca in $x = -1$ e $x = 1$.
:::

::: pitfall pit:dom-range-ends (Gli estremi non bastano)
Per un dominio $[a, b]$, l'immagine non è sempre l'intervallo da $f(a)$ a $f(b)$. Nell'@ex:dom-range-on-interval, $f(0) = 5$ e $f(5) = 10$, ma l'immagine $[1, 10]$ contiene anche i valori da 1 a 5. Guarda anche dentro l'intervallo: per una parabola, guarda il vertice.
:::

## Risolvere rispetto all'ingresso

Per molte regole, la Parte 2 è il lavoro principale. Risolviamo $f(x) = y$ rispetto a $x$ e vediamo per quali $y$ esiste una soluzione.

::: example ex:dom-range-fraction
Trova l'immagine di $f(x) = \frac{x + 1}{x - 2}$ sul suo dominio naturale, tutti i reali $x \ne 2$.

Sia $y$ un numero e risolvi $\frac{x + 1}{x - 2} = y$ rispetto a $x \ne 2$. Moltiplica per $x - 2$:
$$ x + 1 = yx - 2y, \qquad x - yx = -2y - 1, \qquad x(1 - y) = -(2y + 1). $$
Se $y = 1$, l'ultima equazione diventa $0 = -3$. Non ha soluzioni, quindi 1 non appartiene all'immagine. Se $y \ne 1$, allora $x = \frac{2y + 1}{y - 1}$. Questo $x$ appartiene al dominio? Supponi che $\frac{2y + 1}{y - 1} = 2$. Allora $2y + 1 = 2y - 2$, quindi $1 = -2$, il che è falso. Quindi $x \ne 2$ e $f(x) = y$. L'immagine è l'insieme di tutti i numeri reali tranne 1, cioè $(-\infty, 1) \cup (1, \infty)$.
:::

Il valore 1 che manca ha un significato nel grafico. Per $x$ grande la frazione $\frac{x + 1}{x - 2}$ si avvicina a 1, ma non vale mai 1. Il Capitolo 11 chiama la retta $y = 1$ asintoto orizzontale.

L'esempio successivo usa il discriminante di S15, Capitolo 8, (@thm:qf-discriminant) per decidere quando l'equazione ha una soluzione.

::: proposition prop:dom-range-discriminant (Un'immagine dal discriminante)
L'immagine di $f(x) = \frac{x}{x^2 + 1}$ su $\mathbb{R}$ è $\left[-\frac12, \frac12\right]$. Il valore $\frac12$ si ha solo in $x = 1$, e $-\frac12$ solo in $x = -1$.
:::

::: proof
Il denominatore non è mai 0, quindi il dominio è $\mathbb{R}$. Sia $y$ un numero. L'equazione $\frac{x}{x^2 + 1} = y$ equivale a $x = y(x^2 + 1)$, cioè
$$ yx^2 - x + y = 0. $$
Se $y = 0$, l'equazione dà $x = 0$, quindi 0 appartiene all'immagine. Se $y \ne 0$, è un'equazione di secondo grado con discriminante $D = 1 - 4y^2$. Ha una soluzione reale esattamente quando $D \ge 0$, cioè quando $4y^2 - 1 \le 0$. Ora $4y^2 - 1 = 4\left(y + \frac12\right)\left(y - \frac12\right)$, e la @prop:dom-two-factors mostra che questo è minore o uguale a 0 esattamente quando $-\frac12 \le y \le \frac12$. Quindi l'immagine è $\left[-\frac12, \frac12\right]$.

Per $y = \frac12$ si ha $D = 0$, e l'equazione $\frac12 x^2 - x + \frac12 = 0$, cioè $(x - 1)^2 = 0$, ha l'unica soluzione $x = 1$. Allo stesso modo $y = -\frac12$ dà solo $x = -1$.
:::

Quindi $\frac12$ è il valore massimo di $\frac{x}{x^2 + 1}$ e $-\frac12$ è il valore minimo. Il pannello (b) della @fig:dom-range li mostra. Il metodo dimostra il valore massimo senza grafico e senza analisi.

::: example ex:dom-range-root
Trova l'immagine di $g(x) = \sqrt{3 - x}$ sul suo dominio naturale $(-\infty, 3]$.

Parte 1. Una radice quadrata non è mai negativa, quindi $g(x) \ge 0$. Parte 2. Sia $y \ge 0$. Risolvi $\sqrt{3 - x} = y$: eleva al quadrato entrambi i membri per ottenere $3 - x = y^2$, quindi $x = 3 - y^2$. Allora $x \le 3$ e $g(x) = \sqrt{y^2} = y$, perché $y \ge 0$. L'immagine è $[0, \infty)$.
:::

Nella Parte 2 abbiamo elevato al quadrato un'equazione. Elevare al quadrato può aggiungere soluzioni false (S15, Capitolo 2), quindi alla fine abbiamo controllato $g(x) = y$. Il controllo ha usato $y \ge 0$.

::: check chk:dom-range
1. Trova l'immagine di $f(x) = 5 - 3x$ con dominio $[-1, 2]$.
2. Trova l'immagine di $f(x) = -2(x + 1)^2 + 7$ su $\mathbb{R}$ e di $f(x) = x^2 + 6x$ su $\mathbb{R}$.
3. Trova l'immagine di $f(x) = x^2$ con dominio $[-1, 3]$.
4. Trova l'immagine di $f(x) = \frac{2x}{x + 3}$ sul suo dominio naturale.
:::
