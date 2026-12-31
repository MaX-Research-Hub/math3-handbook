---
title: Archi troppo lunghi
source: content/G8-riemannian-geometry/07-second-variation/01-svar-opening.md
source_hash: "75851d8f"
translator: agent
reviewed_by: ""
---

## Il calcolo sulla sfera

Sia $\gamma(t) = (\cos t, \sin t, 0)$ per $0 \le t \le L$ un arco dell'equatore di $S^2$. Spingilo verso il nord con l'altezza $u(t) = \varepsilon \sin\frac{\pi t}{L}$, che vale $0$ in tutti e due gli estremi. Questa è la curva $c_\varepsilon = \cos u \, \gamma + \sin u \, e_3$. La derivata ha una componente $u'$ lungo il meridiano e una componente $\cos u$ lungo il parallelo. Quindi
$$ L(c_\varepsilon) = \int_0^L \sqrt{u'^2 + \cos^2 u} \, dt = L + \frac12 \int_0^L (u'^2 - u^2) \, dt + O(\varepsilon^4) . $$ {#eq:svar-pushed-length}
I valori medi di $\sin^2$ e $\cos^2$ su $[0, L]$ qui sono $\frac12$, quindi
$$ L(c_\varepsilon) = L + \frac{\varepsilon^2 L}{4} \Big( \frac{\pi^2}{L^2} - 1 \Big) + O(\varepsilon^4) . $$ {#eq:svar-sphere-length}
Per $L > \pi$ il coefficiente di $\varepsilon^2$ è negativo, e per $\varepsilon \ne 0$ piccolo la curva $c_\varepsilon$ è più corta dell'arco. Per $L = 4$ il coefficiente è $\frac{\pi^2}{16} - 1 = -0.383$.

Due effetti competono nell'@eq:svar-pushed-length. Il termine $u'^2$ è il costo di lasciare la geodetica. Su un arco lungo la spinta è dolce, e il costo è piccolo. Il termine $-u^2$ è il guadagno, poiché un parallelo è più corto dell'equatore. Deriva dalla curvatura $1$ della sfera.

## Lo stesso calcolo in ogni dimensione

Su una varietà la spinta avviene lungo un campo $V(t) = \sin\frac{\pi t}{L} E(t)$, dove $E$ è un campo unitario parallelo ortogonale a $\gamma$. Il fattore $1$ di $u^2$ diventa la curvatura sezionale $K(E, \gamma')$. Se questa curvatura è almeno $k > 0$ lungo una geodetica di lunghezza $L > \pi/\sqrt{k}$, la spinta accorcia la curva. In dimensione $n$ ci sono $n - 1$ direzioni ortogonali $E$, e la somma delle loro curvature è $\operatorname{Ric}(\gamma', \gamma')$. Se la somma è almeno $(n - 1)k$, la spinta accorcia la curva in almeno una direzione.

Quindi in una varietà completa con $\operatorname{Ric} \ge (n-1)k > 0$ nessuna geodetica minima è più lunga di $\pi/\sqrt{k}$. Per il @thm:hori-hopf-rinow due punti sono sempre uniti da una geodetica minima. Quindi il diametro è al più $\pi/\sqrt{k}$. Questo è il teorema della @sec:svar-bonnet-myers. La formula relativa sta nella @sec:svar-second.

La variazione seconda dice di più. Dopo il primo punto coniugato una geodetica non è minima tra le curve vicine (@sec:svar-jacobi). Il numero di modi indipendenti di accorciarla è il numero dei punti coniugati interni (@sec:svar-index). La @sec:svar-cut chiede dove smette di essere minima tra tutte le curve. La @sec:svar-synge usa geodetiche chiuse al posto di quelle lunghe.

::: check chk:svar-opening
1. Calcola il coefficiente di $\varepsilon^2$ nell'@eq:svar-sphere-length per $L = 2$ e per $L = 2\pi$.
2. Quanto vale $L(c_\varepsilon) - L$ a meno di $O(\varepsilon^4)$ per la spinta $\varepsilon \sin\frac{2\pi t}{L}$ su un arco di lunghezza $L$? Da quale valore di $L$ in poi accorcia l'arco?
3. Nel piano, spingi il segmento $(t, 0)$, $0 \le t \le L$, con $u(t) = \varepsilon \sin\frac{\pi t}{L}$. Che cosa prende il posto dell'@eq:svar-sphere-length?
:::
