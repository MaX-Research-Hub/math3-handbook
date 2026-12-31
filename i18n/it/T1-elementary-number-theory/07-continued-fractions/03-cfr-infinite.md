---
title: Frazioni continue infinite
source: content/T1-elementary-number-theory/07-continued-fractions/03-cfr-infinite.md
source_hash: "8612faa3"
translator: agent
reviewed_by: ""
---

Sia $x$ irrazionale. Per la @prop:cfr-rational-finite il suo sviluppo non termina mai, quindi ha convergenti $p_n/q_n$ per ogni $n \geq 0$. Poiché $a_n \geq 1$ per $n \geq 1$, la relazione di ricorrenza dà $q_n \geq q_{n-1} + q_{n-2}$, quindi $q_n \geq F_{n+1}$, il numero di Fibonacci. I denominatori crescono almeno esponenzialmente.

## L'errore di una convergente

::: theorem thm:cfr-error (Errore di una convergente)
Sia $x$ irrazionale con convergenti $p_n/q_n$. Allora per $n \geq 0$
$$
x - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}, \qquad\text{quindi}\qquad \frac{1}{q_n (q_n + q_{n+1})} < \left| x - \frac{p_n}{q_n} \right| < \frac{1}{q_n q_{n+1}} \leq \frac{1}{q_n^2} .
$$
:::

::: proof
Per il @thm:cfr-recurrence con $t = x_{n+1}$, si ha $x = [a_0; \dots, a_n, x_{n+1}] = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$. Quindi
$$
x - \frac{p_n}{q_n} = \frac{p_{n-1} q_n - p_n q_{n-1}}{q_n (x_{n+1} q_n + q_{n-1})} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}
$$
per la @prop:cfr-determinant. Poiché $a_{n+1} < x_{n+1} < a_{n+1} + 1$, il numero $x_{n+1} q_n + q_{n-1}$ sta strettamente tra $q_{n+1}$ e $q_{n+1} + q_n$. Infine, $q_{n+1} \geq q_n$.
:::

Quindi $p_n/q_n \to x$, e scriviamo $x = [a_0; a_1, a_2, \dots]$. Il segno $(-1)^n$ dice che le convergenti stanno alternativamente sotto e sopra $x$. La @fig:cfr-convergents-line mostra ciò per $\sqrt 2$, e la @fig:cfr-error mostra l'errore per $\pi$.

::: figure fig:cfr-convergents-line {fig=t1-cfr-convergents-line width=0.75}
Le convergenti $1, \frac32, \frac75, \frac{17}{12}, \frac{41}{29}, \dots$ di $\sqrt 2 = [1; 2, 2, 2, \dots]$ in funzione di $n$. Quelle a indice pari stanno sotto $\sqrt 2$ e quelle a indice dispari sopra, e le distanze si riducono rapidamente.
:::

::: proposition prop:cfr-alternating (Le convergenti si alternano)
Per $x$ irrazionale, le convergenti a indice pari crescono e quelle a indice dispari decrescono, e
$$
\frac{p_0}{q_0} < \frac{p_2}{q_2} < \frac{p_4}{q_4} < \cdots < x < \cdots < \frac{p_5}{q_5} < \frac{p_3}{q_3} < \frac{p_1}{q_1} .
$$
:::

::: proof
Per la @prop:cfr-determinant, $p_n/q_n - p_{n-2}/q_{n-2} = (-1)^n a_n/(q_n q_{n-2})$, che è positivo per $n$ pari e negativo per $n$ dispari. Per il @thm:cfr-error, $x - p_n/q_n$ ha il segno di $(-1)^n$.
:::

::: figure fig:cfr-error {fig=t1-cfr-error width=0.95}
L'errore $|\pi - p_n/q_n|$ (arancione) e la stima $1/q_n^2$ (blu) per $n = 0, \dots, 12$, su scala logaritmica. Per $n = 3$ il quoziente parziale successivo è $a_4 = 292$, quindi $q_4 \approx 292\, q_3$ e la convergente $355/113$ è molto migliore di $1/q_3^2$.
:::

Viceversa, ogni successione di interi $a_0$, $a_1, a_2, \dots \geq 1$ è lo sviluppo di esattamente un numero irrazionale. Le convergenti a indice pari e dispari della successione si avvicinano a un unico numero $x$ da tutte e due le parti, e lo sviluppo di $x$ restituisce gli $a_n$ [@hardy2008, Capitolo 10]. Quindi le frazioni continue infinite semplici e i numeri irrazionali corrispondono in biiezione.

## Il rapporto aureo

Lo sviluppo infinito più semplice ha tutti $a_n = 1$. Il suo valore $\varphi = [1; 1, 1, \dots]$ soddisfa $\varphi = 1 + 1/\varphi$, quindi $\varphi^2 = \varphi + 1$ e $\varphi = (1 + \sqrt 5)/2$, il rapporto aureo. Con $a_n = 1$ la relazione di ricorrenza è quella di Fibonacci, quindi $p_n = F_{n+2}$ e $q_n = F_{n+1}$, e le convergenti sono $\frac11, \frac21, \frac32, \frac53, \frac85, \dots$. L'identità del determinante diventa l'identità di Cassini $F_{n+2} F_n - F_{n+1}^2 = (-1)^{n+1}$. Lo stesso vale per $1/\varphi = (\sqrt 5 - 1)/2 = [0; 1, 1, 1, \dots]$, con le convergenti capovolte. La @fig:cfr-farey le colloca tra tutte le frazioni con denominatori piccoli.

::: figure fig:cfr-farey {fig=t1-cfr-farey width=0.95}
Le frazioni in $[0, 1]$ con denominatore $q \leq 8$, ognuna all'altezza $q$, e le convergenti $\frac01, \frac11, \frac12, \frac23, \frac35, \frac58$ di $(\sqrt 5 - 1)/2$ come cammino. Da $\frac11$ in poi, ogni convergente è la frazione più vicina alla retta tra quelle alla sua altezza e più in alto.
:::

Analogamente $\sqrt 2 + 1 = 2 + (\sqrt 2 - 1) = 2 + 1/(\sqrt 2 + 1)$, quindi $\sqrt 2 + 1 = [2; 2, 2, \dots]$ e $\sqrt 2 = [1; 2, 2, 2, \dots]$. Le convergenti $p_n/q_n$ di $\sqrt 2$ soddisfano $p_n^2 - 2 q_n^2 = (-1)^{n+1}$: $1 - 2 = -1$, $9 - 8 = 1$, $49 - 50 = -1$, e così via. Il Capitolo 8 parte da qui.

::: check chk:cfr-infinite
1. Trova lo sviluppo di $\sqrt 2 - 1$ e di $1/\sqrt 2$.
2. Usa il @thm:cfr-error per limitare superiormente e inferiormente $|\sqrt 2 - 41/29|$.
3. Quali delle convergenti $1, \frac32, \frac75, \frac{17}{12}$ di $\sqrt 2$ sono maggiori di $\sqrt 2$?
:::
