---
title: Le geodetiche sulle superfici di rotazione
source: content/G3-curves-and-surfaces/08-geodesics/04-geo-clairaut.md
source_hash: "95fd576e"
translator: agent
reviewed_by: ""
---

Le equazioni delle geodetiche si risolvono in forma chiusa solo raramente. Su una superficie di rotazione le rotazioni attorno all'asse sono isometrie, e questa simmetria dà una quantità che resta costante lungo ogni geodetica. Così il sistema del secondo ordine diventa una sola equazione del primo ordine, che possiamo integrare.

In questa sezione $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ è una superficie di rotazione con $\varphi > 0$, quindi $r = \varphi(v)$ è la distanza dall'asse. Non supponiamo che la curva meridiana abbia velocità unitaria. Allora $E = \varphi^2$, $F = 0$ e $G = \varphi'^2 + \psi'^2$, che dipende solo da $v$, e l'@eq:egr-christoffel-orthogonal dà
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\frac{\varphi\varphi'}{G} , \qquad \Gamma^2_{22} = \frac{G'}{2G} , $$ {#eq:geo-revolution-symbols}
con gli altri tre simboli nulli. Per $G = 1$ questi sono i simboli dell'@ex:egr-revolution.

## La relazione di Clairaut

Sia $\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$ una curva di velocità unitaria, e sia $\theta \in [0, \pi]$ l'angolo fra $\boldsymbol{\gamma}'$ e il parallelo per $\boldsymbol{\gamma}(t)$, cioè fra $\boldsymbol{\gamma}'$ e $\mathbf{x}_u$. Poiché $\langle \boldsymbol{\gamma}', \mathbf{x}_u \rangle = Eu' = \varphi^2 u'$ e $\lVert \mathbf{x}_u \rVert = \varphi$,
$$ \cos\theta = \varphi\,u' , \qquad r\cos\theta = \varphi^2 u' . $$ {#eq:geo-clairaut-angle}

::: theorem thm:geo-clairaut (Relazione di Clairaut)
Sia $\boldsymbol{\gamma}$ una geodetica di velocità unitaria su una superficie di rotazione. Allora
$$ r\cos\theta = \varphi^2 u' = c $$ {#eq:geo-clairaut-integral}
è costante lungo $\boldsymbol{\gamma}$. Questa è la **relazione di Clairaut**. Viceversa, una curva di velocità unitaria per cui $\varphi^2 u'$ è costante, e che non è un parallelo su alcun intervallo di $t$, è una geodetica.
:::

::: proof
Con l'@eq:geo-revolution-symbols, la prima equazione dell'@eq:geo-equations è $u'' + 2(\varphi'/\varphi)\,u'v' = 0$. Moltiplichiamola per $\varphi^2$. Poiché $(\varphi^2)' = 2\varphi\varphi' v'$, diventa $(\varphi^2 u')' = 0$. Quindi la prima equazione vale esattamente quando $\varphi^2 u'$ è costante, e per l'@eq:geo-clairaut-angle questa quantità è $r\cos\theta$.

Per il viceversa, la prima equazione vale, e dobbiamo dimostrare la seconda. La curva ha velocità unitaria, quindi $\varphi^2 u'^2 + G\,v'^2 = 1$. La derivata di questa equazione è
$$ 2\varphi\varphi' v'\,u'^2 + 2\varphi^2 u'u'' + G' v'^3 + 2G\,v'v'' = 0 . $$
Per la prima equazione, $\varphi^2 u'' = -2\varphi\varphi'\,u'v'$, quindi il secondo termine è $-4\varphi\varphi'\,u'^2 v'$, e
$$ 2G\,v' \Big( v'' - \frac{\varphi\varphi'}{G}\,u'^2 + \frac{G'}{2G}\,v'^2 \Big) = 0 . $$
La parentesi è il primo membro della seconda equazione. Quindi la seconda equazione vale dove $v' \ne 0$. Se $v' = 0$ su un intervallo, lì la curva è un parallelo. Altrimenti i punti con $v' \ne 0$ sono densi e, per continuità, la seconda equazione vale sempre.
:::

::: lean thm:geo-clairaut
:::

Un meridiano ha $u' = 0$, quindi $c = 0$. Un parallelo $v = v_0$ di velocità unitaria ha $\theta = 0$ e $c = \varphi(v_0)$, che è costante, ma è una geodetica solo quando $\varphi'(v_0) = 0$, come ha mostrato l'@eq:geo-kg-lines. Ecco perché il viceversa esclude i paralleli. Sul cilindro $r = 1$, e la relazione di Clairaut dice che $\theta$ è costante: le geodetiche sono le eliche della @prop:geo-cylinder.

La @fig:geo-clairaut mostra una geodetica di una superficie stretta in mezzo. Quando sale nella parte stretta, $r$ diminuisce, quindi $\cos\theta$ aumenta e la geodetica si piega verso i paralleli.

::: figure fig:geo-clairaut {fig=g3-geo-clairaut width=1.0}
(a) Una geodetica della superficie di rotazione con $\varphi(v) = 1 + 0.35\sin(1.5v)$ e $\psi(v) = v$, da $v = -2$ a $v = 2$, con l'angolo $\theta$ fra la geodetica e il parallelo in un punto. (b) Lungo la geodetica, in funzione della lunghezza d'arco $s$, il raggio $r$, il coseno di $\theta$ e il loro prodotto $r\cos\theta$, che resta costante. Il computer ha risolto l'@eq:geo-equations con il metodo di Runge-Kutta dell'@alg:geo-integrate e ha verificato che la velocità resta $1$ e che $r\cos\theta$ resta costante, entro $10^{-9}$.
:::

## Le geodetiche dalla costante

La relazione di Clairaut ci dice dove può andare una geodetica. Poiché $\lvert \cos\theta \rvert \le 1$, una geodetica con la costante $c$ resta nella regione $r \ge \lvert c \rvert$, e dove $r = \lvert c \rvert$ è tangente al parallelo. Da $\varphi^2 u' = c$ e $\varphi^2 u'^2 + G\,v'^2 = 1$ ricaviamo
$$ u' = \frac{c}{\varphi^2} , \qquad v'^2 = \frac{\varphi^2 - c^2}{G\,\varphi^2} . $$ {#eq:geo-clairaut-speeds}
Quindi $v$ è monotona su ogni intervallo dove $r > \lvert c \rvert$, e lì la traccia è il grafico di una funzione $u(v)$ con
$$ \frac{du}{dv} = \pm \frac{c\,\sqrt{G}}{\varphi\,\sqrt{\varphi^2 - c^2}} . $$ {#eq:geo-clairaut-quadrature}
In un punto in cui $\varphi(v_1) = \lvert c \rvert \ne 0$ e $\varphi'(v_1) \ne 0$ vale $v' = 0$, e la seconda equazione dell'@eq:geo-equations dà
$$ v'' = \frac{\varphi\varphi'}{G}\,u'^2 = \frac{c^2\,\varphi'}{\varphi^3\,G} \ne 0 . $$ {#eq:geo-turning}
Quindi $v$ ha lì un minimo o un massimo stretto, e la geodetica tocca il parallelo $r = \lvert c \rvert$ e torna indietro. Il segno di $v''$ è quello di $\varphi'$, quindi la geodetica torna verso la parte più larga della superficie.

## Il toro

Sul toro con $\varphi(v) = A + R\cos v$ e $\psi(v) = R\sin v$, dove $A > R > 0$, il raggio $r$ varia da $A - R$ sull'equatore interno ad $A + R$ sull'equatore esterno. La relazione di Clairaut classifica le geodetiche secondo la loro costante $c$. Possiamo supporre $c \ge 0$, se serve dopo una riflessione.

Se $c = 0$, la geodetica è un meridiano. Se $c < A - R$, allora $r > c$ in tutti i punti, e per l'@eq:geo-clairaut-speeds $v'^2 \ge ((A - R)^2 - c^2)/(R^2(A + R)^2) > 0$. Quindi $v$ è monotona e la sua velocità non scende sotto un valore positivo. La geodetica avvolge il tubo infinite volte, passando per il foro e poi all'esterno. Se $A - R < c < A + R$, la geodetica resta nella parte esterna dove $r \ge c$, fra i due paralleli con $\varphi(v) = c$. Su questi paralleli $\varphi' = -R\sin v \ne 0$, quindi per l'@eq:geo-turning torna indietro su ognuno dei due. Oscilla fra i due e non raggiunge mai l'equatore interno. Se $c = A + R$, la geodetica è l'equatore esterno. Se $c = A - R$, la geodetica è l'equatore interno oppure non lo raggiunge mai: una geodetica che toccasse l'equatore interno gli sarebbe tangente, e per l'unicità sarebbe l'equatore stesso.

La @fig:geo-opening, all'inizio del capitolo, mostra i due tipi sul toro con $A = 2$ e $R = 0.8$, da un punto in dodici direzioni. Quelle che partono vicino alla direzione del parallelo hanno $c$ vicino a $r$ e oscillano nella parte esterna. Quelle che partono vicino alla direzione del meridiano hanno $c$ piccolo e avvolgono attraverso il foro.

::: check chk:geo-clairaut
1. Una geodetica della sfera unitaria ha costante di Clairaut $c = 1/2$. Qual è la latitudine massima che raggiunge? Quale circonferenza massima è?
2. Perché la relazione di Clairaut dà subito le geodetiche del cilindro?
3. Sul toro con $A = 2$ e $R = 0.8$, una geodetica parte dall'equatore esterno con angolo $\theta$ rispetto all'equatore. Per quali $\theta$ raggiunge l'equatore interno?
:::
