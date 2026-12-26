---
title: Esercizi
source: content/N9-partial-differential-equations/08-energy-methods/exercises.md
source_hash: "698cc229"
translator: agent
reviewed_by: ""
---

$U$ è limitato con bordo regolare, e le soluzioni sono di classe $C^2$ su $\bar U \times [0, T]$ oppure su $\bar U$, se non si dice altro.

::: exercise exr:pne-sine-energy {level=1}
Una corda su $[0, \pi]$ si muove come $u = \sin x \cos t$. Calcola la sua energia cinetica, la sua energia potenziale e la loro somma. Quando tutta l'energia è cinetica?
:::

::: exercise exr:pne-insulated {level=1}
Sia $u_t = u_{xx}$ su $[0, 1] \times [0, T]$ con $u_x = 0$ a entrambe le estremità. Dimostra che il valore medio $m = \int_0^1 u \, dx$ è costante, che $\int_0^1 (u - m)^2 \, dx$ non cresce e che $u$ è determinata dal dato iniziale.
:::

::: exercise exr:pne-saddle {level=1}
Calcola l'integrale di Dirichlet di $u = x^2 - y^2$ sul disco unitario. Trova un polinomio $v \ne u$ con gli stessi valori al bordo e verifica l'@eq:pne-pythagoras.
:::

::: exercise exr:pne-neumann-condition {level=1}
Sia $-\Delta u = f$ in $U$ e $\partial_\nu u = b$ su $\partial U$. Dimostra che $\int_U f \, dx + \int_{\partial U} b \, dS = 0$ e spiega che cosa significa questo per il calore.
:::

::: exercise exr:pne-robin {level=2}
Dimostra la parte 3 della @prop:pne-elliptic. Dove si ferma la dimostrazione se $U$ non è connessa?
:::

::: exercise exr:pne-klein-gordon {level=2}
Trova un'energia per $u_{tt} - \Delta u + u = 0$ e dimostra che esiste al più una soluzione con $u$ assegnato su $\partial U \times [0, T]$ e $u$ e $u_t$ assegnati per $t = 0$.
:::

::: exercise exr:pne-heat-decay {level=2}
Dimostra la @prop:pne-heat-decay.
:::

::: exercise exr:pne-density {level=2}
Una corda con estremità fisse ha densità di massa continua $\rho(x) > 0$ su $[0, L]$, quindi $\rho \, u_{tt} = u_{xx}$. Trova la sua energia e dimostra l'unicità. Maggiora $\int_0^L u_t^2 \, dx$ e $\max_x |u|$ per ogni $t$ con l'energia iniziale.
:::

::: exercise exr:pne-source {level=2}
Sia $u$ di classe $C^2$ su $\bar U$ con $-\Delta u = f$, sia $\mathcal{A}$ come nel @thm:pne-dirichlet e sia $J(v) = \frac12 D(v) - \int_U f v \, dx$. Dimostra che $J(v) = J(u) + \frac12 D(v - u)$ per ogni $v \in \mathcal{A}$.
:::

::: exercise exr:pne-equipartition {level=3}
Dimostra la @prop:pne-equipartition. Mostra con un esempio che il tempo $R$ non si può rendere più piccolo.
:::

::: exercise exr:pne-cubic {level=3}
Siano $\Omega$, $x_0$, $t_0$ come nel @thm:pne-cone e sia $u$ di classe $C^2$ su $\Omega \times [0, t_0]$ con $u_{tt} = \Delta u - u^3$ nel cono.

1. Dimostra che $\int_{B_{t_0 - t}} \big( \frac12 u_t^2 + \frac12 |\nabla u|^2 + \frac14 u^4 \big) \, dx$ non cresce.
2. Sia $\tilde u$ un'altra soluzione di questo tipo, con $u = \tilde u$ e $u_t = \tilde u_t$ su $\bar B_{t_0}$ per $t = 0$. Dimostra che $u = \tilde u$ nel cono.
:::

::: exercise exr:pne-damped {level=3}
Dimostra la @prop:pne-damped con la funzione $F$ del testo.
:::

::: exercise exr:pne-caccioppoli {level=3}
Sia $u$ armonica su un aperto che contiene la palla chiusa $\bar B(x_0, 2R)$ in $\mathbb{R}^n$.

1. Dimostra la disuguaglianza di Caccioppoli $\int_{B(x_0, R)} |\nabla u|^2 \, dx \le \frac{16}{R^2} \int_{B(x_0, 2R)} u^2 \, dx$. Moltiplica $\Delta u = 0$ per $\eta^2 u$, dove $\eta \in C_c^\infty(B(x_0, 2R))$, $0 \le \eta \le 1$, $\eta = 1$ su $B(x_0, R)$ e $|\nabla\eta| \le \frac2R$.
2. Deduci il teorema di Liouville: una funzione armonica limitata su $\mathbb{R}^n$ è costante. Applica più volte la parte 1 alle derivate di $u$.
:::

::: exercise exr:pne-maxwell {level=3}
Nel vuoto il campo elettrico $E$ e il campo magnetico $B$ soddisfano $E_t = \operatorname{curl} B$ e $B_t = -\operatorname{curl} E$, con velocità della luce $1$. Siano $E$ e $B$ di classe $C^1$ su $\Omega \times [0, t_0]$, con $\Omega \subseteq \mathbb{R}^3$ e il cono come nel @thm:pne-cone. Dimostra che $E = B = 0$ nel cono se questo vale su $\bar B_{t_0}$ per $t = 0$. Usa $\operatorname{div}(E \times B) = B \cdot \operatorname{curl} E - E \cdot \operatorname{curl} B$.
:::

::: exercise exr:pne-weierstrass {level=4 source=hilbert1904b}
1. Per l'integrale $J$ di Weierstrass nella @sec:pne-counterexample sia $v_\varepsilon(x) = \frac12 + \frac{\arctan(x/\varepsilon)}{2 \arctan(1/\varepsilon)}$. Dimostra che $J(v_\varepsilon) \le \frac{2\varepsilon}{\pi}$ per $0 < \varepsilon \le 1$, e che nessuna funzione della classe ha $J(v) = 0$.
2. Sia $W$ di classe $C^1$ sul rettangolo $[0, l] \times [0, l']$, con l'integrale di Dirichlet $D$. Dimostra la disuguaglianza di Hilbert $\big| \int_0^l W(x, l') \, dx - \int_0^l W(x, 0) \, dx \big| \le D + \frac14 l l'$.
3. Nella classe $\mathcal{A}$ del @thm:pne-dirichlet $D(v_j)$ tenda all'estremo inferiore $d$ di $D$. Dimostra che $D(v_j - v_k) \to 0$ per $j, k \to \infty$.

Nel suo articolo Hilbert prende una successione minimizzante su una superficie di Riemann con un numero finito di fogli. Con la parte 2 seleziona una sottosuccessione i cui integrali su tutti i rettangoli a vertici razionali convergono. Dai limiti costruisce una funzione armonica con un dato salto attraverso una curva chiusa.
:::

::: exercise exr:pne-friedrichs-lewy {level=4 source=friedrichslewy1928}
1. Sia $\varphi \in C^1[a, b]$ con $|\varphi'| < 1$. Sia $P = (x_1, t_1)$ un punto sopra il grafico di $\varphi$, tale che le due rette $|x - x_1| = t_1 - t$ per $P$ incontrano il grafico sotto $P$. Sia $G$ la regione chiusa tra il grafico e queste rette e sia $u$ di classe $C^2$ su un aperto che contiene $G$, con $u_{tt} = u_{xx}$. Dimostra che $u(P) = 0$ se $u = u_t = 0$ sul grafico. Integra $2u_t (u_{tt} - u_{xx})$ su $G$.
2. Siano $\alpha$, $\beta$, $\gamma$ continue sul triangolo chiuso $|x - x_0| \le t_0 - t$, $t \ge 0$. Sia $u$ di classe $C^2$ su un aperto che lo contiene, con $u_{tt} = u_{xx} + \alpha u_t + \beta u_x + \gamma u$ e $u = u_t = 0$ per $t = 0$. Dimostra che $u = 0$ nel triangolo.

Friedrichs e Lewy dimostrano la parte 1 con questo integrale. Dimostrano l'unicità nel triangolo caratteristico anche per $a u_{tt} - b u_{xx} + c u_t + d u_x + e u = 0$, dove $a, b > 0$ e tutti i coefficienti hanno derivate prime continue.
:::

::: exercise exr:pne-leapfrog-energy {level=2 compute=true}
Calcola l'energia dell'@eq:pne-leapfrog-energy per la corda pizzicata dell'@ex:pwv-plucked con $N = 100$ e l'inizio dell'@eq:pwv-leapfrog-start. Prendi $\lambda = 0.9$, $1$ e $1.05$, fino a $10^5$ passi. La parte 1 della @prop:pne-leapfrog vale per tutte e tre. Che cosa osservi?
:::

::: exercise exr:pne-lean-energy {level=1 lean=true}
In Lean con Mathlib, sia `E : ℝ → ℝ` derivabile con `E 0 = 0`, `0 ≤ E t` per ogni `t` e `deriv E t ≤ 0` per `0 < t`. Dimostra che `E t = 0` per `0 ≤ t`. Usa `antitoneOn_of_deriv_nonpos`.
:::

## Approfondimenti

- Spiega a un compagno perché una barra dimentica il suo stato iniziale e una corda no.
- Il flusso di calore ha un passato unico, eppure non riesci a calcolarlo. Che cosa ti dà in pratica l'unicità?
- Perché i costruttori non rendono gli smorzatori di un grattacielo il più forti possibile?
- Progetto: filma al rallentatore una corda di chitarra o una corda appesa. Misura come diminuisce la sua ampiezza e trova lo smorzamento $a$.
