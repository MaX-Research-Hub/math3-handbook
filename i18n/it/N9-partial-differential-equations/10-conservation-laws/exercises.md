---
title: Esercizi
source: content/N9-partial-differential-equations/10-conservation-laws/exercises.md
source_hash: "92ad4609"
translator: agent
reviewed_by: ""
---

::: exercise exr:pcs-first-shock {level=1}
Risolvi l'equazione di Burgers con $g = 3$ per $x < 0$ e $g = 1$ per $x > 0$. Quanto vale $u(1.9, 1)$?
:::

::: exercise exr:pcs-first-fan {level=1}
Risolvi l'equazione di Burgers con $g = 0$ per $x < 0$ e $g = 2$ per $x > 0$. Trova $u(1, t)$ per ogni $t > 0$.
:::

::: exercise exr:pcs-queue {level=1}
Su una strada con limite di velocità $60$ km/h ci sono $30$ automobili al km. Un semaforo diventa rosso. Nella coda ci sono $150$ automobili al km. Con il modello del traffico, a che velocità si muove la fine della coda? Quanto è lunga la coda dopo un minuto, e quante automobili ci sono dentro?
:::

::: exercise exr:pcs-two-fluxes {level=1}
Sia $g = 0$ per $x < 0$ e $g = 1$ per $x > 0$. Trova la soluzione entropica per $f(u) = \frac12 u^2$ e per $f(u) = u(1 - u)$. Che cosa significa la seconda per le automobili?
:::

::: exercise exr:pcs-standing {level=2}
Sia $u = u_-$ per $x < 0$ e $u = u_+$ per $x > 0$ a ogni istante. Mostra direttamente dall'@eq:pcs-integral, senza il @thm:pcs-rankine-hugoniot, che $u$ è una soluzione integrale se e solo se $f(u_-) = f(u_+)$.
:::

::: exercise exr:pcs-other-law {level=2}
Trova la velocità di un salto per la legge $(\frac12 u^2)_t + (\frac13 u^3)_x = 0$ del @pit:pcs-multiply. Confronta con l'equazione di Burgers per il salto da $1$ a $0$.
:::

::: exercise exr:pcs-green-light {level=2}
Al tempo $t = 0$ un semaforo in $x = 0$ diventa verde. La strada è piena per $x < 0$ e vuota per $x > 0$. Trova la densità nel modello del traffico e la traiettoria dell'automobile che è ferma in $x = -d$. Quando passa il semaforo?
:::

::: exercise exr:pcs-join {level=2}
Sia $u_1 > u_2 > u_3$. Risolvi l'equazione di Burgers con $g = u_1$ per $x < 0$, $g = u_2$ per $0 < x < d$ e $g = u_3$ per $x > d$. Quando e dove si uniscono gli urti? Come dipende da $u_2$ il tempo?
:::

::: exercise exr:pcs-four-pieces {level=2}
Sia $a > 0$. Per $t > 0$ sia $u = -a$ per $-\frac{at}{2} < x < 0$, $u = a$ per $0 < x < \frac{at}{2}$ e $u = 0$ altrove. Dimostra che $u$ è una soluzione integrale dell'equazione di Burgers con dato iniziale $g = 0$. Quale salto non è ammesso?
:::

::: exercise exr:pcs-energy {level=3}
Sia $u$ una soluzione entropica dell'equazione di Burgers.

1. Integra l'@eq:pcs-entropy rispetto a $k$, e mostra che $\iint (\frac12 u^2\psi_t + \frac13 u^3\psi_x) \, dx \, dt \ge 0$ per ogni funzione test $\psi \ge 0$ con $t > 0$.
2. Dimostra che un urto distrugge la quantità $\frac{1}{12} |[u]|^3$ di $\int \frac12 u^2 \, dx$ per unità di tempo. Verifica questo per l'@ex:pcs-box con $t > 2$.
:::

::: exercise exr:pcs-decay-proof {level=3}
Dimostra la @prop:pcs-decay.
:::

::: exercise exr:pcs-cole-hopf-proof {level=3}
Dimostra la @prop:pcs-cole-hopf. Per la maggiorazione e per il dato iniziale, mostra prima che $u^\varepsilon(x, t)$ è una media dei valori di $g$.
:::

::: exercise exr:pcs-cubic {level=3}
Sia $f(u) = u^3$. Trova la soluzione entropica per $u_- = 1$ e $u_+ = -1$. Parti da un urto da $1$ a un valore $w$ la cui velocità è $f'(w)$.
:::

::: exercise exr:pcs-l1-scheme {level=3}
Sia $f$ strettamente convessa, e siano $U_j^k$ e $V_j^k$ calcolati con lo schema di Godunov a partire da dati con $|U_j^0|, |V_j^0| \le B$ e $\frac\tau h M \le 1$. Sia $\sum_j |U_j^0 - V_j^0| < \infty$. Dimostra che $\sum_j |U_j^k - V_j^k|$ non cresce con $k$. Confronta $U_j^k$ e $V_j^k$ con un gradino con valore $\max(U_j^k, V_j^k)$.
:::

::: exercise exr:pcs-lax1957 {level=4 source=lax1957}
Lax trovò la forma di una soluzione dopo un tempo lungo. Sia $u$ la soluzione entropica dell'equazione di Burgers con una $g$ limitata che è $0$ fuori da $[-R, R]$. Sia $P = -\min_y \int_{-\infty}^y g \, dx$ e $Q = \max_y \int_y^\infty g \, dx$. Sia $N(x, t) = \frac xt$ per $-\sqrt{2Pt} < x < \sqrt{2Qt}$ e $N = 0$ altrove.

1. Dimostra che $P$ e $Q$ non cambiano se sostituisci $g$ con $u(\cdot, t)$.
2. Dimostra che $\int |u(x, t) - N(x, t)| \, dx \le \frac{C}{\sqrt t}$ per $t \ge 1$. Quanta parte di $g$ si può recuperare da $u(\cdot, t)$ per $t$ grande?
3. Come enuncia Lax il risultato per un flusso convesso generale?
:::

::: exercise exr:pcs-oleinik1957 {level=4 source=oleinik1957}
Oleinik dimostrò l'unicità con una maggiorazione da un solo lato, prima del teorema di Kružkov. Sia $f \in C^2(\mathbb{R})$ con $f'' \ge \theta > 0$. Sia $u$ una soluzione integrale che assume il dato iniziale come nell'@eq:pcs-data, e supponi che esista una costante $E$ tale che $u(x + z, t) - u(x, t) \le \frac{Ez}{t}$ per quasi ogni $t$, ogni $z > 0$ e quasi ogni $x$.

1. Dimostra che $u$ è la soluzione entropica.
2. Scopri come Oleinik dimostra che esiste al più una $u$ di questo tipo. Quale equazione lineare risolve?
:::

::: exercise exr:pcs-order {level=2 compute=true}
Calcola la soluzione dell'@ex:pcs-box al tempo $t = 1$ e $t = 4$ con lo schema di Godunov per $\frac\tau h = 0.8$ e $h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$. Misura $h\sum_j |U_j - \bar u_j|$, dove $\bar u_j$ è la media esatta sulla cella. Quanto rapidamente decresce l'errore?
:::

::: exercise exr:pcs-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che la velocità dell'urto dell'@eq:pcs-speed per $f(u) = \frac12 u^2$ è $\frac12 (u_- + u_+)$ se $u_- \ne u_+$.
:::

## Approfondimenti

- Osserva una coda a un semaforo. Dove la densità salta e dove varia lentamente? Il salto si muove con un'automobile, oppure l'automobile lo attraversa?
- L'equazione senza viscosità è più semplice, eppure ha bisogno di una regola che viene dall'equazione con viscosità. Quale informazione si perde quando si pone $\varepsilon = 0$?
- Due compagni calcolano lo stesso urto con due schemi. Entrambi i risultati sono nitidi, ma gli urti si trovano in posti diversi. Come possono scoprire chi ha ragione senza la soluzione esatta?
- Progetto: filma da un ponte le automobili quando il semaforo diventa verde. Disegna le loro traiettorie nel piano $(x, t)$ e confrontale con l'@exr:pcs-green-light.
