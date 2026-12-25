---
title: Equazioni differenziali e campi di direzioni
source: content/N1-calculus/17-differential-equations/01-ode-intro.md
source_hash: "d69dfef9"
translator: agent
reviewed_by: ""
---

L'equazione più semplice tra una funzione incognita $y$ e la sua derivata è $y' = g(x)$ per una data funzione $g$. Le sue soluzioni sono le primitive di $g$. Altre equazioni contengono $y$ stessa a destra: $y' = y$, $y' = y - x$ oppure $y' = y^2$. L'equazione $y'' = -y$ contiene la derivata seconda. Questo capitolo studia le equazioni del primo tipo, in cui la derivata è una funzione data di $x$ e $y$.

::: definition def:ode-first-order (Equazione differenziale del primo ordine)
Sia $D \subseteq \mathbb{R}^2$ e sia $f : D \to \mathbb{R}$. L'equazione $y' = f(x, y)$ è un'**equazione differenziale** del primo ordine. Una soluzione su un intervallo $I$ con più di un punto è una funzione derivabile $y : I \to \mathbb{R}$ tale che $(x, y(x)) \in D$ e $y'(x) = f(x, y(x))$ per ogni $x \in I$.
:::

::: lean def:ode-first-order
:::

L'ordine di un'equazione è l'ordine della derivata più alta che vi compare, quindi $y'' = -y$ ha ordine 2. In $y' = f(x, y)$ la lettera $y$ svolge due ruoli: a sinistra è la funzione incognita, a destra è la seconda variabile di $f$. Una soluzione $y$ trasforma l'equazione in un'identità in $x$.

Un'equazione ha molte soluzioni, come una funzione ha molte primitive. Un valore della soluzione ne sceglie una.

::: definition def:solution-ivp (Problema di Cauchy)
Sia $f : D \to \mathbb{R}$ e $(x_0, y_0) \in D$. Il **problema di Cauchy**
$$ y' = f(x, y), \qquad y(x_0) = y_0 $$ {#eq:ode-ivp}
chiede una soluzione $y$ di $y' = f(x, y)$ su un intervallo $I$ che contiene $x_0$, con $y(x_0) = y_0$. La condizione $y(x_0) = y_0$ è la **condizione iniziale**.
:::

::: example ex:ode-antiderivative (Un'equazione senza y a destra)
Sia $g$ continua su un intervallo $I$ e sia $x_0 \in I$. Il problema $y' = g(x)$, $y(x_0) = y_0$ ha la soluzione $y(x) = y_0 + \int_{x_0}^x g(t)\,dt$ su $I$, per il @thm:ftc-first. Non ha altra soluzione su $I$: se $z$ è una seconda, allora $(y - z)' = 0$, quindi $y - z$ è costante per la @prop:zero-derivative-constant, e la costante è $y(x_0) - z(x_0) = 0$. Quindi un'equazione differenziale è una forma più generale di integrale, e la sua teoria deve contenere la teoria dell'integrale.
:::

## Campi di direzioni

L'equazione $y' = f(x, y)$ dà, in ogni punto $(x, y)$ di $D$, la pendenza $f(x, y)$ che una soluzione per quel punto deve avere. Disegna in molti punti un breve segmento con questa pendenza. Il disegno è il **campo di direzioni** dell'equazione. Una soluzione è una curva che è tangente, in ciascuno dei suoi punti, al segmento del campo in quel punto. Nella @fig:ode-direction-field l'equazione è $y' = y - x$. Sulla retta $y = x + c$ la pendenza è $c$ ovunque, quindi i segmenti lungo ciascuna di tali rette sono paralleli. Curve di uguale pendenza come queste si dicono isocline, e permettono di disegnare in fretta il campo a mano.

Il campo della @fig:ode-direction-field mostra qualcosa delle soluzioni $x + 1 + Ce^x$ che troveremo nella @sec:ode-linear. Sulla retta $y = x + 1$ la pendenza è 1, la pendenza della retta stessa, quindi questa retta è una soluzione. Al di sopra di essa le pendenze sono maggiori di 1, quindi una soluzione che parte sopra la retta si allontana da essa verso l'alto, e una che parte sotto si allontana verso il basso. Una piccola variazione del dato iniziale cresce: in $x = 3$ le soluzioni con $C = \pm 0.1$ distano $0.1 e^3 = 2.0$ dalla retta.

::: example ex:ode-tan (Una soluzione su un intervallo limitato)
Sia $y = \tan x$ su $(-\pi/2, \pi/2)$. Per l'@eq:elem-tan-derivative, $y' = 1 + \tan^2 x = 1 + y^2$, e $y(0) = 0$. Quindi $\tan$ risolve il problema $y' = 1 + y^2$, $y(0) = 0$. Il secondo membro $1 + y^2$ è definito e regolare su tutto $\mathbb{R}^2$, eppure questa soluzione esiste solo su un intervallo di lunghezza $\pi$: tende a $\pm \infty$ agli estremi. La pendenza $1 + y^2$ cresce così rapidamente con $y$ che la soluzione raggiunge l'infinito in tempo finito. Un teorema di esistenza può quindi dare una soluzione solo su un intervallo che dipende dall'equazione.
:::

::: check chk:ode-intro
1. Dimostra che $y = Ce^{x^2}$ risolve $y' = 2xy$ per ogni numero reale $C$, e trova la soluzione con $y(0) = 3$.
2. Quale pendenza ha il campo di direzioni di $y' = x^2 + y^2$ in $(1, 2)$? In quali punti la pendenza è 0?
3. Risolvi $y' = \cos x$, $y(0) = 2$.
:::
