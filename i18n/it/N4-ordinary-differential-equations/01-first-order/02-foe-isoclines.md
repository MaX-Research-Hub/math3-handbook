---
title: Campo di direzioni e isocline
source: content/N4-ordinary-differential-equations/01-first-order/02-foe-isoclines.md
source_hash: "6e2fbbf4"
translator: agent
reviewed_by: ""
---

Il [[direction-field|campo di direzioni]] di $y' = f(t, y)$ disegna in ogni punto $(t, y)$ un breve segmento con pendenza $f(t, y)$. Una soluzione è una curva che è tangente al segmento in ciascuno dei suoi punti. Un programma disegna il campo su una griglia. A mano conviene disegnare le curve su cui la pendenza è costante.

::: definition def:foe-isocline (Isoclina)
Sia $f$ una funzione su un insieme aperto $U$ del piano e sia $c$ un numero reale. L'**isoclina** di pendenza $c$ dell'equazione $y' = f(t, y)$ è l'insieme
$$ \{ (t, y) \in U : f(t, y) = c \} . $$
L'isoclina di pendenza $0$ è la [nullclina]{.idx}.
:::

::: lean def:foe-isocline
:::

Su un'isoclina tutti i segmenti del campo sono paralleli, quindi basta disegnare l'isoclina e qualche segmento parallelo su di essa. Una soluzione attraversa l'isoclina di pendenza $c$ con pendenza $c$. In un punto della nullclina una soluzione ha una tangente orizzontale. Da ciascuna parte della nullclina il segno di $f$ è costante, se $f$ è continua e quella parte è connessa, quindi le soluzioni crescono da una parte e decrescono dall'altra.

::: example ex:foe-circles (Isocline che sono circonferenze)
Per $y' = t^2 + y^2$ l'isoclina di pendenza $c > 0$ è la circonferenza di raggio $\sqrt{c}$ centrata nell'origine, e la nullclina è solo l'origine. La @fig:foe-isoclines mostra quattro circonferenze con i loro segmenti. Le pendenze sono positive tranne nell'origine, quindi ogni soluzione cresce. Vicino all'origine una soluzione è piatta, e lontano dall'origine è ripida. La soluzione per l'origine è dispari, poiché il campo non cambia con $(t, y) \mapsto (-t, -y)$. Esce dal disegno in entrambe le direzioni. Il Capitolo 3 mostra che essa esiste solo su un intervallo limitato.
:::

::: figure fig:foe-isoclines {fig=n4-foe-isoclines width=0.5}
Le isocline $t^2 + y^2 = c$ di $y' = t^2 + y^2$ per $c = \tfrac14, 1, \tfrac94, 4$ (circonferenze tratteggiate), con segmenti di pendenza $c$ su ciascuna. La soluzione per $(0, 0)$ è piatta nell'origine e diventa più ripida man mano che attraversa le circonferenze più grandi.
:::

## Barriere

Le isocline suggeriscono dove vanno le soluzioni, e un semplice confronto rende precisa l'idea. Una curva che le soluzioni possono attraversare in un solo verso è una barriera.

::: proposition prop:foe-fences (Barriere)
Sia $f$ continua su un insieme aperto $U$, sia $J = [t_0, t_1)$ e sia $\alpha \colon J \to \mathbb{R}$ derivabile con grafico in $U$. Sia $y$ una soluzione di $y' = f(t, y)$ su $J$.

1. Se $\alpha'(t) < f(t, \alpha(t))$ per ogni $t \in J$ e $y(t_0) \ge \alpha(t_0)$, allora $y(t) > \alpha(t)$ per ogni $t \in (t_0, t_1)$.
2. Se $\alpha'(t) > f(t, \alpha(t))$ per ogni $t \in J$ e $y(t_0) \le \alpha(t_0)$, allora $y(t) < \alpha(t)$ per ogni $t \in (t_0, t_1)$.
:::

Nel primo caso $\alpha$ è una [barriera inferiore]{.idx}, e nel secondo caso è una [barriera superiore]{.idx}.

::: proof
Dimostriamo il primo enunciato. Il secondo segue dal primo per $-y$ e $-\alpha$, che riguardano l'equazione $y' = -f(t, -y)$ e la disuguaglianza invertita. Sia $d = y - \alpha$, una funzione derivabile con $d(t_0) \ge 0$. In ogni punto $s$ con $d(s) = 0$ si ha $y(s) = \alpha(s)$, quindi
$$ d'(s) = f(s, \alpha(s)) - \alpha'(s) > 0 . $$
Se $d(t_0) = 0$, ciò dà $d > 0$ su un intervallo $(t_0, t_0 + \delta)$. Se $d(t_0) > 0$, lo stesso vale per continuità. Supponiamo che $d$ abbia uno zero in $(t_0, t_1)$ e sia $s$ il più piccolo zero maggiore di $t_0 + \delta/2$. Esso esiste, poiché l'insieme degli zeri di $d$ è chiuso. Allora $d > 0$ su $(t_0, s)$ e $d(s) = 0$, quindi $d'(s) = \lim_{h \to 0^+} (d(s) - d(s - h))/h \le 0$. Ciò contraddice $d'(s) > 0$.
:::

La dimostrazione non richiede una condizione di Lipschitz, perché le disuguaglianze sono strette. Una regione con una barriera inferiore in basso e una barriera superiore in alto è un [imbuto]{.idx}: una soluzione che vi entra vi resta dentro. Una regione con una barriera superiore in basso e una barriera inferiore in alto è un [antimbuto]{.idx}: le soluzioni ne escono attraverso entrambe le barriere. I nomi sono quelli del libro di Hubbard e West [@hubbard1991].

## Il nostro esempio

Applichiamo le barriere all'equazione della @fig:foe-opening,
$$ y' = y^2 - t . $$ {#eq:foe-running}
La sua isoclina di pendenza $c$ è la parabola $t = y^2 - c$. La nullclina $t = y^2$ ha due rami, $y = \sqrt{t}$ e $y = -\sqrt{t}$. Tra i due $f < 0$ e le soluzioni decrescono. Fuori $f > 0$ e le soluzioni crescono.

::: example ex:foe-funnel (Un imbuto lungo il ramo inferiore)
Sia $\alpha(t) = -\sqrt{t}$ e $\beta(t) = -\sqrt{t - 1}$ per $t > \tfrac54$. Allora $\alpha < \beta$ e
$$ \alpha'(t) = -\frac{1}{2\sqrt{t}} < 0 = f(t, \alpha(t)) , \qquad \beta'(t) = -\frac{1}{2\sqrt{t - 1}} > -1 = f(t, \beta(t)) , $$
dove l'ultima disuguaglianza è $\sqrt{t - 1} > \tfrac12$. Quindi $\alpha$ è una barriera inferiore e $\beta$ è una barriera superiore, e per la @prop:foe-fences una soluzione con $\alpha(t_0) \le y(t_0) \le \beta(t_0)$ per un certo $t_0 > \tfrac54$ resta tra le due per tutti i valori successivi di $t$ per i quali esiste. L'ampiezza dell'imbuto è
$$ \sqrt{t} - \sqrt{t - 1} = \frac{1}{\sqrt{t} + \sqrt{t - 1}} \to 0 , $$
quindi ogni soluzione nell'imbuto soddisfa $y(t) + \sqrt{t} \to 0$. Le soluzioni con $y(0) = -2, -1, 0, \tfrac12$ nella @fig:foe-opening entrano tutte in questo imbuto.
:::

::: example ex:foe-antifunnel (Un antimbuto lungo il ramo superiore)
Sia $\alpha(t) = \sqrt{t}$ e $\beta(t) = \sqrt{t + 1}$ per $t \ge 0$. Ora $\alpha'(t) = 1/(2\sqrt{t}) > 0 = f(t, \alpha(t))$ per $t > 0$, e $\beta'(t) = 1/(2\sqrt{t + 1}) < 1 = f(t, \beta(t))$. Quindi $\alpha$ è una barriera superiore in basso e $\beta$ è una barriera inferiore in alto, e la regione tra le due è un antimbuto. Mostriamo che esattamente una soluzione vi resta dentro per ogni $t \ge 0$.

Unicità. Siano $y_1 > y_2$ due soluzioni che vi restano dentro e sia $d = y_1 - y_2 > 0$. Allora $d' = y_1^2 - y_2^2 = (y_1 + y_2) d \ge 2 \sqrt{t} \, d \ge 2d$ per $t \ge 1$, quindi $d(t) \ge d(1) e^{2(t - 1)}$ cresce senza limite. Ma $d(t) \le \beta(t) - \alpha(t) \to 0$, contraddizione.

Esistenza. Sia $A$ l'insieme degli $y_0 \in [0, 1]$ la cui soluzione esce dall'antimbuto attraverso $\alpha$, e $B$ l'insieme di quelli la cui soluzione esce attraverso $\beta$. Una soluzione che esce attraversa la barriera con una differenza di pendenze non nulla, quindi una soluzione vicina esce attraverso la stessa barriera. Con la dipendenza continua della soluzione da $y_0$ (@thm:cmap-dependence, applicata su una regione limitata dove $f$ è lipschitziana) ciò mostra che $A$ e $B$ sono aperti in $[0, 1]$. Sono disgiunti, $0 \in A$ e $1 \in B$. L'intervallo $[0, 1]$ è connesso, quindi qualche $y_0$ non appartiene a nessuno dei due insiemi, e la sua soluzione resta dentro l'antimbuto.
:::

Un programma trova il valore per bisezione: $y_0 = 0.7290$, l'inizio della curva in colore della @fig:foe-opening. Le soluzioni al di sopra escono attraverso $\beta$, e il Capitolo 3 mostra che esse tendono all'infinito in tempo finito. La @sec:foe-substitutions trova il valore esatto $y_0 = -\mathrm{Ai}'(0)/\mathrm{Ai}(0)$, dove $\mathrm{Ai}$ è la funzione di Airy.

::: pitfall pit:foe-antifunnel-numerics (Un programma non sa seguire un antimbuto)
Una soluzione numerica dell'@eq:foe-running che parte da $y(0) = 0.7290$ segue per un po' il ramo superiore della parabola e poi lo abbandona. L'errore di arrotondamento è una piccola variazione del valore iniziale, e nell'antimbuto le soluzioni si allontanano come $e^{\frac43 t^{3/2}}$. Ecco perché la curva in colore nella @fig:foe-opening si interrompe a $t = 4.6$. Un imbuto è il caso opposto: dimentica gli errori, e un programma lo segue senza limiti di tempo.
:::

::: check chk:foe-isoclines
1. Descrivi le isocline di $y' = y - t$ e trova la soluzione che è una retta.
2. Dimostra che $y = t^2$ è una barriera superiore di $y' = y - t^2$ su $(0, \infty)$, e trova una soluzione della forma $y = at^2 + bt + c$.
3. Da quale parte della nullclina di $y' = y^2 - t$ le soluzioni decrescono?
:::
