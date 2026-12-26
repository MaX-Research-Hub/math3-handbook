---
title: L'insieme di Vitali
source: content/N6-measure/01-riemann-not-enough/05-riem-vitali.md
source_hash: "968c5853"
translator: agent
reviewed_by: ""
---

Le tre regole della @sec:riem-length non possono valere insieme. Vitali trovò l'insieme che le contraddice nel 1905 [@vitali1905]. Questa sezione lo costruisce su una circonferenza, dove l'idea si può disegnare, e poi mostra che non ha lunghezza.

## Classi su una circonferenza

Incolla gli estremi di $[0, 1)$ per formare una circonferenza, e chiama due punti $x$ e $y$ di $[0, 1)$ correlati, $x \sim y$, quando $x - y$ è razionale. Questa è una [[equivalence-relation|relazione di equivalenza]], poiché $x - x = 0$ e le somme e gli opposti dei razionali sono razionali. La [[equivalence-class|classe]] di $x$ è l'insieme dei punti $x + r$ presi mod $1$, per $r$ razionale. La @fig:riem-vitali-circle mostra otto punti di ciascuna di tre classi, quelle di $0$, $\sqrt 2 - 1$ e $\pi - 3$.

::: figure fig:riem-vitali-circle {fig=n6-riem-vitali-circle width=0.5}
La circonferenza $[0, 1)$ con gli estremi incollati, e i punti $x_0 + k/8$ mod $1$, $k = 0, \dots, 7$, per $x_0 = 0$, $\sqrt 2 - 1$ e $\pi - 3$. Ogni colore è parte di una classe della relazione $x - y \in \mathbb{Q}$. La freccia rappresenta il giro di $\frac14$, che manda ogni classe in se stessa. I cerchietti segnano un punto di ogni classe, la scelta che fa un insieme di Vitali.
:::

La figura mostra quattro fatti.

1. Due classi diverse non si intersecano; le classi di $0$ e $\sqrt 2 - 1$ sono distinte perché $\sqrt 2 - 1$ è irrazionale.
2. Ogni classe è numerabile e densa: interseca ogni arco della circonferenza.
3. Le classi sono una quantità non numerabile, poiché ricoprono l'insieme [[uncountable-set|non numerabile]] $[0, 1)$ (@ex:card-reals-uncountable).
4. Ruotare la circonferenza di una quantità razionale manda ogni classe in se stessa.

## Scegliere un punto da ogni classe

Scegli un punto da ogni classe. Nessuna regola ci dice quale punto prendere da un insieme non numerabile di classi, ma l'[[axiom-of-choice|assioma di scelta]] (@def:zfc-choice) afferma che una scelta è possibile.

::: definition def:riem-vitali-set (Insieme di Vitali)
Un **insieme di Vitali** è un insieme $V \subseteq [0, 1)$ che contiene esattamente un punto di ogni classe della relazione $x \sim y \iff x - y \in \mathbb{Q}$.
:::

Nella @fig:riem-vitali-circle i cerchietti mostrano tre delle scelte. Due punti distinti di $V$ non differiscono mai di un razionale, quindi $V$ non contiene alcun intervallo.

## La contraddizione

Sulla retta, senza incollare, le traslazioni razionali di $V$ ricoprono $[0, 1)$ senza sovrapposizioni. La @fig:riem-vitali-tiles ne mostra sei, con una polvere di punti che rappresenta $V$.

::: figure fig:riem-vitali-tiles {fig=n6-riem-vitali-tiles width=0.85}
Le traslazioni $V + q$ per $q = -1$, $-\frac12$, $0$, $\frac13$, $\frac12$ e $1$, sei tra gli infiniti razionali $q \in [-1, 1]$. Una polvere di $40$ punti rappresenta $V$. Le righe sono disgiunte, insieme ricoprono la fascia in ombra $[0, 1)$, e tutte stanno in $[-1, 2)$. Se $V$ avesse una lunghezza, la lunghezza totale delle righe sarebbe $0$ o infinita, e dovrebbe anche essere compresa tra $1$ e $3$.
:::

::: theorem thm:riem-vitali (Vitali)
Nessuna funzione $m$ su tutti i sottoinsiemi di $\mathbb{R}$ a valori in $[0, \infty]$ estende la lunghezza (L1), è invariante per traslazioni (L2) ed è numerabilmente additiva (L3).
:::

::: proof
Supponi che $m$ soddisfi le tre regole, e sia $V$ un insieme di Vitali. Elenca i razionali di $[-1, 1]$ come $q_1, q_2, q_3, \dots$ (@thm:rationals-countable), e poni $V_n = V + q_n$.

Gli insiemi $V_n$ sono disgiunti. Se $v + q_n = w + q_k$ con $v, w \in V$, allora $v - w = q_k - q_n$ è razionale, quindi $v$ e $w$ stanno nella stessa classe. Allora $v = w$, poiché $V$ contiene un solo punto per ogni classe, e dunque $q_n = q_k$.

La loro unione contiene $[0, 1)$. Sia $x \in [0, 1)$, e sia $v$ il punto di $V$ nella classe di $x$. Allora $x - v$ è razionale e sta in $(-1, 1)$, quindi $x - v = q_n$ per qualche $n$, e $x = v + q_n \in V_n$.

La loro unione sta in $[-1, 2)$, poiché $V \subseteq [0, 1)$ e $q_n \in [-1, 1]$.

Per L2 ogni $V_n$ ha $m(V_n) = m(V)$. Per L3 e la monotonia (@prop:riem-wish-consequences) e per L1,
$$ 1 = m([0, 1)) \le m\left(\bigcup_n V_n\right) = \sum_{n=1}^\infty m(V) \le m([-1, 2)) = 3 . $$
La somma è $0$ se $m(V) = 0$ e infinita se $m(V) > 0$. Nessuno di questi valori appartiene a $[1, 3]$.
:::

## Quale regola abbandonare

Qualcosa deve cadere. L1 e L2 sono ciò che intendiamo per lunghezza, quindi i candidati sono questi.

1. Abbandonare l'additività numerabile. Banach trovò un'estensione finitamente additiva e invariante per traslazioni della lunghezza a tutti i sottoinsiemi della retta [@banach1923], ma non è unica e non soddisfa la parte 3 della @prop:riem-wish-consequences.
2. Abbandonare l'assioma di scelta. Esistono modelli della teoria degli insiemi senza scelta in cui ogni sottoinsieme della retta ha una lunghezza [@tomkowiczwagon2016], ma l'analisi usa la scelta in molti punti.
3. Misurare solo alcuni insiemi, quelli misurabili, chiusi rispetto alle operazioni numerabili che i limiti richiedono. Questa è la via di Lebesgue [@lebesgue1902] e di questo libro.

I Capitoli 2 e 3 costruiscono una famiglia di questo tipo, e $V$ non le appartiene.

::: check chk:riem-vitali
1. $\frac12$ è correlato a $\frac13$? $\frac12$ è correlato a $\frac{\sqrt 2}{2}$?
2. Perché gli insiemi $V + q_n$ nella dimostrazione del @thm:riem-vitali non sono tutti dentro $[0, 1)$, e perché la dimostrazione non li prende mod $1$?
3. Ripeti la dimostrazione con i razionali di $[-\frac12, \frac12]$ al posto di quelli di $[-1, 1]$. Quale passo non funziona?
:::
