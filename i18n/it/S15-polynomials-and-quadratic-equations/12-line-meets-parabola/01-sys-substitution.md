---
title: "Sostituzione"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/01-sys-substitution.md
source_hash: "0d8a9ead"
translator: agent
reviewed_by: ""
---

In S14 hai risolto sistemi come $y = 2x + 1$ e $x + y = 7$. Tutte e due le equazioni erano di primo grado, e il loro grafico era una retta. Ora teniamo un'equazione di primo grado e prendiamo l'altra di secondo grado.

## Sistemi con un'equazione di secondo grado

::: definition def:sys-linear-quadratic (Sistema di secondo grado)
Un **sistema di secondo grado** è un sistema di due equazioni nelle incognite $x$ e $y$, in cui un'equazione è di primo grado e l'altra è di secondo grado. Una soluzione del sistema è una coppia $(x, y)$ che soddisfa entrambe le equazioni.
:::

Un'equazione di primo grado ha la forma $px + qy = r$ con $p$ e $q$ non entrambi nulli. Un'equazione di secondo grado in $x$ e $y$ contiene termini come $x^2$, $xy$ o $y^2$, e nessun termine di grado superiore. Esempi sono $y = x^2 - 3$, $xy = 8$ e $x^2 + y^2 = 13$.

Ogni soluzione $(x, y)$ è un punto del piano. Un punto è soluzione esattamente quando appartiene a entrambi i grafici. Quindi un sistema $y = mx + n$, $y = ax^2 + bx + c$ chiede i punti comuni di una retta e di una parabola.

## Il metodo

Il metodo è il metodo di sostituzione di S14, Capitolo 7.

1. Dall'equazione di primo grado, ricava un'incognita in funzione dell'altra, per esempio $y = mx + n$.
2. Sostituisci questa espressione nell'equazione di secondo grado. Il risultato è un'equazione in una sola incognita, di grado al massimo 2.
3. Risolvi questa equazione.
4. Per ogni radice, calcola l'altra incognita dall'equazione di primo grado del passo 1.
5. Verifica ogni coppia in entrambe le equazioni del sistema.

Il passo 2 è corretto in entrambe le direzioni. Supponi che $(x, y)$ soddisfi il sistema. Allora $y = mx + n$, quindi l'equazione del passo 2 è verificata da $x$. Viceversa, supponi che $x$ soddisfi l'equazione del passo 2 e poni $y = mx + n$. Allora la coppia $(x, y)$ soddisfa l'equazione di primo grado, e quella di secondo grado è verificata perché è l'equazione del passo 2. Quindi le soluzioni del sistema sono esattamente le coppie del passo 4. La verifica del passo 5 serve a trovare errori di calcolo; non elimina soluzioni.

::: example ex:sys-first
Risolvi il sistema $y = x^2$, $y = x + 2$.

Sostituisci $y = x + 2$ nella prima equazione: $x + 2 = x^2$, cioè $x^2 - x - 2 = 0$. Scomponendo otteniamo $(x - 2)(x + 1) = 0$, quindi $x = 2$ oppure $x = -1$. Da $y = x + 2$ si ricava $y = 4$ e $y = 1$. Le soluzioni sono $(2, 4)$ e $(-1, 1)$.

Verifica: $4 = 2^2$ e $4 = 2 + 2$; $1 = (-1)^2$ e $1 = -1 + 2$. La @fig:sys-substitution mostra i due punti comuni della retta e della parabola.
:::

::: figure fig:sys-substitution {fig=s15-sys-substitution width=0.8}
La parabola $y = x^2$ e la retta $y = x + 2$ si incontrano in $(-1, 1)$ e $(2, 4)$. Le radici $-1$ e $2$ di $x^2 - x - 2 = 0$ sono le ascisse dei punti comuni.
:::

Le radici dell'equazione del passo 3 sono le ascisse dei punti comuni. L'espressione $x^2 - x - 2$ è la differenza $x^2 - (x + 2)$, cioè l'altezza della parabola sopra la retta. È positiva dove la parabola sta sopra la retta, negativa dove sta sotto, e vale 0 nei punti comuni.

::: example ex:sys-circle
Risolvi il sistema $x - y = 1$, $x^2 + y^2 = 13$.

Dalla prima equazione, $y = x - 1$. Allora
$$ x^2 + (x - 1)^2 = 13, \qquad 2x^2 - 2x + 1 = 13, \qquad x^2 - x - 6 = 0. $$
Quindi $(x - 3)(x + 2) = 0$, e $x = 3$ oppure $x = -2$. Poi $y = x - 1$ dà $y = 2$ e $y = -3$. Le soluzioni sono $(3, 2)$ e $(-2, -3)$. Verifica: $9 + 4 = 13$ e $4 + 9 = 13$.
:::

Il grafico di $x^2 + y^2 = 13$ non è una parabola. Per il teorema di Pitagora (S12, Capitolo 9), la distanza dell'origine dal punto $(x, y)$ è $\sqrt{x^2 + y^2}$. Quindi l'equazione dice che questa distanza è $\sqrt{13}$, e il suo grafico è la circonferenza di centro $(0, 0)$ e raggio $\sqrt{13}$. Nella Sezione 4 incontreremo di nuovo queste circonferenze.

::: example ex:sys-product
Risolvi il sistema $x + 2y = 11$, $xy = 15$.

Qui è più comodo ricavare $x$ in funzione di $y$: $x = 11 - 2y$. Allora $(11 - 2y)y = 15$, cioè $2y^2 - 11y + 15 = 0$. Il discriminante è $121 - 120 = 1$, quindi $y = \frac{11 \pm 1}{4}$, cioè $y = 3$ oppure $y = \frac52$. Da $x = 11 - 2y$ si ottiene $x = 5$ e $x = 6$. Le soluzioni sono $(5, 3)$ e $\left(6, \frac52\right)$. Verifica: $5 \cdot 3 = 15$ e $6 \cdot \frac52 = 15$.
:::

::: pitfall pit:sys-wrong-equation (L'altra incognita dall'equazione sbagliata)
Nell'@ex:sys-circle, uno studente trova $x = 3$ e poi calcola $y$ da $x^2 + y^2 = 13$. Si ottiene $y^2 = 4$, quindi $y = 2$ oppure $y = -2$. Ma $(3, -2)$ non è soluzione, perché $3 - (-2) = 5 \ne 1$. Calcola sempre l'altra incognita dall'equazione di primo grado. Quindi ogni radice dà esattamente una coppia.
:::

## Un problema con una condizione

In un problema reale, le equazioni sono spesso accompagnate da condizioni come $x \ge 0$. Allora una soluzione del sistema può essere una risposta sbagliata al problema.

::: example ex:sys-ball
Nel problema all'inizio del capitolo, la palla segue la traiettoria $y = 2 + x - 0.1x^2$, e il piano inclinato è $y = 0.4x + 0.4$ con $x \ge 0$. Sostituendo si ottiene $x^2 - 6x - 16 = 0$, con radici $8$ e $-2$. Il sistema ha le due soluzioni $(8, 3.6)$ e $(-2, -0.4)$. Solo la prima soddisfa la condizione $x \ge 0$. Quindi la palla colpisce il piano inclinato nel punto $(8, 3.6)$.
:::

::: example ex:sys-two-unknowns
La somma di due numeri è 3 e il loro prodotto è $-10$. Trova i numeri.

Siano $x$ e $y$ i numeri. Allora $x + y = 3$ e $xy = -10$. Dalla prima equazione, $y = 3 - x$. Allora $x(3 - x) = -10$, cioè $x^2 - 3x - 10 = 0$, quindi $(x - 5)(x + 2) = 0$. Per $x = 5$ si ottiene $y = -2$, e per $x = -2$ si ottiene $y = 5$. Il sistema ha due soluzioni, $(5, -2)$ e $(-2, 5)$, ma il problema ha una sola risposta: i numeri sono 5 e $-2$.
:::

Questo sistema non cambia quando si scambiano $x$ e $y$. Nella Sezione 4 risolviamo sistemi di questo tipo più in fretta con le formule di Viète.

::: check chk:sys-substitution
1. Risolvi il sistema $y = x^2 - 2x$, $y = x + 4$, e verifica le soluzioni.
2. Risolvi il sistema $x + y = 3$, $x^2 + y^2 = 29$.
3. Risolvi il sistema $y - 2x = 1$, $xy = 3$.
4. Uno studente risolve $y = x + 1$, $x^2 + y^2 = 25$ e trova le radici $x = 3$ e $x = -4$. Poi scrive quattro soluzioni $(3, \pm 4)$ e $(-4, \pm 3)$. Trova l'errore.
:::
