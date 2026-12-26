---
title: Insiemi di contenuto nullo
source: content/N2-multivariable-calculus/10-multiple-integrals/03-mult-content.md
source_hash: "fbf48bd3"
translator: agent
reviewed_by: ""
---

Vogliamo integrare su un disco, un triangolo o la regione sotto una curva, e nessuno di questi è una scatola. L'idea è di inserire la regione $D$ in una scatola $Q$ e di estendere $f$ per 0 fuori da $D$. La nuova funzione presenta salti sul bordo di $D$, quindi non è continua, e il @thm:continuous-integrable-box non si applica. Mostriamo che i salti non creano problemi quando l'insieme in cui avvengono è piccolo nel senso seguente.

::: definition def:content-zero (Contenuto nullo)
Un insieme $Z \subseteq \mathbb{R}^n$ ha **contenuto nullo** se per ogni $\varepsilon > 0$ esiste un numero finito di scatole $B_1, \dots, B_k$ tali che
$$ Z \subseteq B_1 \cup \dots \cup B_k \qquad \text{e} \qquad v(B_1) + \dots + v(B_k) < \varepsilon . $$
:::

::: lean def:content-zero
:::

Un punto di $\mathbb{R}^n$ ha contenuto nullo: infatti sta in un cubo di lato $s$, e $s^n < \varepsilon$ quando $s$ è sufficientemente piccolo. Quindi ogni insieme finito ha contenuto nullo. Un sottoinsieme di un insieme di contenuto nullo ha contenuto nullo. Un'unione finita di insiemi di contenuto nullo ha contenuto nullo: basta coprire l'insieme $j$-esimo con scatole di volume totale minore di $\varepsilon/m$, dove $m$ è il numero degli insiemi. Un segmento di una retta di $\mathbb{R}^2$ parallela a un asse ha contenuto nullo, poiché sta in un rettangolo sottile. Allo stesso modo ogni faccia di una scatola ha contenuto nullo, quindi anche il bordo di una scatola ha contenuto nullo.

Nella definizione possiamo richiedere che $Z$ stia nell'unione degli interni delle scatole. Infatti, sostituiamo ogni $B_j$ con una scatola con lo stesso centro ma lati leggermente più lunghi, di volume minore di $2 v(B_j)$. Le nuove scatole hanno volume totale minore di $2\varepsilon$ e i loro interni coprono $Z$.

## I grafici hanno contenuto nullo

Le curve nel piano sono gli esempi principali. La @fig:mult-content-zero mostra come coprire un grafico con rettangoli sottili.

::: figure fig:mult-content-zero {fig=n2-content-zero width=0.45}
Il grafico di $f(x) = x^2$ su $[0, 1]$, coperto da 8 rettangoli. Su ogni intervallo $[\frac{k-1}{8}, \frac{k}{8}]$ il rettangolo va dal valore minimo al valore massimo di $f$ su quell'intervallo. La somma delle altezze è $f(1) - f(0) = 1$, quindi l'area totale è $\frac18$. Con $n$ intervalli l'area totale è $\frac1n$.
:::

::: proposition prop:content-zero-graph (I grafici hanno contenuto nullo) {lean="none: the proof needs a partition of the box into small boxes, and it is long"}
Sia $K$ una scatola in $\mathbb{R}^{n-1}$ e sia $\varphi \colon K \to \mathbb{R}$ continua. Allora il grafico
$$ \Gamma = \{ (\mathbf{x}, \varphi(\mathbf{x})) : \mathbf{x} \in K \} \subseteq \mathbb{R}^n $$
ha contenuto nullo.
:::

::: proof
Sia $\varepsilon > 0$. La funzione $\varphi$ è continua sul compatto $K$, quindi per il @thm:continuous-integrable-box esiste una partizione $P$ di $K$ tale che $U(\varphi, P) - L(\varphi, P) < \varepsilon$. Per ogni sottoscatola $S$ di $P$, la parte del grafico sopra $S$ sta nella scatola
$$ S \times [m_S(\varphi), M_S(\varphi)] \subseteq \mathbb{R}^n , $$
il cui volume è $\big( M_S(\varphi) - m_S(\varphi) \big) v(S)$. Se $m_S(\varphi) = M_S(\varphi)$, prendiamo invece il lato $[m_S, m_S + \eta]$ con $\eta > 0$ sufficientemente piccolo. Queste scatole coprono $\Gamma$ e il loro volume totale è $U(\varphi, P) - L(\varphi, P) < \varepsilon$, più al più $\eta \, v(K)$.
:::

Lo stesso vale per i grafici rispetto alle altre coordinate, come $x = \psi(y)$ nel piano. Quindi la circonferenza $x^2 + y^2 = 1$ ha contenuto nullo: è l'unione dei grafici di $\pm\sqrt{1 - x^2}$ su $[-1, 1]$. Più in generale, ogni curva che è un'unione finita di grafici di funzioni continue ha contenuto nullo, e così pure ogni superficie in $\mathbb{R}^3$ composta da un numero finito di grafici.

## Funzioni integrabili con salti

::: theorem thm:mult-integrable-content-zero (Discontinuità su un insieme di contenuto nullo) {lean="none: the statement uses integrability by lower and upper sums, which this library has not defined yet"}
Sia $Q$ una scatola e sia $f \colon Q \to \mathbb{R}$ limitata. Supponiamo che i punti di $Q$ in cui $f$ non è continua formino un insieme $Z$ di contenuto nullo. Allora $f$ è integrabile su $Q$.
:::

::: proof
Sia $|f| \le M$ su $Q$ e sia $\varepsilon > 0$. Copriamo $Z$ con scatole $B_1, \dots, B_k$ di volume totale minore di $\varepsilon$, in modo che $Z$ stia nell'unione $V$ dei loro interni. L'insieme $K = Q \setminus V$ è chiuso e limitato, quindi è compatto. La funzione $f$ è continua in ogni punto di $K$, quindi la sua restrizione a $K$ è continua e per il @thm:uniform-continuity-rn è uniformemente continua. Scegliamo $\delta > 0$ tale che $|f(\mathbf{x}) - f(\mathbf{y})| < \varepsilon$ per $\mathbf{x}, \mathbf{y}$ in $K$ con $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$.

Sia $P$ una partizione di $Q$ le cui sottoscatole hanno diametro minore di $\delta$. Inoltre, fra i punti della partizione su ciascun lato di $Q$ mettiamo ogni estremo di un lato di una scatola $B_j$ che cade su quel lato di $Q$. Consideriamo una sottoscatola $R$ di $P$. Per la scelta dei punti, $R$ sta in qualche $B_j$, oppure il suo interno non incontra nessun $B_j$ e allora $R$ sta in $K$. Le sottoscatole del primo tipo hanno volume totale al più $v(B_1) + \dots + v(B_k) < \varepsilon$, e su ciascuno di essi $M_R(f) - m_R(f) \le 2M$. Su ogni sottoscatola del secondo tipo, $M_R(f) - m_R(f) \le \varepsilon$, come nella dimostrazione del @thm:continuous-integrable-box. Quindi
$$ U(f, P) - L(f, P) \le 2M\varepsilon + \varepsilon \, v(Q) . $$
Questo è piccolo quanto si vuole, quindi $f$ è integrabile per la @prop:mult-riemann-criterion.
:::

La stessa partizione dimostra un altro fatto che ci serve. Se $f$ è limitata e $f = 0$ fuori da un insieme $Z$ di contenuto nullo, allora $f$ è integrabile e $\int_Q f = 0$. Infatti una sottoscatola del secondo tipo sta in $Q \setminus V$, quindi non incontra $Z$, e lì $f$ vale zero. Perciò $|L(f, P)|$ e $|U(f, P)|$ sono al più $M\varepsilon$.

## Integrali su regioni

::: definition def:jordan-measurable (Insieme di Jordan misurabile)
Un insieme limitato $D \subseteq \mathbb{R}^n$ è **di Jordan misurabile** se il suo bordo $\partial D$ (@def:boundary) ha contenuto nullo.
:::

::: lean def:jordan-measurable
:::

Un disco, un triangolo, un poligono e una regione compresa fra due grafici di funzioni continue sono di Jordan misurabili, per la @prop:content-zero-graph.

::: definition def:integral-over-region (Integrale su una regione)
Sia $D \subseteq \mathbb{R}^n$ di Jordan misurabile e sia $f \colon D \to \mathbb{R}$ limitata. Scegliamo una scatola $Q$ che contiene $D$ e definiamo $f_D \colon Q \to \mathbb{R}$ uguale a $f$ su $D$ e a 0 su $Q \setminus D$. Se $f_D$ è integrabile su $Q$, allora $f$ è integrabile su $D$ e
$$ \int_D f = \int_Q f_D . $$
Il volume di $D$ è $v(D) = \int_D 1$. In $\mathbb{R}^2$ lo chiamiamo anche l'area di $D$.
:::

::: lean def:integral-over-region
:::

L'integrale non dipende dalla scatola. Se $Q \subseteq Q'$ sono due scatole che contengono $D$, prendiamo una partizione di $Q'$ che abbia $Q$ come una delle sue sottoscatole. La funzione $f_D$ è zero su tutte le altre sottoscatole, quindi il punto 5 del @thm:mult-integral-properties dà lo stesso integrale su $Q$ e su $Q'$. Per due scatole in generale, confrontiamo entrambe con una scatola che le contenga entrambe.

::: proposition prop:mult-continuous-region (Funzioni continue su regioni)
Sia $D$ di Jordan misurabile e sia $f$ limitata su $D$ e continua in ogni punto interno di $D$. Allora $f$ è integrabile su $D$. In particolare, $v(D)$ è definito.
:::

::: proof
Sia $\mathbf{a}$ un punto di $Q$. Se $\mathbf{a}$ è un punto interno di $D$, allora $f_D = f$ in una palla attorno a $\mathbf{a}$, quindi $f_D$ è continua in $\mathbf{a}$. Se $\mathbf{a}$ non appartiene alla chiusura di $D$, allora $f_D = 0$ in una palla attorno a $\mathbf{a}$, quindi anche in questo caso $f_D$ è continua lì. Gli altri punti di $Q$ stanno in $\partial D$, che ha contenuto nullo. Applichiamo ora il @thm:mult-integrable-content-zero.
:::

::: lean prop:mult-continuous-region
:::

::: proposition prop:volume-additive (Additività rispetto alle regioni)
Siano $D_1$ e $D_2$ di Jordan misurabili e supponiamo che $D_1 \cap D_2$ abbia contenuto nullo. Allora $D_1 \cup D_2$ è di Jordan misurabile. Se $f$ è limitata su $D_1 \cup D_2$ e integrabile su $D_1$ e su $D_2$, allora
$$ \int_{D_1 \cup D_2} f = \int_{D_1} f + \int_{D_2} f . $$
In particolare, $v(D_1 \cup D_2) = v(D_1) + v(D_2)$.
:::

::: proof
Ogni punto di bordo di $D_1 \cup D_2$ è un punto di bordo di $D_1$ oppure di $D_2$, quindi $\partial(D_1 \cup D_2)$ sta in $\partial D_1 \cup \partial D_2$, che ha contenuto nullo. Sia $D = D_1 \cup D_2$. Su una scatola $Q$ che contiene $D$,
$$ f_D = f_{D_1} + f_{D_2} - f_{D_1 \cap D_2} . $$
L'ultima funzione è limitata e nulla fuori da $D_1 \cap D_2$, un insieme di contenuto nullo. Per l'osservazione dopo il @thm:mult-integrable-content-zero è integrabile con integrale 0. La regola segue dal punto 1 del @thm:mult-integral-properties.
:::

::: lean prop:volume-additive
:::

Quindi due regioni che si incontrano solo lungo una curva hanno aree che si sommano, come ci si aspetta. Un quadrato tagliato dalla sua diagonale dà due triangoli, e ciascuno ha la metà dell'area del quadrato.

::: pitfall pit:mult-not-jordan
Non ogni insieme limitato è di Jordan misurabile. Sia $D$ l'insieme dei punti di $[0, 1]^2$ con entrambe le coordinate razionali. Ogni punto di $[0, 1]^2$ è un punto di bordo di $D$, quindi $\partial D = [0, 1]^2$, che ha area 1 e non contenuto nullo. La funzione $1_D$ è la funzione del @pit:mult-bounded-needed, e non è integrabile, quindi $D$ non ha area nel senso di questo capitolo.
:::

::: remark rem:mult-measure-zero (Misura nulla)
Un insieme $Z$ ha misura nulla se per ogni $\varepsilon > 0$ esiste una quantità numerabile di scatole $B_1, B_2, \dots$ che coprono $Z$ con $\sum_j v(B_j) < \varepsilon$. L'insieme dei numeri razionali in $[0, 1]$ ha misura nulla: basta elencarli come $q_1, q_2, \dots$ e coprire $q_j$ con un intervallo di lunghezza $\varepsilon / 2^{j+1}$. Però non ha contenuto nullo. L'unione di un numero finito di intervalli chiusi è chiusa, quindi se contiene i numeri razionali di $[0, 1]$, contiene tutto $[0, 1]$, e la somma delle lunghezze è almeno 1. Un compatto di misura nulla ha contenuto nullo, per il @thm:heine-borel e l'@rem:top-open-covers. Lebesgue dimostrò che una funzione limitata su una scatola è integrabile se e solo se l'insieme dei suoi punti di discontinuità ha misura nulla. Il @thm:mult-integrable-content-zero è la metà di questo criterio che ci serve.
:::

::: check chk:mult-content
1. Dimostra che il bordo del triangolo di vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$ ha contenuto nullo.
2. Sia $D = \{(x, y) : x^2 + y^2 \le 1\}$ e sia $f(x, y) = 1$ se $x^2 + y^2 < 1$ e $f(x, y) = 5$ sulla circonferenza. $f$ è integrabile su $D$? Il valore 5 cambia $\int_D f$?
:::
