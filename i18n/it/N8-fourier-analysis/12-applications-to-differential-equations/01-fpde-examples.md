---
title: Equazioni che diventano algebriche
source: content/N8-fourier-analysis/12-applications-to-differential-equations/01-fpde-examples.md
source_hash: "948bebb8"
translator: agent
reviewed_by: ""
---

La trasformata cambia $\partial_j$ nella moltiplicazione per $2\pi i \xi_j$ (@prop:tdis-rules). Così cambia il laplaciano $\Delta = \partial_1^2 + \dots + \partial_n^2$ nella moltiplicazione per $\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$.

## Quattro equazioni

Sia $u(x, t)$ una funzione che dipende da $x \in \mathbb{R}^n$ e da un tempo $t$. Prendiamo la trasformata solo rispetto a $x$, per ogni $t$ fissato, e indichiamo il risultato con $\hat u(\xi, t)$. La tabella riporta le quattro equazioni del capitolo. Nella terza $n = 1$, e una seconda variabile spaziale $y > 0$ prende il posto del tempo.

| Equazione | In frequenza $\xi$ | Fattore di $\hat f(\xi)$ |
| --- | --- | --- |
| del calore, $u_t = \Delta u$ | $\hat u_t = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 t \lvert\xi\rvert^2}$ |
| delle onde, $u_{tt} = \Delta u$ | $\hat u_{tt} = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $\cos(2\pi t \lvert\xi\rvert)$ |
| di Laplace, $u_{xx} + u_{yy} = 0$ | $\hat u_{yy} = 4\pi^2 \xi^2 \hat u$ | $e^{-2\pi y \lvert\xi\rvert}$ |
| di Schrödinger, $i u_t + \Delta u = 0$ | $\hat u_t = -4\pi^2 i \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 i t \lvert\xi\rvert^2}$ |

In ogni riga $f$ è la funzione $u$ per $t = 0$, oppure per $y = 0$. L'equazione delle onde è del secondo ordine in $t$, quindi richiede anche la velocità iniziale $u_t = g$ per $t = 0$. La tabella riporta la soluzione per $g = 0$. L'equazione di Laplace ha due soluzioni per ogni $\xi \ne 0$. L'altra, $e^{2\pi y |\xi|}$, cresce più in fretta di qualsiasi potenza di $|\xi|$, e la scartiamo. La @sec:fpde-half-plane indica quale condizione su $u$ permette di farlo.

::: example ex:fpde-transport (Trasporto puro)
Sia $c \in \mathbb{R}$ e sia $u_t + c \, u_x = 0$ sulla retta con $u(x, 0) = f(x)$. Alla frequenza $\xi$ questa diventa $\hat u_t = -2\pi i c \xi \, \hat u$, quindi $\hat u(\xi, t) = e^{-2\pi i c t \xi} \hat f(\xi)$. Per la regola delle traslazioni (@prop:tdis-rules) questa è la trasformata di $u(x, t) = f(x - ct)$. Il grafico di $f$ si muove con velocità $c$ e conserva la sua forma.
:::

## Che cosa è una soluzione

Per $f \in \mathcal{S}(\mathbb{R}^n)$ controlliamo l'equazione in senso classico. Per dati meno regolari $u(t)$ sarà una distribuzione temperata per ogni $t$. Chiamiamo la famiglia $u(t)$, con $t$ in un intervallo $J$, *limitata* se esistono $C$ e $N$ tali che $|u(t)(\psi)| \le C q_N(\psi)$ per ogni $t \in J$ e per ogni $\psi \in \mathcal{S}(\mathbb{R}^n)$. Qui $q_N$ è la somma delle seminorme dell'@eq:tdis-qn. La derivata $u'(t)$ si calcola dopo l'accoppiamento: $u'(t)(\psi)$ è la derivata del numero $u(t)(\psi)$.

::: lemma lem:fpde-product (Una regola del prodotto) {lean="none: Mathlib has no differentiable families of tempered distributions"}
Sia $v(t) \in \mathcal{S}'(\mathbb{R}^n)$, per $t \in J$, una famiglia limitata. Sia $t \mapsto v(t)(\psi)$ continua su $J$ per ogni $\psi \in \mathcal{S}(\mathbb{R}^n)$ e derivabile in $s \in J$, con derivata $v'(s)(\psi)$. Sia $\varphi_t \in \mathcal{S}(\mathbb{R}^n)$ con $\frac{\varphi_t - \varphi_s}{t - s} \to \varphi_s'$ in $\mathcal{S}(\mathbb{R}^n)$ per $t \to s$. Allora $t \mapsto v(t)(\varphi_t)$ ha derivata $v'(s)(\varphi_s) + v(s)(\varphi_s')$ in $s$.
:::

::: proof
Per $t \ne s$ vale
$$ \frac{v(t)(\varphi_t) - v(s)(\varphi_s)}{t - s} = v(t) \Big( \frac{\varphi_t - \varphi_s}{t - s} - \varphi_s' \Big) + v(t)(\varphi_s') + \frac{v(t)(\varphi_s) - v(s)(\varphi_s)}{t - s} . $$
Il primo termine è al più $C q_N(\cdot)$ di una funzione che tende a $0$ in $\mathcal{S}(\mathbb{R}^n)$. Il secondo tende a $v(s)(\varphi_s')$ per continuità, e il terzo a $v'(s)(\varphi_s)$.
:::

Per ogni equazione applichiamo $\hat u(t)$ a una funzione $\varphi_t$ che soddisfa l'equazione all'indietro in ogni frequenza. Allora la derivata è $0$ e i dati determinano $\hat u(t)$.

::: check chk:fpde-examples
1. Trova il fattore di $\hat f(\xi)$ per $u_t = u_{xxx}$ sulla retta. Qual è il suo valore assoluto?
2. Quali fattori della tabella hanno valore assoluto $1$ per ogni $\xi$? Quali tendono a $0$ per $|\xi| \to \infty$?
3. Prendi la trasformata in $x$ di $u_t = \Delta u - u$ e risolvi.
:::
