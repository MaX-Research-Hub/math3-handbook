---
title: Sostituzioni
source: content/N4-ordinary-differential-equations/01-first-order/04-foe-substitutions.md
source_hash: "7688c12f"
translator: agent
reviewed_by: ""
---

Una sostituzione dell'incognita può trasformare un'equazione in una che sappiamo risolvere. Per $y' = (t + y)^2$, per esempio, la nuova incognita $v = t + y$ soddisfa $v' = 1 + v^2$, che è a variabili separabili, quindi $v = \tan(t + C)$ e $y = \tan(t + C) - t$. Questa sezione presenta tre classi di equazioni, ciascuna con la sua sostituzione standard.

## Equazioni omogenee

::: definition def:foe-homogeneous (Equazione omogenea)
Un'equazione della forma
$$ y' = F\Big( \frac{y}{t} \Big) , $$ {#eq:foe-homogeneous}
con $F$ continua su un intervallo, è un'**equazione omogenea** del primo ordine. Si considera su un insieme dove $t \ne 0$.
:::

::: lean def:foe-homogeneous
:::

Il secondo membro non cambia quando $t$ e $y$ vengono moltiplicati entrambi per lo stesso $\lambda \ne 0$. Quindi la pendenza del campo è la stessa lungo ogni semiretta uscente dall'origine, e una dilatazione $(t, y) \mapsto (\lambda t, \lambda y)$ trasforma soluzioni in soluzioni. Un'equazione $M + N y' = 0$ in cui $M$ e $N$ sono polinomi omogenei dello stesso grado $d$ è di questo tipo. Per vederlo basta dividere per $t^d$.

::: proposition prop:foe-homogeneous (La sostituzione v = y/t)
Una funzione derivabile $y$ su un intervallo dove $t \ne 0$ risolve l'@eq:foe-homogeneous se e solo se $v = y/t$ risolve l'equazione a variabili separabili
$$ t \, v' = F(v) - v . $$ {#eq:foe-homogeneous-v}
:::

::: proof
Da $y = tv$ si ottiene $y' = v + t v'$. Quindi $y' = F(y/t)$ vale se e solo se $v + t v' = F(v)$.
:::

::: lean prop:foe-homogeneous
:::

::: example ex:foe-homogeneous (Un'equazione omogenea)
Considera $y' = (t^2 + y^2)/(ty)$ per $t > 0$ e $y > 0$. Il secondo membro è $F(v) = (1 + v^2)/v = 1/v + v$, quindi l'@eq:foe-homogeneous-v diventa $t v' = 1/v$. Separando si ottiene $v \, dv = dt/t$, cioè $\tfrac12 v^2 = \ln t + C$, e
$$ y = t \sqrt{2 \ln t + 2C} . $$
La soluzione esiste per $t > e^{-C}$. Al diminuire di $t$ verso $e^{-C}$, la soluzione tende a $0$ e la sua pendenza tende all'infinito.
:::

Le radici di $F(v) = v$ danno soluzioni costanti $v = c$ dell'@eq:foe-homogeneous-v, cioè soluzioni $y = ct$ dell'@eq:foe-homogeneous. Sono le semirette lungo le quali il campo ha la direzione della semiretta stessa.

## Equazioni di Bernoulli

::: definition def:foe-bernoulli (Equazione di Bernoulli)
Sia $n$ un numero reale con $n \ne 0$ e $n \ne 1$, e siano $p$ e $q$ continue su un intervallo. L'equazione
$$ y' + p(t) \, y = q(t) \, y^n $$ {#eq:foe-bernoulli}
è un'**equazione di Bernoulli**.
:::

::: lean def:foe-bernoulli
:::

Per $n = 0$ o $n = 1$ l'equazione è lineare. Per altri valori di $n$ non lo è, ma la potenza $y^{1 - n}$ soddisfa un'equazione lineare.

::: proposition prop:foe-bernoulli (La sostituzione $w = y^{1-n}$)
Sia $y$ una funzione positiva e derivabile su un intervallo $J$, e sia $w = y^{1 - n}$. Allora $y$ risolve l'@eq:foe-bernoulli su $J$ se e solo se $w$ risolve l'equazione lineare
$$ w' + (1 - n) \, p(t) \, w = (1 - n) \, q(t) . $$ {#eq:foe-bernoulli-linear}
:::

::: proof
La regola della catena dà $w' = (1 - n) y^{-n} y'$. Se $y$ risolve l'@eq:foe-bernoulli, allora
$$ w' = (1 - n) y^{-n} \big( q y^n - p y \big) = (1 - n) \big( q - p \, y^{1 - n} \big) = (1 - n) (q - p w) , $$
cioè l'@eq:foe-bernoulli-linear. Viceversa, se $w$ risolve l'@eq:foe-bernoulli-linear, allora $y = w^{1/(1 - n)}$ e lo stesso calcolo letto al contrario dà l'@eq:foe-bernoulli, poiché $y^{-n} \ne 0$.
:::

::: lean prop:foe-bernoulli
:::

Per $n$ intero lo stesso ragionamento vale anche per soluzioni negative, e per ciascuna soluzione su un intervallo dove $y \ne 0$. Se $n > 0$, la funzione $y = 0$ è anch'essa soluzione, e la sostituzione non la vede.

::: example ex:foe-logistic-bernoulli (Di nuovo l'equazione logistica)
L'equazione logistica @eq:foe-logistic è $y' - r y = -(r/K) y^2$, un'equazione di Bernoulli con $n = 2$. Con $w = 1/y$, l'@eq:foe-bernoulli-linear diventa $w' + r w = r/K$, con soluzioni $w = 1/K + C e^{-rt}$. Quindi
$$ y(t) = \frac{1}{1/K + C e^{-rt}} = \frac{K}{1 + KC e^{-rt}} , $$
e la condizione $y(0) = y_0$ dà $KC = K/y_0 - 1$. Questa è la formula di N1, trovata ora senza fratti semplici.
:::

::: example ex:foe-bernoulli-linear (Un'equazione di Bernoulli che diverge)
Considera $y' = y - t y^2$. Qui $p = -1$, $q = -t$ e $n = 2$, quindi $w = 1/y$ risolve $w' + w = t$. Per l'@eq:foe-linear-solution, $w = t - 1 + C e^{-t}$, e la condizione $y(0) = y_0$ dà $C = 1 + 1/y_0$. La @fig:foe-bernoulli mostra entrambe le famiglie. Per $y_0 > 0$ si ha $C > 1$ e $w$ resta positiva: il suo minimo, in $t = \ln C$, è $\ln C > 0$. Quindi $y = 1/w$ esiste per ogni $t \ge 0$ e tende a zero come $1/t$. Per $y_0 = -1$ si ha $C = 0$ e $y = 1/(t - 1)$, che tende a $-\infty$ per $t \to 1$. Lo zero della soluzione lineare $w$ è l'istante in cui la soluzione di Bernoulli diverge.
:::

::: figure fig:foe-bernoulli {fig=n4-foe-bernoulli width=1.0}
(a) Le soluzioni $w = t - 1 + Ce^{-t}$ di $w' + w = t$, per $C = \tfrac32, 2, 3$ (in nero) e $C = 0, \tfrac12$ (in colore): tutte si avvicinano alla retta $w = t - 1$. (b) Le soluzioni $y = 1/w$ di $y' = y - ty^2$ con $y(0) = 2, 1, \tfrac12, -1, -2$. Dove $w$ attraversa $0$, in $t = 0.768$ e $t = 1$ (rette tratteggiate), la soluzione $y$ tende a $-\infty$.
:::

## Equazioni di Riccati

::: definition def:foe-riccati (Equazione di Riccati)
Siano $q_0$, $q_1$ e $q_2$ continue su un intervallo $J$. L'equazione
$$ y' = q_0(t) + q_1(t) \, y + q_2(t) \, y^2 $$ {#eq:foe-riccati}
è un'**equazione di Riccati**.
:::

::: lean def:foe-riccati
:::

Con $q_2 = 0$ l'equazione è lineare, e con $q_0 = 0$ è un'equazione di Bernoulli con $n = 2$. In generale non esiste una formula per le soluzioni, e l'equazione $y' = y^2 - t$ della @fig:foe-opening ne è un esempio. Ma due sostituzioni rendono l'equazione lineare.

::: theorem thm:foe-riccati-linear (Le equazioni di Riccati diventano lineari)
Consideriamo l'@eq:foe-riccati su un intervallo $J$.

1. Sia $y_1$ una soluzione su $J$. Una funzione $y = y_1 + 1/v$, con $v \ne 0$ derivabile, è una soluzione se e solo se $v$ risolve l'equazione lineare
$$ v' = -\big( q_1 + 2 q_2 y_1 \big) v - q_2 . $$ {#eq:foe-riccati-known}
2. Sia $q_2$ di classe $C^1$ e senza zeri su $J$. Una funzione $y = -u'/(q_2 u)$, con $u$ due volte derivabile e senza zeri, è una soluzione se e solo se $u$ risolve l'equazione lineare del secondo ordine
$$ u'' - \Big( q_1 + \frac{q_2'}{q_2} \Big) u' + q_0 q_2 \, u = 0 . $$ {#eq:foe-riccati-second}
:::

::: proof
1. Si ha $y' = y_1' - v'/v^2$ e, essendo $y_1' = q_0 + q_1 y_1 + q_2 y_1^2$,
$$ q_0 + q_1 y + q_2 y^2 = y_1' + \frac{q_1}{v} + \frac{2 q_2 y_1}{v} + \frac{q_2}{v^2} . $$
Quindi $y$ è una soluzione se e solo se $-v'/v^2 = (q_1 + 2 q_2 y_1)/v + q_2/v^2$. Moltiplicando per $-v^2$ si ottiene l'@eq:foe-riccati-known.

2. Sia $z = q_2 y = -u'/u$. Allora $z' = -u''/u + (u'/u)^2 = -u''/u + z^2$. D'altra parte, $y$ è una soluzione se e solo se
$$ z' = q_2' y + q_2 y' = \frac{q_2'}{q_2} z + q_0 q_2 + q_1 z + z^2 . $$
Confrontiamo le due espressioni di $z'$. La funzione $y$ è una soluzione se e solo se $-u''/u = (q_1 + q_2'/q_2) z + q_0 q_2$, e con $z = -u'/u$ questa è l'@eq:foe-riccati-second divisa per $-u$.
:::

::: lean thm:foe-riccati-linear
:::

La prima parte dice che da una soluzione si ottengono tutte le altre con due integrazioni, poiché l'@eq:foe-riccati-known è un'equazione lineare del primo ordine. La seconda parte collega le equazioni di Riccati alle equazioni lineari del secondo ordine, oggetto dei Capitoli 5 e 6. Gli zeri di $u$ sono i punti in cui $y$ tende all'infinito.

::: example ex:foe-riccati-known (Una soluzione nota)
Per $y' = (y - t)^2 + 1$ la funzione $y_1 = t$ è una soluzione: entrambi i membri valgono $1$. Qui $q_2 = 1$ e $q_1 = -2t$, quindi $q_1 + 2 q_2 y_1 = 0$, e l'@eq:foe-riccati-known diventa $v' = -1$. Quindi $v = C - t$, e le altre soluzioni sono
$$ y = t + \frac{1}{C - t} , $$
ciascuna su un intervallo che finisce o comincia in $t = C$.
:::

::: example ex:foe-airy (Il nostro esempio e la funzione di Airy)
Per $y' = y^2 - t$ si ha $q_0 = -t$, $q_1 = 0$ e $q_2 = 1$. La sostituzione $y = -u'/u$ dà l'[equazione di Airy]{.idx}
$$ u'' = t \, u . $$
Le sue soluzioni formano un piano di funzioni generato dalle funzioni di Airy $\mathrm{Ai}$ e $\mathrm{Bi}$, che il Capitolo 6 costruisce con le serie di potenze. Per $t \to \infty$, $\mathrm{Ai}(t)$ tende a zero e $\mathrm{Bi}(t)$ cresce, nell'ordine come $e^{\mp \frac23 t^{3/2}}$ moltiplicato per una potenza di $t$. Una soluzione $u$ crescente ha $u'/u \approx \sqrt{t}$ e dà $y \approx -\sqrt{t}$, una soluzione nell'imbuto dell'@ex:foe-funnel. La soluzione decrescente $u = \mathrm{Ai}$ ha $u'/u \approx -\sqrt{t}$ e dà l'unica soluzione $y = -\mathrm{Ai}'/\mathrm{Ai}$ nell'antimbuto dell'@ex:foe-antifunnel. Essendo $\mathrm{Ai}(0) = 3^{-2/3}/\Gamma(\tfrac23)$ e $\mathrm{Ai}'(0) = -3^{-1/3}/\Gamma(\tfrac13)$, il suo valore iniziale è
$$ y(0) = -\frac{\mathrm{Ai}'(0)}{\mathrm{Ai}(0)} = \frac{3^{1/3} \, \Gamma(\tfrac23)}{\Gamma(\tfrac13)} = 0.72901 \ldots , $$
il numero trovato per bisezione. Qui $\Gamma$ è la [[gamma-function|funzione gamma]].
:::

::: check chk:foe-substitutions
1. Risolvi $y' = y/t + 1$ come equazione omogenea, e verifica la risposta come equazione lineare.
2. Quale sostituzione trasforma $y' + y = t y^3$ in un'equazione lineare, e qual è quell'equazione?
3. Dimostra che $y = 1$ risolve $y' = y^2 - 2y + 1$, e trova le altre soluzioni con il @thm:foe-riccati-linear.
:::
