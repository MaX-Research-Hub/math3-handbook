---
title: Biforcazioni
source: content/N4-ordinary-differential-equations/01-first-order/06-foe-bifurcations.md
source_hash: "59b24617"
translator: agent
reviewed_by: ""
---

Nel modello della pesca la retta di fase ha sempre la stessa forma per $h < \tfrac14$, con una sorgente sotto un pozzo, e perde entrambi gli equilibri per $h > \tfrac14$. Questa sezione studia cambiamenti di questo tipo per un'equazione con un parametro,
$$ y' = f(r, y) , $$ {#eq:foe-parameter}
dove $f$ è di classe $C^2$ su un insieme aperto del piano $(r, y)$.

::: definition def:foe-bifurcation (Biforcazione)
Un valore $r_0$ è un valore di **biforcazione** per l'@eq:foe-parameter se le rette di fase per $r$ vicino a $r_0$ non hanno tutte la stessa forma. Cioè esistono valori $r$ arbitrariamente vicini a $r_0$ per cui il numero o il tipo degli equilibri differiscono da quelli in $r_0$. L'insieme $\{ (r, y) : f(r, y) = 0 \}$, disegnato con il tipo di ogni equilibrio, è il **diagramma di biforcazione**.
:::

In un diagramma di biforcazione il parametro cresce verso destra e gli equilibri sono disegnati in verticale. La retta verticale in $r$ incontra il diagramma negli equilibri della retta di fase in $r$. Disegniamo i pozzi con linee continue e le sorgenti con linee tratteggiate.

## Dove può esserci una biforcazione

::: lemma lem:foe-no-bifurcation (Nessuna biforcazione in un equilibrio semplice)
Sia $f(r_0, c) = 0$ e $f_y(r_0, c) \ne 0$. Allora esistono $\varepsilon, \delta > 0$ e una funzione $C^2$ $\gamma$ su $(r_0 - \varepsilon, r_0 + \varepsilon)$ con $\gamma(r_0) = c$, tali che, per ogni $r$ in questo intervallo, l'unico equilibrio in $(c - \delta, c + \delta)$ è $\gamma(r)$, dello stesso tipo di $c$.
:::

::: proof
Per il teorema delle funzioni implicite (@thm:implicit-function-two-variables), esistono $\varepsilon$, $\delta$ e $\gamma$ tali che gli zeri di $f$ nel rettangolo $(r_0 - \varepsilon, r_0 + \varepsilon) \times (c - \delta, c + \delta)$ sono i punti $(r, \gamma(r))$. Prendendo $\varepsilon$ più piccolo, possiamo assumere che $f_y(r, \gamma(r))$ abbia il segno di $f_y(r_0, c)$ per ogni $r$. Per la @prop:foe-sign-test il tipo di $\gamma(r)$ è lo stesso di $c$.
:::

Quindi una biforcazione richiede un equilibrio $c$ con $f(r_0, c) = 0$ e $f_y(r_0, c) = 0$. È una condizione necessaria. Il resto della sezione mostra le tre forme che appaiono più spesso.

## La biforcazione sella-nodo

L'equazione
$$ y' = r + y^2 $$ {#eq:foe-saddle-node}
ha due equilibri $\pm\sqrt{-r}$ per $r < 0$, uno per $r = 0$ e nessuno per $r > 0$. La derivata $f_y = 2y$ è negativa in $-\sqrt{-r}$, un pozzo, e positiva in $\sqrt{-r}$, una sorgente. Al crescere di $r$ verso $0$, i due si incontrano e scompaiono. La @fig:foe-saddle-node li disegna in funzione di $r$. Questa è una **biforcazione sella-nodo**. Il nome deriva dai sistemi nel piano, dove lo stesso evento unisce una sella e un nodo (Capitolo 9). Alcuni testi dicono [biforcazione a piega]{.idx} o [biforcazione tangente]{.idx}.

::: figure fig:foe-saddle-node {fig=n4-foe-saddle-node width=0.8}
Il diagramma di biforcazione di $y' = r + y^2$: la parabola $r = -y^2$, con i pozzi $-\sqrt{-r}$ in linea continua e le sorgenti $\sqrt{-r}$ tratteggiate. Le rette di fase per $r = -1, 0, 1$ sono le rette verticali con le frecce.
:::

Il modello della pesca ha la stessa forma: $y(1 - y) - h = \tfrac14 - h - (y - \tfrac12)^2$, quindi $u = y - \frac12$ dà $u' = (\tfrac14 - h) - u^2$, la riflessa, con $u \mapsto -u$, dell'@eq:foe-saddle-node con $r = h - \tfrac14$. La proposizione successiva afferma che questa forma è tipica.

::: proposition prop:foe-saddle-node (Un criterio per una biforcazione sella-nodo)
Sia $f(r_0, c) = 0$, $f_y(r_0, c) = 0$, e sia
$$ f_{yy}(r_0, c) \ne 0 , \qquad f_r(r_0, c) \ne 0 . $$ {#eq:foe-saddle-node-test}
Allora vicino a $(r_0, c)$ gli zeri di $f$ formano una curva $r = \rho(y)$ con $\rho(c) = r_0$, $\rho'(c) = 0$ e
$$ \rho''(c) = -\frac{f_{yy}(r_0, c)}{f_r(r_0, c)} \ne 0 . $$
Quindi da una parte di $r_0$ ci sono due equilibri vicino a $c$, e dall'altra non ce ne sono.
:::

::: proof
Poiché $f_r(r_0, c) \ne 0$, il teorema delle funzioni implicite, scambiando i ruoli di $r$ e $y$, fornisce una funzione $C^2$ $\rho$ vicino a $c$ con $f(\rho(y), y) = 0$, e questi sono tutti gli zeri vicino a $(r_0, c)$. Deriviamo:
$$ f_r \rho' + f_y = 0 , \qquad f_{rr} \rho'^2 + 2 f_{ry} \rho' + f_r \rho'' + f_{yy} = 0 . $$
In $y = c$ la prima dà $\rho'(c) = 0$, poiché $f_y(r_0, c) = 0$, e poi la seconda dà $f_r \rho''(c) + f_{yy} = 0$. Quindi $\rho$ ha un estremo locale stretto in $c$. Se è un minimo, allora per $r$ un po' più grande di $r_0$ l'equazione $\rho(y) = r$ ha due soluzioni vicino a $c$, e per $r < r_0$ non ne ha nessuna. Se è un massimo, vale il contrario.
:::

Per l'@eq:foe-saddle-node, $f_{yy} = 2$ e $f_r = 1$, quindi $\rho''(0) = -2$, e $\rho(y) = -y^2$.

## Biforcazioni a forcone

Alcune equazioni hanno una simmetria: $f(r, -y) = -f(r, y)$. Allora $y = 0$ è un equilibrio per ogni $r$, e $f_r(r, 0) = 0$, quindi il criterio @eq:foe-saddle-node-test non è soddisfatto. L'esempio più semplice è
$$ y' = r y - y^3 . $$ {#eq:foe-pitchfork}
Per $r \le 0$ l'unico equilibrio è $0$, ed è un pozzo: se $r < 0$ per il criterio della derivata, se $r = 0$ perché $y' = -y^3$. Per $r > 0$ ci sono tre equilibri, $0$ e $\pm\sqrt{r}$. Qui $f_y(r, 0) = r > 0$, quindi $0$ è una sorgente, e $f_y(r, \pm\sqrt{r}) = r - 3r = -2r < 0$, quindi i due nuovi equilibri sono pozzi. In $r = 0$ il pozzo in $0$ si divide in tre equilibri, come i denti di un forcone. Questa è una **biforcazione a forcone**, di tipo [supercritico]{.idx}, poiché i nuovi equilibri sono pozzi e appaiono quando $0$ perde la sua stabilità.

L'equazione $y' = ry + y^3$ si comporta al contrario: per $r < 0$ due sorgenti $\pm\sqrt{-r}$ si stringono sul pozzo $0$ e in $r = 0$ lasciano una sorgente. È una biforcazione a forcone [subcritica]{.idx}. Nel caso subcritico una soluzione vicino a $0$ che viene spinta oltre $\pm\sqrt{-r}$ si allontana da $0$, e per $r > 0$ tutte le soluzioni tranne $0$ lasciano ogni insieme limitato. Un sistema fisico vicino a una biforcazione a forcone subcritica può saltare a uno stato lontano senza preavviso.

Una terza forma è la [biforcazione transcritica]{.idx} di $y' = ry - y^2$: gli equilibri $0$ e $r$ si incrociano in $r = 0$ e si scambiano il tipo. L'@exr:foe-transcritical chiede il relativo diagramma.

## Isteresi

Considera
$$ y' = r + y - y^3 . $$ {#eq:foe-hysteresis}
Gli equilibri si trovano sulla curva $r = y^3 - y$, e $f_y = 1 - 3y^2$ si annulla in $y = \pm 1/\sqrt3$, dove $r = \mp 2/(3\sqrt3) = \mp 0.385$. In entrambi i punti $f_{yy} = -6y \ne 0$ e $f_r = 1$, quindi la @prop:foe-saddle-node mostra due biforcazioni sella-nodo. Per $|r| < 0.385$ ci sono tre equilibri: i due esterni sono pozzi e quello centrale è una sorgente. Per $|r| > 0.385$ c'è un solo pozzo. La @fig:foe-hysteresis mostra la curva degli equilibri.

::: figure fig:foe-hysteresis {fig=n4-foe-hysteresis width=0.8}
Il diagramma di biforcazione di $y' = r + y - y^3$: la curva $r = y^3 - y$, con i due rami dei pozzi in linea continua e il ramo centrale delle sorgenti tratteggiato. Un aumento lento di $r$ segue il ramo inferiore fino alla piega in $r = 0.385$ e salta a $2/\sqrt3$; una diminuzione lenta segue il ramo superiore fino a $r = -0.385$ e salta verso il basso.
:::

Fa' crescere lentamente $r$ da $-1$. Lo stato rimane vicino al pozzo inferiore, che si muove verso l'alto lungo il ramo inferiore della @fig:foe-hysteresis. In $r = 2/(3\sqrt3)$ questo pozzo incontra la sorgente e scompare, e lo stato va verso l'unico pozzo rimasto, $y = 2/\sqrt3$, sul ramo superiore. Se ora $r$ diminuisce, lo stato rimane sul ramo superiore, anche oltre il valore a cui era avvenuto il salto, fino a $r = -2/(3\sqrt3)$, e poi salta verso il basso. Lo stato per un dato $r$ dipende dal passato di $r$. Questa è l'[isteresi]{.idx}.

Questa analisi tratta $r$ come una costante e lascia alla soluzione il tempo di assestarsi. Quando $r$ varia nel tempo, l'equazione è $y' = f(r(t), y)$, che non è autonoma, e la descrizione è corretta solo se $r$ varia molto più lentamente di quanto le soluzioni si avvicinino ai pozzi.

::: pitfall pit:foe-diagram-not-solutions
Un diagramma di biforcazione non è un'immagine delle soluzioni. Il suo asse orizzontale è il parametro, non il tempo, e ogni retta verticale è una retta di fase. Una sua curva è una famiglia di equilibri. Leggere un ramo del diagramma come il grafico di una soluzione $y(t)$ porta ad affermazioni errate, come «la soluzione si divide in due in $t = 0$».
:::

::: check chk:foe-bifurcations
1. Trova i valori di biforcazione di $y' = y^2 - 2y + r$ e disegna le rette di fase prima e dopo ciascuno di essi.
2. Dimostra che $y' = r - e^{y}$ ha una biforcazione sella-nodo in $r = 0$, oppure spiega perché non è così.
3. Nell'@eq:foe-pitchfork con $r = 1$ e $y(0) = -0.1$, qual è il limite di $y(t)$ per $t \to \infty$?
:::
