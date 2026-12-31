---
title: Superfici di rotazione a curvatura costante
source: content/G3-curves-and-surfaces/12-constant-curvature/01-ccs-revolution.md
source_hash: "d22d56b2"
translator: agent
reviewed_by: ""
---

Una superficie di rotazione ha curvatura costante quando il suo profilo risolve un'equazione differenziale lineare del secondo ordine. Questa sezione la risolve per $K = 0$, $1$ e $-1$, e individua la pseudosfera tra le soluzioni.

## L'equazione del profilo

Sia $\boldsymbol{\beta}(s) = (\varphi(s), \psi(s))$ una curva nel piano $xz$, parametrizzata per lunghezza d'arco, con $\varphi > 0$. Se la facciamo ruotare attorno all'asse $z$ otteniamo la carta
$$ \mathbf{x}(s, \theta) = \big( \varphi(s)\cos\theta, \ \varphi(s)\sin\theta, \ \psi(s) \big) , $$ {#eq:ccs-chart}
con $E = 1$, $F = 0$, $G = \varphi^2$ e $K = -\varphi''/\varphi$ (@prop:gcv-revolution). Quindi $K$ è costante esattamente quando
$$ \varphi'' + K\varphi = 0 . $$ {#eq:ccs-profile}
Poiché $\varphi'^2 + \psi'^2 = 1$, l'altezza è
$$ \psi(s) = \int_0^s \sqrt{1 - \varphi'(t)^2}\, dt , $$ {#eq:ccs-height}
a meno del segno e di una costante. Quindi una soluzione dell'@eq:ccs-profile dà un profilo esattamente sugli intervalli in cui $\lvert \varphi' \rvert \le 1$.

Un'omotetia $\mathbf{p} \mapsto c\,\mathbf{p}$ con $c > 0$ moltiplica le lunghezze per $c$ e la curvatura gaussiana per $1/c^2$. Quindi basta trovare le superfici con $K = 1$, $0$ e $-1$.

::: theorem thm:ccs-revolution (Superfici di rotazione a curvatura costante)
Sia $S$ una superficie di rotazione il cui profilo $(\varphi, \psi)$ è parametrizzato per lunghezza d'arco su un intervallo, con $\varphi > 0$, e sia $K$ costante su $S$. Dopo una traslazione di $s$ e, se necessario, il cambio $s \mapsto -s$, la funzione $\varphi$ è una delle seguenti, e $\psi$ è data dall'@eq:ccs-height.

1. Se $K = 0$, allora $\varphi = as + b$ con $\lvert a \rvert \le 1$.
2. Se $K = 1$, allora $\varphi = C\cos s$ con $C > 0$.
3. Se $K = -1$, allora $\varphi = C\cosh s$ oppure $\varphi = C\sinh s$ con $C > 0$, oppure $\varphi = e^{-s}$.
:::

::: proof
Le soluzioni dell'@eq:ccs-profile sono $as + b$ per $K = 0$, con $\lvert a \rvert = \lvert \varphi' \rvert \le 1$. Per $K = 1$ sono $A\cos s + B\sin s = C\cos(s - s_0)$ con $C = \sqrt{A^2 + B^2}$, e $C > 0$ poiché $\varphi > 0$. Per $K = -1$ sono $\varphi = A\cosh s + B\sinh s$.

- Se $\lvert A \rvert > \lvert B \rvert$, poniamo $C = \sqrt{A^2 - B^2}$ e $\tanh s_0 = -B/A$. Allora $\varphi = \pm C\cosh(s - s_0)$, e $\varphi > 0$ dà il segno $+$.
- Se $\lvert A \rvert < \lvert B \rvert$, poniamo $C = \sqrt{B^2 - A^2}$ e $\tanh s_0 = -A/B$. Allora $\varphi = \pm C\sinh(s - s_0)$. Il cambio $s \mapsto -s$ cambia il segno, poiché $\sinh$ è dispari.
- Se $\lvert A \rvert = \lvert B \rvert$, allora $\varphi = A e^{\pm s}$ con $A > 0$. Il cambio $s \mapsto -s$ dà $A e^{-s}$, e la traslazione di $\log A$ dà $e^{-s}$.

Il caso $A = B = 0$ non si presenta, poiché $\varphi > 0$.
:::

::: lean thm:ccs-revolution
:::

## Curvatura $1$ e curvatura $0$

Per $K = 1$ e $C = 1$ il profilo è $(\cos s, \sin s)$, e $S$ è la sfera unitaria senza i suoi poli. Per $C < 1$ vale $\lvert \varphi' \rvert = C\lvert \sin s \rvert < 1$, e il profilo su $(-\pi/2, \pi/2)$ raggiunge l'asse in tutti e due gli estremi. Lì forma un angolo non nullo con l'asse, poiché $\boldsymbol{\beta}' = (\mp C, \sqrt{1 - C^2})$ in $s = \pm\pi/2$. La superficie è un [fuso]{.idx} con due vertici come quelli di un cono. Per $C > 1$ il profilo esiste solo dove $\lvert \sin s \rvert \le 1/C$. Ai due estremi $\psi' = 0$, quindi il piano tangente è orizzontale, e il profilo non può continuare con $\lvert \varphi' \rvert \le 1$. La superficie è un [rigonfiamento]{.idx}, una botte tra due circonferenze di raggio $\sqrt{C^2 - 1}$. La @fig:ccs-revolution mostra un fuso e un rigonfiamento. Solo $C = 1$ dà una superficie compatta senza vertici né bordi, e il teorema di Liebmann nella @sec:ccs-liebmann dice che questo non è un caso.

Per $K = 0$ il profilo è una retta. Dà il cilindro per $a = 0$, un cono per $0 < \lvert a \rvert < 1$ e un anello piano per $\lvert a \rvert = 1$.

## Curvatura $-1$

I tre casi con $K = -1$ danno tre superfici.

- Il [tipo iperboloide]{.idx}, $\varphi = C\cosh s$ con $\lvert s \rvert \le \operatorname{arsinh}(1/C)$. È un rocchetto la cui circonferenza più stretta, in $s = 0$, ha raggio $C$. Agli estremi vale $\lvert \varphi' \rvert = 1$, quindi il piano tangente è orizzontale e il raggio è $\sqrt{C^2 + 1}$.
- Il [tipo conico]{.idx}, $\varphi = C\sinh s$ con $0 < s \le \operatorname{arcosh}(1/C)$, possibile solo per $C < 1$. In $s = 0$ il meridiano incontra l'asse con un angolo non nullo, come per un cono. All'altro estremo il piano tangente è orizzontale.
- Il caso $\varphi = e^{-s}$ con $s > 0$. In $s = 0$ il raggio è $1$ e il piano tangente è orizzontale. Per $s \to \infty$ la superficie si avvicina all'asse ma non lo raggiunge mai. È la pseudosfera della prossima definizione.

::: figure fig:ccs-revolution {fig=g3-ccs-revolution width=1.0}
Superfici di rotazione a curvatura costante. In alto: $K = 1$, la sfera ($C = 1$), un fuso ($C = 0.7$) e un rigonfiamento ($C = 1.5$). In basso: $K = -1$, il tipo iperboloide ($C = 1$), il tipo conico ($C = 0.5$) e la pseudosfera.
:::

Nessuna delle superfici con $K = -1$ si può prolungare oltre i suoi bordi mantenendo la stessa curvatura. Il teorema di Hilbert nella @sec:ccs-hilbert mostra che questo vale per ogni superficie con $K = -1$, non solo per le superfici di rotazione.

## La trattrice e la pseudosfera

::: definition def:ccs-pseudosphere (La trattrice e la pseudosfera)
La **trattrice** è la curva
$$ \boldsymbol{\beta}(v) = \Big( \sin v, \ \cos v + \log\tan\frac{v}{2} \Big) , \qquad 0 < v < \pi , $$ {#eq:ccs-tractrix}
nel piano $xz$. La **pseudosfera** è la superficie di rotazione della sua parte con $\pi/2 < v < \pi$ attorno all'asse $z$.
:::

::: lean def:ccs-pseudosphere
:::

La trattrice soddisfa $\boldsymbol{\beta}(\pi/2) = (1, 0)$ e $\boldsymbol{\beta}(\pi - v) = (x, -z)$ quando $\boldsymbol{\beta}(v) = (x, z)$. Quindi le sue due metà sono simmetriche rispetto all'asse $x$. La sua velocità è
$$ \boldsymbol{\beta}'(v) = \Big( \cos v, \ -\sin v + \frac{1}{\sin v} \Big) = \frac{\cos v}{\sin v}\,(\sin v, \cos v) , $$
che è $\mathbf{0}$ in $v = \pi/2$, dove la curva ha una cuspide. Il nome viene dal latino *trahere*, trascinare. Un peso legato a un filo di lunghezza $1$ nel piano, trascinato da una mano che cammina lungo l'asse $z$, si muove su una trattrice, poiché il filo è sempre tangente alla sua traiettoria. La @fig:ccs-tractrix mostra questa proprietà.

::: proposition prop:ccs-pseudosphere (La pseudosfera)
1. Per $v \ne \pi/2$, la retta tangente alla trattrice in $\boldsymbol{\beta}(v)$ incontra l'asse $z$ alla distanza $1$ da $\boldsymbol{\beta}(v)$.
2. Sia $s = -\log\sin v$ per $\pi/2 < v < \pi$. Allora $s$ è una lunghezza d'arco della trattrice, percorre $(0, \infty)$, e la pseudosfera ha la carta dell'@eq:ccs-chart con $\varphi = e^{-s}$. I suoi coefficienti sono $E = 1$, $F = 0$, $G = e^{-2s}$, e $K = -1$.
:::

::: proof
1. La retta tangente è $\boldsymbol{\beta}(v) + \lambda\,(\sin v, \cos v)$. Incontra l'asse $x = 0$ per $\lambda = -1$, e $(\sin v, \cos v)$ è un versore.
2. Per $\pi/2 < v < \pi$, $\lVert \boldsymbol{\beta}' \rVert = -\cos v/\sin v = ds/dv$. Quindi $s$ cresce con $v$, da $0$ in $v = \pi/2$ a $\infty$ in $v = \pi$, ed è una lunghezza d'arco. Allora $\varphi = \sin v = e^{-s}$, e $K = -\varphi''/\varphi = -1$ per la @prop:gcv-revolution.
:::

::: lean prop:ccs-pseudosphere
:::

::: figure fig:ccs-tractrix {fig=g3-ccs-tractrix width=0.8}
La trattrice dell'@eq:ccs-tractrix, disegnata con l'asse $z$ orizzontale, e la sua cuspide $\boldsymbol{\beta}(\pi/2) = (1, 0)$. Ogni segmento tangente da un punto della curva all'asse $z$ ha lunghezza $1$.
:::

La pseudosfera è il caso $\varphi = e^{-s}$ del @thm:ccs-revolution. Il suo bordo è la circonferenza $s = 0$, che i meridiani raggiungono dopo una lunghezza finita. La sua area è $2\pi$ (@exr:ccs-pseudosphere-area), la stessa di un emisfero di raggio $1$. Beltrami chiamò pseudosferiche le superfici a curvatura negativa costante, poiché hanno curvatura costante come la sfera, ma con segno opposto.

::: check chk:ccs-revolution
1. Dimostra che il profilo del fuso con $C = 1/2$ forma l'angolo $\pi/6$ con l'asse in $s = \pi/2$.
2. Trova il raggio delle circonferenze estreme del tipo iperboloide con $C = 1$.
3. Dimostra che la metà della trattrice con $z \ge 0$ è il grafico $z = \operatorname{arcosh}(1/x) - \sqrt{1 - x^2}$ per $0 < x \le 1$.
:::
