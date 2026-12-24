---
title: "Smontare una funzione"
source: content/S17-functions-and-graphs/05-composite-functions/04-fcomp-split.md
source_hash: "47f05656"
translator: agent
reviewed_by: ""
---

Finora abbiamo costruito una funzione composta a partire da due macchine date. Spesso il compito va nella direzione opposta. Vediamo una formula e riconosciamo dentro di essa una fila di macchine semplici. Questo punto di vista aiuta a tracciare grafici, a determinare immagini e a risolvere equazioni.

## Funzioni interna ed esterna

Per scomporre una formula, chiediti: quale operazione farebbe per ultima una calcolatrice? Quell'operazione è la funzione esterna, e l'espressione su cui agisce è la funzione interna.

::: example ex:fcomp-split (Trova le macchine)
(a) Per $F(x) = (2x + 1)^5$, l'ultimo passo è l'elevazione alla quinta. Quindi $F = g \circ f$ con $f(x) = 2x + 1$ e $g(u) = u^5$.

(b) Per $G(x) = \sqrt{x^2 + 9}$, l'ultimo passo è la radice. Quindi $G = g \circ f$ con $f(x) = x^2 + 9$ e $g(u) = \sqrt u$.

(c) Per $H(x) = \frac{1}{(x - 3)^2}$ ci sono tre passi: sottrarre 3, elevare al quadrato e prendere il reciproco. Quindi $H = k \circ g \circ f$ con $f(x) = x - 3$, $g(u) = u^2$ e $k(v) = \frac1v$. Possiamo anche usare due macchine: $f(x) = x - 3$ e $q(u) = \frac{1}{u^2}$.
:::

Una scomposizione non è unica. La parte (c) mostra due scomposizioni di una stessa funzione. Esiste anche la scomposizione banale $F = F \circ \mathrm{id}$, che non aiuta. Una buona scomposizione usa macchine che conosciamo bene.

Le trasformazioni combinate del Capitolo 2 hanno una descrizione breve come scomposizione. Sia $f$ una funzione e siano $a \ne 0$, $b \ne 0$, $h$ e $k$ numeri.

::: proposition prop:fcomp-combined (Trasformazioni combinate come una fila)
Sia $B(x) = b(x - h)$ e $A(u) = au + k$. Allora $a f\big(b(x - h)\big) + k = (A \circ f \circ B)(x)$ per ogni $x$ tale che $b(x - h)$ appartenga al dominio di $f$.
:::

::: proof
Per il @thm:fcomp-assoc e la @def:fcomp-composition, $(A \circ f \circ B)(x) = A\Big(f\big(B(x)\big)\Big) = A\Big(f\big(b(x - h)\big)\Big) = a f\big(b(x - h)\big) + k$. Il dominio di $A \circ f \circ B$ contiene esattamente gli $x$ tali che $B(x)$ appartenga al dominio di $f$, poiché $A$ e $B$ accettano qualsiasi ingresso reale.
:::

Quindi ogni funzione del @thm:tr-combined è la funzione originale $f$ con una macchina lineare prima e una macchina lineare dopo. La macchina $B$ davanti a $f$ trasla il grafico in orizzontale e lo dilata orizzontalmente. La macchina $A$ dopo $f$ lo trasla e lo dilata verticalmente.

## Risolvere equazioni per sostituzione

Un'equazione della forma $g(f(x)) = c$ si scompone in due passi più facili. Prima si risolve l'equazione esterna $g(u) = c$ rispetto a $u$. Poi, per ogni soluzione $u$, si risolve l'equazione interna $f(x) = u$.

::: proposition prop:fcomp-solve (Risolvere fuori, poi dentro)
Siano $u_1, u_2, \dots, u_m$ tutte le soluzioni di $g(u) = c$. Un numero $x$ nel dominio di $f$ risolve $g(f(x)) = c$ esattamente quando $f(x) = u_i$ per qualche $i$.
:::

::: proof
Sia $x$ nel dominio di $f$. Se $g(f(x)) = c$, allora il numero $u = f(x)$ risolve $g(u) = c$, quindi $u$ è uno degli $u_i$. Viceversa, se $f(x) = u_i$, allora $g(f(x)) = g(u_i) = c$.
:::

Le equazioni biquadrate di S15, Capitolo 8 (@def:qf-biquadratic) sono di questo tipo, con funzione interna $x^2$.

::: example ex:fcomp-biquadratic (Un'equazione biquadrata)
Risolvi $x^4 - 5x^2 + 4 = 0$.

Qui il membro di sinistra è $g(f(x))$ con $f(x) = x^2$ e $g(u) = u^2 - 5u + 4 = (u - 1)(u - 4)$. L'equazione esterna $g(u) = 0$ ha soluzioni $u = 1$ e $u = 4$. Le equazioni interne $x^2 = 1$ e $x^2 = 4$ danno $x = \pm 1$ e $x = \pm 2$. Quindi ci sono quattro soluzioni: $-2$, $-1$, 1 e 2.
:::

La funzione interna può essere qualsiasi funzione. Quando la stessa espressione compare più volte in un'equazione, è una buona scelta come funzione interna.

::: example ex:fcomp-substitute (Un'espressione ripetuta)
Risolvi $(x^2 - 2x)^2 - 2(x^2 - 2x) - 3 = 0$.

L'espressione $x^2 - 2x$ compare due volte. Poniamo $f(x) = x^2 - 2x$ e $g(u) = u^2 - 2u - 3 = (u - 3)(u + 1)$. L'equazione esterna dà $u = 3$ oppure $u = -1$. La @fig:fcomp-split mostra entrambi i passi.

L'equazione interna $x^2 - 2x = 3$ dà $x^2 - 2x - 3 = 0$, cioè $(x - 3)(x + 1) = 0$. Quindi $x = 3$ oppure $x = -1$. L'equazione interna $x^2 - 2x = -1$ dà $(x - 1)^2 = 0$, quindi $x = 1$. Le soluzioni sono $-1$, 1 e 3. Se sviluppiamo l'equazione, otteniamo un'equazione di grado 4. La scomposizione ci evita di affrontarla.
:::

::: figure fig:fcomp-split {fig=s17-fcomp-split width=1}
(a) La funzione esterna $g(u) = u^2 - 2u - 3$ ha radici $u = -1$ e $u = 3$. (b) La funzione interna $f(x) = x^2 - 2x$ incontra la retta $y = 3$ in $x = -1$ e $x = 3$, e tocca la retta $y = -1$ in $x = 1$.
:::

::: pitfall pit:fcomp-inner-range (Una radice dell'equazione esterna può essere fuori portata)
Risolvi $x^4 + 3x^2 - 4 = 0$. Con $u = x^2$, l'equazione esterna è $u^2 + 3u - 4 = (u + 4)(u - 1) = 0$, quindi $u = -4$ oppure $u = 1$. L'equazione interna $x^2 = -4$ non ha soluzione reale, perché l'immagine di $x^2$ è $[0, \infty)$. Solo $x^2 = 1$ dà soluzioni, $x = \pm 1$. Una radice dell'equazione esterna è utile solo quando appartiene all'immagine della funzione interna.
:::

::: check chk:fcomp-split
1. Scrivi $\sqrt{3x - 2}$, $(x^2 + 1)^3$ e $\frac{2}{x + 5}$ come $g \circ f$.
2. Scrivi $-2(x + 1)^2 + 3$ come $A \circ f \circ B$ con $f(x) = x^2$ e $A$ e $B$ lineari.
3. Risolvi $x^4 - 10x^2 + 9 = 0$ e $x^4 + x^2 - 2 = 0$.
:::
