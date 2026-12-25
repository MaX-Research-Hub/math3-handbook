---
title: Equazioni autonome e retta di fase
source: content/N4-ordinary-differential-equations/01-first-order/05-foe-phase-line.md
source_hash: "e2266565"
translator: agent
reviewed_by: ""
---

L'equazione logistica $y' = ry(1 - y/K)$ ha un secondo membro che non dipende da $t$. Per queste equazioni il campo di direzioni è lo stesso su ogni retta verticale, e un disegno su una sola retta descrive tutte le soluzioni. Questa sezione rende precisa questa frase.

::: definition def:foe-autonomous (Equazione autonoma)
Un'equazione $y' = f(y)$, il cui secondo membro dipende da $y$ e non da $t$, è un'**equazione autonoma**. Supponiamo che $f$ sia di classe $C^1$ su un intervallo aperto $I$, in modo che $f$ sia localmente lipschitziana e il @thm:picard-lindelof dia un'unica soluzione per ogni punto di $\mathbb{R} \times I$.
:::

::: lean def:foe-autonomous
:::

Se $y$ è una soluzione di un'equazione autonoma, allora anche ogni traslazione $t \mapsto y(t - s)$ lo è, poiché $\frac{d}{dt} y(t - s) = f(y(t - s))$. Quindi le soluzioni con $y(t_0) = y_0$ sono traslazioni della soluzione con $y(0) = y_0$, ed basta studiare il tempo iniziale $0$.

::: definition def:foe-equilibrium (Equilibrio)
Un punto $c \in I$ con $f(c) = 0$ è un **equilibrio** di $y' = f(y)$. La funzione costante $y = c$ è allora una soluzione, detta soluzione di equilibrio.
:::

::: lean def:foe-equilibrium
:::

## Il comportamento di una soluzione

::: theorem thm:foe-phase-line (Soluzioni di un'equazione autonoma)
Sia $f$ di classe $C^1$ su un intervallo aperto $I$, e sia $y$ una soluzione di $y' = f(y)$ con $y(0) = y_0$, sul suo più grande intervallo di esistenza.

1. Se $f(y_0) = 0$, allora $y$ è la costante $y_0$.
2. Se $f(y_0) \ne 0$, allora $f(y(t))$ ha il segno di $f(y_0)$ per ogni $t$, e $y$ è strettamente monotona.
3. Siano $a < y_0 < b$ equilibri con $f > 0$ su $(a, b)$. Allora $y$ esiste per ogni $t \in \mathbb{R}$, cresce, e $y(t) \to b$ per $t \to \infty$ e $y(t) \to a$ per $t \to -\infty$. Lo stesso vale con $f < 0$ su $(a, b)$, con i ruoli di $a$ e $b$ scambiati.
:::

::: proof
1. La costante $y_0$ è una soluzione, e le soluzioni sono uniche.

2. Se $f(y(t_1)) = 0$ per un certo $t_1$, allora $y(t_1)$ è un equilibrio e, per l'unicità, $y$ è la costante $y(t_1)$. Allora $f(y_0) = 0$, il che è falso. Quindi la funzione continua $t \mapsto f(y(t))$ non ha zeri e, per il teorema dei valori intermedi, ha sempre lo stesso segno. Poiché $y' = f(y)$, la funzione $y$ è strettamente monotona.

3. La soluzione non può raggiungere né $a$ né $b$, per la parte 2, quindi resta in $(a, b)$ e cresce. Sia $L$ la costante di Lipschitz di $f$ su $[a, b]$. Definiamo
$$ G(z) = \int_{y_0}^{z} \frac{ds}{f(s)} \qquad (a < z < b) . $$ {#eq:foe-time-map}
Per la regola della catena, $\frac{d}{dt} G(y(t)) = y'(t)/f(y(t)) = 1$, quindi $G(y(t)) = t$ per ogni $t$ nell'intervallo di esistenza. Ora $0 < f(s) = f(s) - f(b) \le L (b - s)$ per $s < b$, quindi
$$ G(z) \ge \int_{y_0}^{z} \frac{ds}{L (b - s)} = \frac{1}{L} \ln \frac{b - y_0}{b - z} \to \infty \quad (z \to b) . $$
La soluzione esiste per ogni $t$. Per vederlo, poniamo $g = f$ su $[a, b]$ e $g = 0$ all'esterno. Poiché $f(a) = f(b) = 0$, la funzione $g$ è continua e lipschitziana con costante $L$ su tutto $\mathbb{R}$, quindi per il @thm:cmap-picard-lindelof l'equazione $y' = g(y)$ ha una soluzione con $y(0) = y_0$ su ogni intervallo $[-T, T]$. Per la parte 2 applicata a $g$, essa resta in $(a, b)$, dove $g = f$, quindi è la nostra soluzione. Essendo crescente e limitata, $y$ ha un limite $y_\infty \le b$ per $t \to \infty$. Se $y_\infty < b$, allora $G(y(t)) \le G(y_\infty) < \infty$ per ogni $t$, il che contraddice $G(y(t)) = t$. Quindi $y_\infty = b$. Il limite a $-\infty$ è $a$ con lo stesso ragionamento usando $f(s) - f(a) \le L(s - a)$.
:::

La parte 3 usa la condizione di Lipschitz negli equilibri. Senza di essa, una soluzione può raggiungere un equilibrio in tempo finito, come mostra l'@exr:foe-continuous-f per $y' = -2\sqrt{|y|}$.

La formula $G(y(t)) = t$ è la soluzione dell'equazione a variabili separabili $dy/f(y) = dt$. Il teorema la usa solo per misurare il tempo, senza bisogno di invertire $G$.

## La retta di fase

Per il @thm:foe-phase-line, il comportamento di ogni soluzione è determinato dagli equilibri e dal segno di $f$ tra essi. Lo rappresentiamo su una retta. La **retta di fase** di $y' = f(y)$ è l'intervallo $I$ con gli equilibri segnati come punti, e con una freccia su ogni intervallo tra equilibri: verso l'alto dove $f > 0$ e verso il basso dove $f < 0$.

::: example ex:foe-phase-line (Una cubica)
Per $y' = y(1 - y)(y - 2)$ gli equilibri sono $0$, $1$ e $2$. Il segno di $f$ è $+$ su $(-\infty, 0)$, $-$ su $(0, 1)$, $+$ su $(1, 2)$ e $-$ su $(2, \infty)$. Quindi le soluzioni comprese tra $0$ e $1$ decrescono verso $0$, e quelle comprese tra $1$ e $2$ crescono verso $2$; andando indietro nel tempo, tutte tendono a $1$. Una soluzione maggiore di $2$ decresce verso $2$, e una soluzione minore di $0$ cresce verso $0$; andando indietro nel tempo, entrambe divergono in tempo finito, come per $y' = -y^3$. La @fig:foe-phase-line mostra la retta di fase a sinistra delle soluzioni.
:::

::: figure fig:foe-phase-line {fig=n4-foe-phase-line width=0.8}
Soluzioni di $y' = y(1 - y)(y - 2)$ e la sua retta di fase (sinistra). Gli equilibri $0$ e $2$ attraggono, e l'equilibrio $1$ respinge. In ogni striscia tra due equilibri le soluzioni sono traslate l'una dell'altra.
:::

Un equilibrio $c$ è un [pozzo]{.idx} se le soluzioni vicine da entrambe le parti tendono a $c$, ed è una [sorgente]{.idx} se si allontanano da entrambe le parti. È [semistabile]{.idx} se tendono a $c$ da un lato e si allontanano dall'altro. Queste parole sono versioni locali della stabilità, che il Capitolo 10 definisce per i sistemi.

::: proposition prop:foe-sign-test (Il criterio della derivata)
Sia $c$ un equilibrio di $y' = f(y)$. Se $f'(c) < 0$, allora $c$ è un pozzo. Se $f'(c) > 0$, allora $c$ è una sorgente.
:::

::: proof
Se $f'(c) < 0$, allora $f(y)/(y - c) \to f'(c) < 0$ per $y \to c$, quindi esiste $\delta > 0$ con $f > 0$ su $(c - \delta, c)$ e $f < 0$ su $(c, c + \delta)$. Per la parte 3 del @thm:foe-phase-line, le soluzioni che partono in questi due intervalli tendono a $c$. Il caso $f'(c) > 0$ è analogo con i segni invertiti e il limite a $-\infty$.
:::

Quando $f'(c) = 0$ il criterio non dice nulla. Le tre equazioni $y' = -y^3$, $y' = y^3$ e $y' = y^2$ hanno tutte $f'(0) = 0$, e $0$ è rispettivamente un pozzo, una sorgente e un equilibrio semistabile. Vicino a un pozzo, una soluzione di $y' = f(y)$ soddisfa $y - c \approx C e^{f'(c) t}$, quindi il numero $-f'(c)$ è il tasso di avvicinamento. Per $y' = -y^3$ l'avvicinamento è più lento di qualsiasi esponenziale: la soluzione $y = 1/\sqrt{2t + 1}$ tende a $0$ come $t^{-1/2}$.

::: pitfall pit:foe-equilibrium-in-time
Una soluzione non raggiunge un pozzo in tempo finito, e il teorema lo dimostra: la soluzione di equilibrio è l'unica che passa per $c$. I grafici di soluzioni numeriche spesso sembrano raggiungere l'equilibrio, perché la distanza diventa minore dello spessore della linea. L'affermazione «la soluzione raggiunge $c$ a $t = 3$» è falsa ogni volta che $f$ è lipschitziana vicino a $c$.
:::

## La pesca

Sia $y$ una popolazione di pesci, misurata prendendo come unità la capacità portante, con crescita logistica a tasso $1$, da cui si pesca a tasso costante $h \ge 0$:
$$ y' = y (1 - y) - h . $$ {#eq:foe-harvest}
Gli equilibri sono le soluzioni di $y^2 - y + h = 0$. Per $h < \tfrac14$ ce ne sono due,
$$ y_\pm = \frac{1 \pm \sqrt{1 - 4h}}{2} , $$
e $f > 0$ tra i due. Quindi il maggiore $y_+$ è un pozzo e il minore $y_-$ è una sorgente. Una popolazione sopra $y_-$ sopravvive e tende a $y_+$. Una popolazione sotto $y_-$ decresce e raggiunge $0$ in tempo finito, cioè i pesci si estinguono. Per $h = 0.16$ i due equilibri sono $0.2$ e $0.8$. La @fig:foe-harvest mostra questo caso e due tassi maggiori.

::: figure fig:foe-harvest {fig=n4-foe-harvest width=1.0}
Soluzioni di $y' = y(1 - y) - h$ per $h = 0.16$ (sinistra), $h = 0.25$ (centro) e $h = 0.3$ (destra). Il pozzo e la sorgente si incontrano in $y = \tfrac12$ quando $h = \tfrac14$ e poi scompaiono, e tutte le soluzioni raggiungono $0$.
:::

Per $h = \tfrac14$ i due equilibri si incontrano in $\tfrac12$, dove $f'(\tfrac12) = 0$: l'equilibrio è semistabile. Per $h > \tfrac14$ non ci sono equilibri, $f < 0$ ovunque, e ogni popolazione si estingue. La massima pesca che la popolazione può sopportare per sempre è $h = \tfrac14$, il massimo di $y(1 - y)$; nelle unità dell'equazione logistica $y' = ry(1 - y/K)$ è $rK/4$, il [prelievo massimo sostenibile]{.idx}. Pescare a quel tasso è stare sul limite: una piccola perdita di pesci porta la popolazione sotto il punto semistabile, e la popolazione crolla. Il cambiamento in $h = \frac14$ è l'argomento della sezione successiva.

::: check chk:foe-phase-line
1. Disegna la retta di fase di $y' = \sin y$ e classifica i suoi equilibri.
2. Per $y' = y^2(1 - y)$, a quale equilibrio il criterio della derivata non si applica, e di che tipo è?
3. Nell'@eq:foe-harvest con $h = 0.16$ e $y(0) = 0.1$, la popolazione sopravvive?
:::
