---
title: I triangoli come definizione
source: content/G17-geometric-group-theory/09-cat-zero-spaces/01-catz-opening.md
source_hash: "fa02f956"
translator: agent
reviewed_by: ""
---

Un triangolo in uno spazio geodetico $X$ è formato da tre punti e da tre geodetiche tra loro, i suoi lati. Per la disuguaglianza triangolare nei suoi vertici $p, x, y$ esistono punti $\bar p, \bar x, \bar y \in E^2$ tali che
$$ |\bar p - \bar x| = d(p, x) , \qquad |\bar p - \bar y| = d(p, y) , \qquad |\bar x - \bar y| = d(x, y) . $$
Formano il *triangolo di confronto*, che è unico a meno di un movimento del piano. Un punto $z$ su un lato, diciamo alla frazione $t$ di $[x, y]$, ha un punto di confronto $\bar z$ alla frazione $t$ di $[\bar x, \bar y]$.

Nel piano la distanza da un vertice a un punto del lato opposto dipende dai tre lati. Sia $\bar z = (1 - t)\bar x + t\bar y$. I vettori $u = \bar x - \bar p$ e $v = \bar y - \bar p$ soddisfano $|(1 - t)u + tv|^2 = (1 - t)|u|^2 + t|v|^2 - t(1 - t)|u - v|^2$, come vedi se svolgi i prodotti. Quindi
$$ |\bar p - \bar z|^2 = (1 - t)\, d(p, x)^2 + t\, d(p, y)^2 - t(1 - t)\, d(x, y)^2 . $$ {#eq:catz-stewart}

::: example ex:catz-medians (Tre mediane)
Prendi $t = \frac12$ nell'@eq:catz-stewart.

1. *Piano.* In un triangolo con lati $3, 4, 5$ sia $m$ il punto medio del lato $5$. Allora $|\bar p - \bar m|^2 = \frac{9 + 16}{2} - \frac{25}{4} = \frac{25}{4}$, quindi la mediana ha lunghezza $2.5$.
2. *Albero.* un tripode è un albero con un vertice interno $o$ e tre gambe. Ogni gamba abbia lunghezza $1$. Gli estremi $p, x, y$ distano $2$ l'una dall'altra e il punto medio di $[x, y]$ è $o$. Quindi la mediana è $1$. Nel piano è $\sqrt3 = 1.732$.
3. *Sfera.* Il polo nord $p$ e due punti $x, y$ sull'equatore con longitudini $0$ e $\frac\pi2$ distano $\frac\pi2$ l'uno dall'altro sulla sfera unitaria. Ogni punto dell'equatore dista $\frac\pi2 = 1.571$ da $p$. Nel piano la mediana è $\frac{\sqrt3}{2} \cdot \frac\pi2 = 1.360$.
:::

Quindi i triangoli in un albero sono più sottili che nel piano, e sulla sfera sono più spessi. Per un teorema di G8 i triangoli in una varietà completa semplicemente connessa con curvatura al più $0$ non sono più spessi che nel piano. Un albero non ha tensore di curvatura, quindi prendiamo il confronto come definizione.

::: check chk:catz-opening
1. Un tripode ha le gambe $1, 1, 4$. Calcola la mediana dall'estremo della gamba lunga, e la mediana del triangolo di confronto.
2. Per quali triangoli nel piano la mediana relativa al lato $a$ è uguale a $\frac a2$?
:::
