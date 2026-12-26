---
title: Punti fissi iperbolici
source: content/N10-dynamical-systems/02-hartman-grobman/02-hgr-hyperbolic.md
source_hash: "3be8a259"
translator: agent
reviewed_by: ""
---

Vicino a un punto fisso $p$ un'applicazione di classe $C^1$ è vicina alla sua derivata: $f(p + y) = p + Df(p) y + o(|y|)$. Questa sezione si chiede quando la derivata decide il comportamento delle orbite vicino a $p$, e risponde nel caso più semplice, in cui la derivata contrae.

## La definizione

::: definition def:hgr-hyperbolic-fixed-point (Punto fisso iperbolico)
Sia $f$ un'applicazione di classe $C^1$ da un aperto $U \subseteq \mathbb{R}^n$ a $\mathbb{R}^n$ con un punto fisso $p$, e sia $A = Df(p)$ invertibile. Il punto $p$ è un **punto fisso iperbolico** se $A$ è un'applicazione lineare iperbolica (@def:hgr-hyperbolic-linear). Un punto periodico $p$ di periodo minimo $k$ è un punto periodico iperbolico se è un punto fisso iperbolico di $f^k$.
:::

Un punto fisso iperbolico è un *pozzo* se ogni autovalore di $A$ ha modulo minore di $1$, una *sorgente* se ogni autovalore ha modulo maggiore di $1$, e una *sella* negli altri casi. In dimensione uno, $A = f'(p)$, e i pozzi e le sorgenti sono i punti fissi attrattivi e repulsivi del @thm:orb-attracting e della @prop:orb-repelling con $f'(p) \ne 0$. I punti fissi neutri della @sec:orb-cobweb sono quelli che non sono iperbolici. Per la @prop:orb-cycle-derivative, $D(f^k)(p) = Df(f^{k-1}(p)) \cdots Df(f(p)) \, Df(p)$, e per la regola della catena le matrici nei diversi punti di un ciclo sono simili, quindi tutti i punti di un ciclo sono iperbolici oppure nessuno lo è.

::: example ex:hgr-henon (I punti fissi dell'applicazione di Hénon)
L'applicazione di Hénon [@henon1976] è
$$ H(x, y) = (1 - a x^2 + y, \ b x) , $$ {#eq:hgr-henon}
con $a = 1.4$ e $b = 0.3$. Un punto fisso soddisfa $y = bx$ e $a x^2 + (1 - b) x - 1 = 0$, quindi
$$ x = \frac{-(1 - b) \pm \sqrt{(1 - b)^2 + 4a}}{2a} , $$
cioè $x_+ = 0.6314$ e $x_- = -1.1314$. La derivata è la matrice con righe $(-2ax, 1)$ e $(b, 0)$, con traccia $-2ax$ e determinante $-b$. In $p_+ = (0.6314, 0.1894)$ i suoi autovalori sono $-1.9237$ e $0.1559$, quindi $p_+$ è una sella, con una riflessione sul lato instabile. In $p_- = (-1.1314, -0.3394)$ sono $3.2598$ e $-0.0920$, e anche $p_-$ è una sella. La @fig:hgr-opening mostra le orbite vicino a $p_+$.
:::

## Flussi e loro applicazioni al tempo uno

Un flusso e la sua applicazione al tempo uno hanno gli stessi equilibri e punti fissi, e la stessa nozione di iperbolicità.

::: proposition prop:hgr-time-one (L'applicazione al tempo uno in un equilibrio)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ con $\mathbf{f}$ di classe $C^1$, sia $B = D\mathbf{f}(\mathbf{p})$ e sia $\varphi_1$ l'applicazione al tempo uno del flusso. Allora $D\varphi_1(\mathbf{p}) = e^{B}$, e $\mathbf{p}$ è un punto fisso iperbolico di $\varphi_1$ se e solo se è un equilibrio iperbolico (@def:lzn-hyperbolic). Il sottospazio stabile di $e^B$ è il sottospazio stabile di $B$, e lo stesso vale per i sottospazi instabili.
:::

::: proof
Per la @prop:lzn-flow-derivative, $D\varphi_t(\mathbf{p}) = e^{tB}$. Se $\mu$ è un autovalore di $B$, allora $e^{\mu}$ è un autovalore di $e^B$, con lo stesso autospazio generalizzato, e ogni autovalore di $e^B$ si ottiene così. Poiché $|e^{\mu}| = e^{\operatorname{Re} \mu}$, il modulo è minore di $1$, uguale a $1$ o maggiore di $1$ quando $\operatorname{Re} \mu$ è negativo, nullo o positivo.
:::

Il viceversa non vale per le applicazioni che non sono applicazioni al tempo uno. L'applicazione del piano $(x, y) \mapsto (-2x, y/2)$ è una sella iperbolica, ma nessun flusso lineare la ha come applicazione al tempo uno, come si osserva alla fine della @sec:hgr-linear-maps. La @fig:hgr-time-one confronta un flusso vicino a una sella con le orbite della sua applicazione al tempo uno.

::: figure fig:hgr-time-one {fig=n10-hgr-time-one panels=2 width=1.0}
(a) Soluzioni del sistema $x' = -x$, $y' = y + x^2$ vicino alla sua sella nell'origine, con la curva stabile $y = -x^2/3$ e la curva instabile $x = 0$ in colore. (b) Orbite dell'applicazione al tempo uno dello stesso sistema: sono i punti in cui le soluzioni passano agli istanti interi, e stanno sulle curve del riquadro (a).
:::

## I pozzi attraggono

La norma adattata trasforma la contrazione lineare in una contrazione di $f$ vicino a $p$.

::: proposition prop:hgr-sink (I pozzi attraggono)
Sia $p$ un pozzo di un'applicazione $f$ di classe $C^1$, e siano $\lambda < 1$ e la norma $\lVert \cdot \rVert$ come nel @thm:hgr-adapted-norm per $A = Df(p)$, con $E^s = \mathbb{R}^n$. Per ogni $\mu$ con $\lambda < \mu < 1$ esiste $r > 0$ tale che la palla $B$ di raggio $r$ attorno a $p$ in questa norma soddisfa $f(B) \subseteq B$, e
$$ \lVert f^k(x) - p \rVert \le \mu^k \lVert x - p \rVert \qquad (x \in B, \ k \ge 0) . $$
:::

::: proof
Scrivi $f(p + y) = p + Ay + R(y)$. Allora $DR(0) = 0$, e poiché $DR$ è continua esiste $r > 0$ tale che $\lVert DR(y) \rVert \le \mu - \lambda$ per $\lVert y \rVert \le r$. La palla è convessa, quindi la disuguaglianza del valor medio (@thm:bder-mean-value) dà $\lVert R(y) \rVert \le (\mu - \lambda) \lVert y \rVert$ in essa. Allora $\lVert f(p + y) - p \rVert \le \lambda \lVert y \rVert + (\mu - \lambda) \lVert y \rVert = \mu \lVert y \rVert$, quindi $f(B) \subseteq B$, e per induzione vale la stima.
:::

La proposizione è la forma del @thm:lzn-attracting per le applicazioni, e in dimensione uno è il @thm:orb-attracting. Una sorgente è un pozzo di $f^{-1}$, che esiste vicino a $p$ per il teorema della funzione inversa (@thm:bder-inverse-function), quindi ogni punto vicino a una sorgente diverso da $p$ esce da un intorno fissato. Una sella è più complicata: alcuni punti tendono a $p$, la maggior parte se ne allontana, e la sezione seguente mostra che il quadro è comunque quello dell'applicazione lineare.

::: check chk:hgr-hyperbolic
1. Classifica il punto fisso $0$ di $(x, y) \mapsto (x/2 + y^2, 3y + x^3)$.
2. Trova i punti fissi dell'applicazione di Hénon per $a = 0$ e $b = 0.3$, e classificali.
3. Il sistema $x' = -x$, $y' = -2y$ ha come applicazione al tempo uno $(x, y) \mapsto (e^{-1} x, e^{-2} y)$. L'origine è un pozzo di questa applicazione?
:::
