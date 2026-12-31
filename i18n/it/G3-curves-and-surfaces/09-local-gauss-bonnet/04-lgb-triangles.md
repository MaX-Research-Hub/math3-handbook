---
title: I triangoli geodetici
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/04-lgb-triangles.md
source_hash: "e364affe"
translator: agent
reviewed_by: ""
---

Nel piano gli angoli di un triangolo hanno somma $\pi$. Se disegniamo su una sfera un triangolo con tre archi di circonferenza massima, la somma è maggiore. Per esempio, il triangolo con un vertice al polo nord e due sull'equatore, distanti $90^\circ$ di longitudine, ha tre angoli retti. Su una sella la somma è minore. Il teorema di Gauss-Bonnet locale dice esattamente di quanto, e la @fig:lgb-triangles mostra i tre casi.

## La somma degli angoli

::: definition def:lgb-geodesic-triangle (Triangolo geodetico)
Un **poligono geodetico** è una regione semplice il cui bordo orientato positivamente è un poligono curvilineo e ha per lati archi di geodetiche (@def:geo-geodesic). Un **triangolo geodetico** è un poligono geodetico con tre vertici. Gli angoli interni di un poligono geodetico sono i numeri $\pi - \theta_i$, dove $\theta_i$ sono i suoi angoli esterni.
:::

Gli angoli interni stanno in $(0, 2\pi)$, poiché gli angoli esterni stanno in $(-\pi, \pi)$. Una geodetica con velocità unitaria ha $\kappa_g = 0$ in ogni punto, quindi lungo i lati di un poligono geodetico la prima somma dell'@eq:lgb-gauss-bonnet è $0$.

::: theorem thm:lgb-angle-sum (La somma degli angoli di un poligono geodetico)
Sia $P$ un poligono geodetico con $n$ vertici e angoli interni $\alpha_1, \dots, \alpha_n$. Allora
$$ \alpha_1 + \dots + \alpha_n = (n - 2)\pi + \iint_P K\,dA . $$ {#eq:lgb-angle-sum}
In particolare un triangolo geodetico $T$ con angoli interni $\alpha$, $\beta$, $\gamma$ soddisfa $\alpha + \beta + \gamma = \pi + \iint_T K\,dA$.
:::

::: proof
I lati hanno $\kappa_g = 0$, quindi il @thm:lgb-gauss-bonnet dà $\iint_P K\,dA + \sum_{i=1}^{n} (\pi - \alpha_i) = 2\pi$. Ricaviamo la somma degli $\alpha_i$.
:::

::: lean thm:lgb-angle-sum
:::

Il segno di $K$ determina quindi il segno della differenza. Dove $K > 0$ la somma degli angoli di un triangolo geodetico è maggiore di $\pi$, dove $K < 0$ è minore, e su una superficie con $K = 0$ è esattamente $\pi$. Gli angoli e la curvatura sono intrinseci. Quindi un topografo che misura gli angoli di grandi triangoli sul terreno può trovare la curvatura totale della regione interna senza mai lasciare la superficie.

::: figure fig:lgb-triangles {fig=g3-lgb-triangles width=1.0}
Tre triangoli geodetici. (a) Sulla sfera unitaria, con i vertici al polo nord e alle longitudini $0^\circ$ e $70^\circ$ dell'equatore. Gli angoli sono $70^\circ$, $90^\circ$ e $90^\circ$, e la somma supera $180^\circ$ di $70^\circ$, che è l'area $7\pi/18$. (b) Su un cilindro: i lati sono due eliche e una circonferenza, e la somma è $180^\circ$. (c) Sulla pseudosfera, il triangolo dell'@ex:lgb-pseudosphere-triangle: la somma è $164.9^\circ$, minore di $180^\circ$ di una quantità uguale all'area, $0.264$ radianti.
:::

::: example ex:lgb-cylinder-triangle (Un triangolo su un cilindro)
Sul cilindro $\mathbf{x}(u, v) = (\cos u, \sin u, v)$ i coefficienti sono $E = G = 1$ e $F = 0$, quindi la carta è un'isometria locale dal piano, e $K = 0$. Le geodetiche sono le immagini delle rette del piano: le circonferenze $v = \text{cost}$, le rette verticali e le eliche. Prendiamo il triangolo del piano con vertici $(0, 0)$, $(2, 0)$ e $(1, 1.5)$. La sua immagine è un triangolo geodetico: i lati sono un arco della circonferenza $v = 0$ e due archi di eliche. La carta conserva gli angoli, quindi gli angoli interni sono quelli del triangolo piano, e la loro somma è $\pi$, come dice il @thm:lgb-angle-sum per $K = 0$.
:::

## Il teorema di Girard

Su una sfera di raggio $r$ la curvatura è la costante $1/r^2$, e le geodetiche sono le circonferenze massime. Allora il @thm:lgb-angle-sum diventa una formula per l'area.

::: theorem thm:lgb-girard (Teorema di Girard)
Un triangolo geodetico $T$ su una sfera di raggio $r$ con angoli interni $\alpha$, $\beta$, $\gamma$ ha area
$$ A(T) = r^2\,(\alpha + \beta + \gamma - \pi) . $$ {#eq:lgb-girard}
:::

::: proof
Per il @thm:lgb-angle-sum, $\alpha + \beta + \gamma - \pi = \iint_T r^{-2}\,dA = A(T)/r^2$.
:::

::: lean thm:lgb-girard
:::

Il numero $\alpha + \beta + \gamma - \pi$ è l'[eccesso sferico]{.idx} del triangolo. Il teorema ha una seconda dimostrazione che non usa la curvatura, e la @fig:lgb-girard la mostra. Due semicirconferenze massime da un punto $\mathbf{p}$ al punto antipodale $-\mathbf{p}$ dividono la sfera in due [fusi]{.idx}. Un fuso con angolo $\alpha$ ai vertici ha area $2\alpha r^2$. Infatti una rotazione attorno all'asse per $\mathbf{p}$ manda fusi in fusi con lo stesso angolo, quindi l'area di un fuso è proporzionale ad $\alpha$. Per $\alpha = \pi$ il fuso è un emisfero, con area $2\pi r^2$.

Ora prolunghiamo i tre lati di $T$ fino a circonferenze massime. Ogni coppia di queste circonferenze divide la sfera in quattro fusi. Nel vertice con angolo $\alpha$ prendiamo il fuso che contiene $T$ e il fuso opposto, che contiene il triangolo antipodale $-T$. Abbiamo così due fusi con angolo $\alpha$, e nello stesso modo due con angolo $\beta$ e due con angolo $\gamma$. Questi sei fusi coprono la sfera. Coprono ogni punto di $T$ e di $-T$ tre volte, e ogni altro punto una volta, a meno degli archi delle tre circonferenze, che non hanno area. Quindi
$$ 2(2\alpha r^2 + 2\beta r^2 + 2\gamma r^2) = 4\pi r^2 + 2A(T) + 2A(-T) = 4\pi r^2 + 4A(T) , $$
e questa è l'@eq:lgb-girard. Le due dimostrazioni concordano, come deve essere: sulla sfera il teorema di Gauss-Bonnet locale e la divisione in fusi misurano la stessa cosa.

::: figure fig:lgb-girard {fig=g3-lgb-girard width=1.0}
La dimostrazione del teorema di Girard con i fusi. (a) Un triangolo geodetico $T$ e le tre circonferenze massime dei suoi lati. (b) I due fusi con angolo $\alpha$: quello che contiene $T$ e quello opposto, che contiene $-T$. (c) Tutti e sei i fusi insieme: coprono $T$ e $-T$ tre volte ognuna, e il resto della sfera una volta.
:::

::: example ex:lgb-icosahedron (L'icosaedro sferico)
Proiettiamo le venti facce di un icosaedro regolare dal suo centro sulla sfera circoscritta di raggio $r$. Otteniamo venti triangoli geodetici congruenti che coprono la sfera, cinque in ognuno dei dodici vertici. Quindi ogni angolo è $2\pi/5$, e per l'@eq:lgb-girard ogni triangolo ha area $r^2(6\pi/5 - \pi) = \pi r^2/5$. I venti triangoli hanno in tutto area $4\pi r^2$, l'area della sfera, come deve essere.
:::

## Triangoli a curvatura negativa

Il Capitolo 12 mostra che la pseudosfera ha $K = -1$, e che la regione $v > 1$ del semipiano superiore con la metrica $(du^2 + dv^2)/v^2$ si avvolge sulla pseudosfera con un'isometria locale (@ex:ccs-pseudosphere-map). In questa carta le geodetiche sono le rette verticali e le semicirconferenze con centro sull'asse $u$ (@thm:ccs-hyperbolic-geodesics). Gli angoli sono quelli del piano, poiché la metrica è un multiplo del prodotto scalare.

::: example ex:lgb-pseudosphere-triangle (Un triangolo sulla pseudosfera)
Prendiamo i punti $A = (0, 1.5)$, $B = (0, 4)$ e $C = (1.5, 2.5)$ nel semipiano. Il lato $AB$ sta sulla retta $u = 0$. Il lato $AC$ sta sulla semicirconferenza per $A$ e $C$ con centro sull'asse $u$, nel punto $(25/12, 0)$, e il lato $BC$ sulla semicirconferenza con centro $(-5/2, 0)$. I tre archi stanno in $v > 1$, quindi le loro immagini delimitano un triangolo geodetico sulla pseudosfera. Gli angoli tra le tangenti degli archi nei vertici sono circa $35.75^\circ$, $57.99^\circ$ e $71.13^\circ$, con somma $164.88^\circ$. L'area del triangolo è
$$ \int_0^{1.5} \int_{v_1(u)}^{v_2(u)} \frac{dv\,du}{v^2} \approx 0.26394 , $$
dove $v_1$ e $v_2$ descrivono le due semicirconferenze. Poiché $K = -1$, il @thm:lgb-angle-sum dice che la somma degli angoli è $\pi - 0.26394$, cioè $164.88^\circ$. L'@exr:lgb-pseudosphere-triangle chiede i dettagli.
:::

Sulla pseudosfera ogni triangolo geodetico ha somma degli angoli minore di $\pi$, e la sua area è $\pi$ meno la somma, quindi è minore di $\pi$ per quanto lunghi siano i suoi lati (@prop:ccs-hyperbolic-area).

## Triangoli piccoli

La somma degli angoli dice anche quanto un piccolo triangolo geodetico è diverso da un triangolo del piano. Su una sfera la risposta è una regola classica dei topografi.

::: theorem thm:lgb-legendre (Teorema di Legendre)
Sia $T$ un triangolo geodetico su una sfera di raggio $r$, con lati $a$, $b$, $c$, angoli $\alpha$, $\beta$, $\gamma$ ed eccesso sferico $\varepsilon = \alpha + \beta + \gamma - \pi$. Siano $\alpha'$, $\beta'$, $\gamma'$ gli angoli del triangolo del piano con gli stessi lati $a$, $b$, $c$. Se tutti e tre i lati sono al più $\ell$, allora
$$ \alpha' = \alpha - \frac{\varepsilon}{3} + O\Big( \frac{\ell^4}{r^4} \Big) , $$
e lo stesso vale per $\beta'$ e $\gamma'$.
:::

Qui non dimostriamo il teorema. In parole: all'ordine $\ell^2/r^2$, la sfera divide l'eccesso $\varepsilon$ in parti uguali tra i tre angoli. Per l'@eq:lgb-girard l'eccesso è l'area divisa per $r^2$, e l'area è vicina all'area del triangolo piano. Quindi un topografo può risolvere un triangolo sferico come un triangolo piano: toglie un terzo dell'eccesso da ogni angolo misurato e usa le formule del piano. Un triangolo sulla Terra ($r \approx 6371$ km) con tre lati di $50$ km ha area di circa $1083$ km$^2$, e il suo eccesso è circa $2.67 \times 10^{-5}$, cioè $5.5$ secondi d'arco. È poco, ma più dell'errore di un buono strumento del Settecento.

::: check chk:lgb-triangles
1. Un triangolo geodetico sulla sfera unitaria ha angoli $\frac{\pi}{2}$, $\frac{\pi}{3}$ e $\frac{\pi}{3}$. Trova la sua area.
2. Un triangolo geodetico su una superficie con $K < 0$ può avere due angoli retti?
3. Un quadrilatero geodetico su una superficie ha quattro angoli retti. Qual è la sua curvatura totale?
:::
