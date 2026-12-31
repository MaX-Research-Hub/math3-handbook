---
title: Il teorema dei quattro vertici
source: content/G3-curves-and-surfaces/02-global-plane-curves/06-gpc-four-vertex.md
source_hash: "61636a79"
translator: agent
reviewed_by: ""
---

Lungo una curva chiusa la curvatura assume un valore massimo e un valore minimo, quindi la sua derivata si annulla almeno due volte. Per un'ellisse si annulla quattro volte, agli estremi dei due assi. Questa sezione dimostra che quattro è il numero minimo per ogni curva chiusa convessa con $\kappa_s > 0$, un teorema di Mukhopadhyaya del 1909. La dimostrazione usa solo due integrali uguali a zero e una retta per due punti della curva.

::: definition def:gpc-vertex (Vertice)
Un **vertice** di una curva piana regolare $\boldsymbol{\beta}$ di classe $C^3$ è un punto $\boldsymbol{\beta}(s)$ dove $\kappa_s'(s) = 0$.
:::

::: lean def:gpc-vertex
:::

Con un parametro regolare $t$ qualsiasi, $d\kappa_s/dt = (d\kappa_s/ds)\,(ds/dt)$ con $ds/dt > 0$, quindi i vertici sono gli zeri di $d\kappa_s/dt$. Su una circonferenza ogni punto è un vertice. Una curva chiusa ha almeno due vertici, dove $\kappa_s$ assume il suo valore massimo e il suo valore minimo (@thm:extreme-value).

::: example ex:gpc-ellipse-vertices (I vertici di un'ellisse)
Per l'ellisse $(a\cos t, b\sin t)$ con $a > b > 0$, @eq:gpc-ellipse-curvature dà $\kappa_s = ab\,D^{-3/2}$ con $D = a^2\sin^2 t + b^2\cos^2 t$. Allora $dD/dt = (a^2 - b^2)\sin 2t$, quindi
$$ \frac{d\kappa_s}{dt} = -\frac{3ab}{2}\,(a^2 - b^2)\,\frac{\sin 2t}{D^{5/2}} . $$
Questa è $0$ esattamente dove $\sin 2t = 0$, cioè per $t = 0, \pi/2, \pi, 3\pi/2$. L'ellisse ha quattro vertici, gli estremi dei suoi assi.
:::

## Due integrali

::: lemma lem:gpc-moment (Due integrali della curvatura)
Sia $\boldsymbol{\beta}$ una curva piana chiusa di classe $C^3$ parametrizzata per lunghezza d'arco e di lunghezza $L$. Allora
$$ \int_0^L \kappa_s'(s)\,ds = 0 , \qquad \int_0^L \kappa_s'(s)\,\boldsymbol{\beta}(s)\,ds = \mathbf{0} . $$ {#eq:gpc-moment}
:::

::: proof
Il primo integrale è $\kappa_s(L) - \kappa_s(0) = 0$. Per il secondo, integriamo per parti:
$$ \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds = \big[ \kappa_s\boldsymbol{\beta} \big]_0^L - \int_0^L \kappa_s\,\mathbf{T}\,ds = -\int_0^L \kappa_s\,\mathbf{T}\,ds . $$
Poiché $J$ è lineare e $J^2 = -I$, $(J\mathbf{T})' = J\mathbf{T}' = \kappa_s J^2\mathbf{T} = -\kappa_s\mathbf{T}$. Quindi l'ultimo integrale è $-\big[ J\mathbf{T} \big]_0^L = \mathbf{0}$.
:::

::: lean lem:gpc-moment
:::

## Ovali

La dimostrazione del teorema richiede una curva che una retta tagli in due archi, uno da ogni parte della retta. Le curve con $\kappa_s > 0$ e indice $1$ hanno questa proprietà.

Una curva piana chiusa regolare di classe $C^2$ con $\kappa_s > 0$ ovunque e indice di rotazione $1$ è un [ovale]{.idx}.

::: proposition prop:gpc-oval (Gli ovali sono semplici e convessi)
Sia $\boldsymbol{\beta}$ un ovale di lunghezza $L$, parametrizzato per lunghezza d'arco.

1. Per ogni $s$, la funzione altezza dell'@eq:gpc-height ha $h_s(u) > 0$ per tutti gli $u$ che non differiscono da $s$ di un multiplo di $L$. Quindi $\boldsymbol{\beta}$ è semplice e convessa.
2. Sia $p < q < p + L$, e sia $\mathbf{w} \ne \mathbf{0}$ ortogonale a $\boldsymbol{\beta}(q) - \boldsymbol{\beta}(p)$. Allora la funzione $g(s) = (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(p)) \cdot \mathbf{w}$ ha un segno stretto su $(p, q)$ e il segno stretto opposto su $(q, p + L)$.
:::

::: proof
1. Sia $\theta$ una funzione angolo. Cresce strettamente, poiché $\theta' = \kappa_s > 0$, e $\theta(s + L) = \theta(s) + 2\pi$. Poiché $J\mathbf{T}(s) = \mathbf{e}(\theta(s) + \pi/2)$,
$$ h_s'(u) = \mathbf{T}(u) \cdot J\mathbf{T}(s) = \sin\big( \theta(u) - \theta(s) \big) . $$
Sia $u^*$ il parametro in $(s, s + L)$ con $\theta(u^*) = \theta(s) + \pi$. Allora $h_s' > 0$ su $(s, u^*)$ e $h_s' < 0$ su $(u^*, s + L)$. Quindi $h_s$ cresce da $h_s(s) = 0$ e poi decresce fino a $h_s(s + L) = 0$, quindi $h_s > 0$ su $(s, s + L)$. In particolare $\boldsymbol{\beta}(u) \ne \boldsymbol{\beta}(s)$ lì, quindi la curva è semplice, ed è convessa per la @def:gpc-convex-curve.

2. Per cominciare, tre punti diversi della curva non stanno mai su una retta. Supponiamo che $\boldsymbol{\beta}(s_1), \boldsymbol{\beta}(s_2), \boldsymbol{\beta}(s_3)$ stiano su una retta, con $\boldsymbol{\beta}(s_2) = \lambda\boldsymbol{\beta}(s_1) + (1 - \lambda)\boldsymbol{\beta}(s_3)$ per un certo $0 < \lambda < 1$. La funzione $\mathbf{x} \mapsto (\mathbf{x} - \boldsymbol{\beta}(s_2)) \cdot J\mathbf{T}(s_2)$ è affine, quindi $0 = h_{s_2}(s_2) = \lambda h_{s_2}(s_1) + (1 - \lambda) h_{s_2}(s_3) > 0$ per la parte 1: contraddizione. Quindi $g$ non ha zeri in $[p, p + L)$ oltre a $p$ e $q$, e ha un segno stretto su ognuno dei due archi aperti. Supponiamo che i segni siano uguali, per esempio $g \ge 0$ ovunque. Allora $g$ ha un minimo in $p$, quindi $g'(p) = \mathbf{T}(p) \cdot \mathbf{w} = 0$, e $\mathbf{T}(p)$ è parallela alla corda. Allora $\boldsymbol{\beta}(q)$ sta sulla retta tangente in $\boldsymbol{\beta}(p)$, e questo contraddice $h_p(q) > 0$.
:::

## Il teorema

Il **teorema dei quattro vertici** dice che una curva chiusa semplice regolare di classe $C^3$ ha almeno quattro vertici. Lo dimostriamo per gli ovali, dove la dimostrazione è più breve, e torniamo alle curve chiuse semplici generali alla fine della sezione. La @fig:gpc-four-vertex mostra un'ellisse con i suoi quattro vertici e una limaçon con soli due.

::: theorem thm:gpc-four-vertex (Il teorema dei quattro vertici per gli ovali)
Un ovale di classe $C^3$ ha almeno quattro vertici.
:::

::: proof
Sia $\boldsymbol{\beta}$ l'ovale, parametrizzato per lunghezza d'arco con periodo $L$. Se ha infiniti vertici in $[0, L)$, non c'è niente da dimostrare. Altrimenti $\kappa_s'$ ha un numero finito di zeri in un periodo, e tra due zeri vicini ha un segno costante. Percorrendo una volta la curva, il segno cambia un numero pari di volte. Se non cambia mai, $\kappa_s' \ge 0$ ovunque oppure $\kappa_s' \le 0$ ovunque. Poiché $\int_0^L \kappa_s' = 0$ per il @lem:gpc-moment, allora $\kappa_s' = 0$ ovunque, e ogni punto è un vertice.

Supponiamo che il segno cambi esattamente due volte, nei parametri $p < q < p + L$. Allora $\kappa_s'$ ha un segno su $(p, q)$ e l'altro segno su $(q, p + L)$, e non è $0$ su tutto $(p, q)$. Prendiamo $\mathbf{w}$ e $g$ come nella parte 2 della @prop:gpc-oval. Allora $g$ ha un segno stretto su $(p, q)$ e quello opposto su $(q, p + L)$. Quindi il prodotto $\kappa_s'\,g$ ha lo stesso segno, $\ge 0$ oppure $\le 0$, su tutto il periodo. Per il @lem:gpc-moment,
$$ \int_0^L \kappa_s'(s)\,g(s)\,ds = \Big( \int_0^L \kappa_s'\,\boldsymbol{\beta}\,ds \Big) \cdot \mathbf{w} - \big( \boldsymbol{\beta}(p) \cdot \mathbf{w} \big) \int_0^L \kappa_s'\,ds = 0 . $$
Una funzione continua di segno costante con integrale $0$ è identicamente $0$. Quindi $\kappa_s'\,g = 0$, e poiché $g \ne 0$ su $(p, q)$, $\kappa_s' = 0$ su $(p, q)$: contraddizione.

Quindi il segno cambia almeno quattro volte, e ogni cambiamento avviene in un vertice diverso.
:::

::: figure fig:gpc-four-vertex {fig=g3-gpc-four-vertex width=1.0}
L'ellisse $(2\cos t, \sin t)$ e la limaçon $r = \frac12 + \cos t$, ognuna con la sua curvatura orientata in funzione di $t$. I punti segnano i vertici. L'ellisse ne ha quattro. La limaçon ha $\kappa_s > 0$ ma indice di rotazione $2$, e ha solo due vertici.
:::

Non si può togliere l'ipotesi che l'indice sia $1$. La limaçon $\boldsymbol{\gamma}(t) = (b + \cos t)(\cos t, \sin t)$ con $b > 0$ ha velocità $(b^2 + 1 + 2b\cos t)^{1/2}$, quindi è regolare per $b \ne 1$. Per una curva $r(t)$ in coordinate polari la curvatura orientata è $(r^2 + 2r'^2 - r r'')/(r^2 + r'^2)^{3/2}$ (@exr:gpc-limacon-vertices), quindi qui
$$ \kappa_s(t) = \frac{b^2 + 2 + 3b\cos t}{(b^2 + 1 + 2b\cos t)^{3/2}} . $$ {#eq:gpc-limacon-curvature}
Per $b = \frac12$ il numeratore è almeno $\frac34$, quindi $\kappa_s > 0$, e l'indice è $2$ per l'@ex:gpc-index-examples. La derivata è $d\kappa_s/dt = 3b\sin t\,(1 + b\cos t)/(b^2 + 1 + 2b\cos t)^{5/2}$, e per $b = \frac12$ si annulla solo in $t = 0$ e $t = \pi$. Lì $\kappa_s$ vale $\frac{10}{9}$ e $6$. Quindi questa curva ha due vertici.

## Oltre gli ovali

Il teorema dei quattro vertici vale per ogni curva chiusa semplice di classe $C^3$ che non sia una circonferenza, anche quando $\kappa_s$ cambia segno. Mukhopadhyaya lo dimostrò per gli ovali nel 1909 [@mukhopadhyaya1909], e Adolf Kneser per tutte le curve chiuse semplici nel 1912. Una dimostrazione breve per tutte le curve chiuse semplici è dovuta a Robert Osserman [@osserman1985]. Usa la circonferenza più piccola che contiene la curva. Supponiamo che la curva incontri questa circonferenza in $n$ pezzi separati. Allora $n \ge 2$ oppure un pezzo è un arco della circonferenza, e la curva ha almeno $2n$ vertici, due in più se un pezzo è un arco [@deturck2006].

Nella dimostrazione del @thm:gpc-four-vertex, $\kappa_s'$ cambia segno almeno quattro volte, quindi $\kappa_s$ ha almeno due massimi locali e due minimi locali. Vale anche il viceversa, che mostra che questa è l'unica condizione sulla curvatura di una curva chiusa semplice.

::: theorem thm:gpc-dahlberg (Dahlberg)
Sia $\kappa$ una funzione continua sulla circonferenza che è una costante non nulla oppure ha almeno due massimi locali e almeno due minimi locali. Allora esiste una curva chiusa semplice la cui curvatura nel punto di parametro $t$ è $\kappa(t)$ [@dahlberg2005].
:::

Herman Gluck lo dimostrò nel 1971 per $\kappa > 0$. Björn Dahlberg dimostrò il caso generale nel 1997. Morì nel gennaio 1998, e il suo articolo apparve nel 2005, curato dai colleghi [@deturck2006]. Nel teorema il parametro $t$ della curva non deve essere la lunghezza d'arco. Altrimenti sarebbe necessaria la condizione $\int \kappa = 2\pi$ del @thm:gpc-hopf.

::: check chk:gpc-four-vertex
1. Perché $\kappa_s'$ cambia segno un numero pari di volte lungo una curva chiusa di classe $C^3$ con un numero finito di vertici?
2. Per quali $b > 1$ la limaçon dell'@eq:gpc-limacon-curvature è un ovale?
3. Dove sono i vertici del grafico di $y = x^4$, e perché questo non contraddice il teorema?
:::
