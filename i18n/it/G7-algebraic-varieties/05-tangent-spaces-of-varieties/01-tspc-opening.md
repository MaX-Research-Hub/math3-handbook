---
title: Un punto angoloso senza limiti
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/01-tspc-opening.md
source_hash: "19589705"
translator: agent
reviewed_by: ""
---

## Rette per un punto

Una retta tocca una curva in $p$ se la incontra lì con uno zero doppio. Per questo ci servono solo i polinomi. Prendi il cono $X = V(F) \subseteq \mathbb{A}^3$ con $F = xz - y^2$, e una retta per un punto $p$ di $X$ con direzione $v = (a, b, c) \ne 0$. Sostituisci i suoi punti $p + tv$ nell'equazione e guarda le potenze di $t$.

In $p = (1, 1, 1)$ si ottiene
$$ F(p + tv) = (1 + ta)(1 + tc) - (1 + tb)^2 = t(a + c - 2b) + t^2(ac - b^2) . $$ {#eq:tspc-cone-line}
Non c'è termine costante, poiché $p$ appartiene a $X$. La retta ha uno zero doppio in $t = 0$ esattamente quando $a + c = 2b$. Queste direzioni formano un piano, il piano tangente in $p$. In caratteristica $2$ la condizione è $a + c = 0$, ed è ancora un piano.

Nel vertice $o = (0, 0, 0)$ ottieni $F(tv) = t^2(ac - b^2)$. Ora ogni retta per $o$ ha almeno uno zero doppio, anche le rette che lasciano subito il cono. Quindi la condizione dà tutto $k^3$ e non un piano.

La superficie ha dimensione $2$ ovunque, quindi nel vertice ci sono troppe direzioni tangenti. Questo capitolo misura il salto da $2$ a $3$.

## Curve piane

::: example ex:tspc-orders (Ordini di contatto nell'origine)
Sia $\operatorname{char} k \ne 2$ e sia $v = (a, b) \ne 0$. Sostituisci $(ta, tb)$ nell'equazione di tre curve per l'origine (@fig:tspc-lines).

- La parabola $y - x^2 = 0$ dà $tb - t^2a^2$. Lo zero è semplice, tranne sulla retta $b = 0$, dove è doppio. Quindi c'è una sola retta tangente, l'asse $x$.
- Il nodo $y^2 - x^2 - x^3 = 0$ dà $t^2(b^2 - a^2) - t^3a^3$. Ogni retta ha almeno uno zero doppio. Le due rette $b = \pm a$ hanno uno zero triplo. Sono le tangenti ai due archi che si incontrano nell'origine.
- La cuspide $y^2 - x^3 = 0$ dà $t^2b^2 - t^3a^3$. Ogni retta ha almeno uno zero doppio, e $b = 0$ ha uno zero triplo.
:::

::: figure fig:tspc-lines {fig=g7-tspc-lines width=0.95}
Rette per l'origine e i loro ordini di contatto con una parabola, un nodo e una cuspide. Le rette tratteggiate hanno un ordine superiore a una retta generale.
:::

Per la parabola le direzioni tangenti formano una retta, e per le altre due curve formano il piano $k^2$. Nel nodo due archi della curva si incontrano. Nella cuspide non si incontra niente, eppure la derivata trova una punta: tutte le derivate prime di $y^2 - x^3$ sono $0$ nell'origine.

Le rette con uno zero di ordine $3$ o superiore danno informazioni più fini, e il Capitolo 6 le usa. In questo capitolo conta solo la parte lineare.

::: check chk:tspc-opening
1. Per quali direzioni la retta per $(1, 1)$ tocca la cuspide $y^2 = x^3$ in questo punto? Guarda anche le caratteristiche $2$ e $3$.
2. Trova tutte le rette per l'origine su cui $x^2 + y^2 - 2x$ ha almeno uno zero doppio lì, in ogni caratteristica.
3. La retta $\{ (0, 0, t) \}$ appartiene al cono $xz = y^2$. Quale ordine ha lo zero di $F(tv)$ su questa retta, ed è una retta tangente nel punto $(0, 0, 1)$?
:::
