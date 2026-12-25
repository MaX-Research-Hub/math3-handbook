---
title: Equazioni lineari del primo ordine
source: content/N1-calculus/17-differential-equations/04-ode-linear.md
source_hash: "8f4f85b8"
translator: agent
reviewed_by: ""
---

Un'equazione della forma
$$ y' + p(x)\, y = q(x) , $$ {#eq:ode-linear}
con funzioni $p$ e $q$ su un intervallo $I$, è un'**equazione differenziale lineare** del primo ordine. È lineare perché $y$ e $y'$ compaiono solo alla prima potenza e non sono moltiplicate tra loro. Se $q = 0$, l'equazione è omogenea. Le equazioni $y' = ky$ e $y' = y - x$ sono lineari; $y' = y^2$ non lo è.

Nella dimostrazione del @thm:exp-ode-unique abbiamo moltiplicato $y' - ky$ per $e^{-kx}$ e riconosciuto una derivata. Lo stesso funziona qui. Sia $P$ una primitiva di $p$. Per la regola del prodotto e la regola della catena,
$$ \big( e^{P(x)} y \big)' = e^{P(x)} \big( y' + p(x) y \big) . $$
Dunque, dopo la moltiplicazione per $e^{P(x)}$, il primo membro dell'@eq:ode-linear è la derivata di $e^{P} y$. Il fattore $e^{P(x)}$ è un **fattore integrante**.

::: theorem thm:linear-first-order (Equazioni lineari del primo ordine)
Siano $p$ e $q$ continue su un intervallo $I$, sia $x_0 \in I$ e $y_0 \in \mathbb{R}$, e sia $P(x) = \int_{x_0}^x p(t)\,dt$. Il problema $y' + p(x)y = q(x)$, $y(x_0) = y_0$ ha esattamente una soluzione su $I$, cioè
$$ y(x) = e^{-P(x)} \left( y_0 + \int_{x_0}^x e^{P(t)} q(t)\,dt \right) . $$ {#eq:ode-linear-solution}
:::

::: proof
Per il @thm:ftc-first, $P$ è derivabile con $P' = p$, e la funzione $Q(x) = \int_{x_0}^x e^{P(t)} q(t)\,dt$ è derivabile con $Q' = e^{P} q$, poiché $e^{P} q$ è continua. Quindi $y = e^{-P}(y_0 + Q)$ è derivabile, e
$$ y' = -p\, e^{-P} (y_0 + Q) + e^{-P} e^{P} q = -p\,y + q . $$
Inoltre $y(x_0) = e^0 (y_0 + 0) = y_0$. Sia ora $z$ una qualsiasi soluzione su $I$. Allora $(e^{P} z)' = e^{P}(z' + pz) = e^{P} q = Q'$, quindi $e^{P} z - Q$ è costante su $I$ per la @prop:zero-derivative-constant. In $x_0$ il suo valore è $y_0$. Quindi $e^{P} z = y_0 + Q$, e $z = y$.
:::

::: lean thm:linear-first-order
:::

A differenza della soluzione di $y' = y^2$ nell'@ex:ode-separable-blowup, la soluzione di un'equazione lineare esiste su tutto l'intervallo in cui $p$ e $q$ sono continue. La formula @eq:ode-linear-solution mostra anche la struttura di tutte le soluzioni. Con una costante arbitraria $C$ al posto di $y_0$ essa dà una soluzione particolare più $Ce^{-P}$, e le funzioni $Ce^{-P}$ sono le soluzioni dell'equazione omogenea. La differenza di due soluzioni dell'@eq:ode-linear risolve l'equazione omogenea, come per i sistemi lineari in algebra.

::: example ex:ode-linear-direction (L'equazione del campo di direzioni)
L'equazione $y' = y - x$ della @fig:ode-direction-field è $y' - y = -x$, con $p = -1$ e $q = -x$. Un fattore integrante è $e^{-x}$, e $(e^{-x} y)' = -x e^{-x}$. Per integrazione per parti si ha $\int -x e^{-x}\,dx = (x + 1) e^{-x} + C$, quindi $e^{-x} y = (x + 1)e^{-x} + C$ e
$$ y = x + 1 + Ce^x . $$
Queste sono le curve della @fig:ode-direction-field, e con $C = 0$ si ottiene la retta $y = x + 1$.
:::

::: example ex:ode-forced (Un'equazione forzata)
Risolvi $y' + y = \sin x$. Qui $P = x$, e cerchiamo anzitutto una soluzione della forma $a \sin x + b \cos x$. La sua derivata è $a \cos x - b \sin x$, quindi $y' + y = (a - b)\sin x + (a + b)\cos x$. Questa è $\sin x$ quando $a - b = 1$ e $a + b = 0$, cioè $a = \tfrac12$ e $b = -\tfrac12$. Tutte le soluzioni sono
$$ y(x) = \tfrac12 (\sin x - \cos x) + Ce^{-x}, \qquad C = y(0) + \tfrac12 . $$
Il termine $Ce^{-x}$ conserva la memoria del dato iniziale, e si spegne. Dopo poche unità di $x$ ogni soluzione segue la soluzione periodica $\tfrac12(\sin x - \cos x)$, come mostra la @fig:ode-integrating-factor. Per $x = 5$ il termine di memoria è minore di $e^{-5}|C| = 0.0067\,|C|$.
:::

::: figure fig:ode-integrating-factor {fig=n1-integrating-factor width=0.8}
Soluzioni di $y' + y = \sin x$ su $[0, 12]$ con $y(0) = -2, -1, 0, 1, 2$, e la soluzione periodica $\tfrac12(\sin x - \cos x)$ (a colori). La differenza fra una soluzione e quella periodica è $Ce^{-x}$, quindi tutte le curve si avvicinano a quella colorata.
:::

Un modello di questo tipo è una stanza riscaldata dal sole, la cui temperatura $y$ segue quella esterna con un ritardo. Un altro è la legge di raffreddamento di Newton $T' = -k(T - A)$ per un corpo in una stanza alla temperatura $A$ (@exr:ode-cooling).

::: check chk:ode-linear
1. Risolvi $y' + 2y = 4$, $y(0) = 0$.
2. Risolvi $y' - y/x = x$ su $(0, \infty)$. Usa il fattore integrante $1/x$.
3. Spiega con l'@ex:ode-forced perché ogni soluzione di $y' + y = \sin x$ soddisfa $\left| y(x) - \tfrac12 (\sin x - \cos x) \right| = \left| y(0) + \tfrac12 \right| e^{-x}$.
:::
