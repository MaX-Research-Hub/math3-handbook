---
title: Esercizi
source: content/G2-classical-geometry/03-space-isometries/exercises.md
source_hash: "0ff54875"
translator: agent
reviewed_by: ""
---

::: exercise exr:isp-permutation-axis {level=1}
Trova l'asse e l'angolo di ciascuna rotazione.

1. La matrice con righe $(0, 1, 0)$, $(0, 0, 1)$, $(1, 0, 0)$.
2. La matrice con righe $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, -1)$.
:::

::: exercise exr:isp-tetra-dual {level=1}
Trova i centri delle quattro facce del tetraedro di vertici $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$, $(-1, -1, 1)$. Dimostra che sono i vertici di un tetraedro regolare, e trova il fattore e la matrice che mandano il primo tetraedro su quello.
:::

::: exercise exr:isp-icosahedron-edges {level=1}
Dimostra che ogni vertice dell'icosaedro del @thm:isp-five-solids ha esattamente altri cinque vertici alla distanza $2$, e che tutte le altre distanze tra vertici sono maggiori. Deduci che l'icosaedro ha $30$ spigoli e $20$ facce, e verifica la formula di Eulero.
:::

::: exercise exr:isp-two-reflections {level=2}
Scrivi la rotazione $(x, y, z) \mapsto (-y, x, z)$ come prodotto di due riflessioni rispetto a piani. Poi scrivi il moto elicoidale $(x, y, z) \mapsto (-y, x, z + 2)$ come prodotto di quattro riflessioni, e dimostra che tre non bastano.
:::

::: exercise exr:isp-types {level=2}
Trova il tipo di ogni isometria. Trova l'asse e l'angolo di una rotazione, di un moto elicoidale o di una rotoriflessione, e il piano di una riflessione o di una glissoriflessione.

1. $(x, y, z) \mapsto (z + 1, x + 1, y + 1)$.
2. $(x, y, z) \mapsto (2 - x, -y, -z)$.
3. $(x, y, z) \mapsto (x + 1, y, -z)$.
4. $(x, y, z) \mapsto (-y, x, -z)$.
:::

::: exercise exr:isp-prism {level=2}
Una scatola ha base quadrata di lato $1$ e altezza $2$. Trova il suo gruppo di rotazioni e il suo gruppo completo di simmetrie, con i rispettivi ordini. Quale tipo del @thm:isp-finite-o3 è ciascuno?
:::

::: exercise exr:isp-octahedral-classes {level=2}
Trova le classi di coniugio del gruppo ottaedrico $\mathcal{O}$. Usa il @lem:isp-conjugate, e associa ogni classe a un tipo di ciclo di $S_4$ tramite l'isomorfismo del @thm:isp-octahedral.
:::

::: exercise exr:isp-rodrigues-111 {level=2}
Usa il @thm:isp-rodrigues per trovare la matrice della rotazione di $2\pi/3$ attorno a $\mathbf{u} = (1, 1, 1)/\sqrt{3}$. Confrontala con la matrice $C$ dell'@ex:isp-cyclic. Qual è la rotazione di $-2\pi/3$?
:::

::: exercise exr:isp-cube-48 {level=2}
Dimostra che il gruppo completo di simmetrie del cubo $(\pm 1, \pm 1, \pm 1)$ è $\mathcal{O} \times \{\pm I\}$ e ha $48$ elementi. Quanti di essi sono riflessioni rispetto a piani, e quante sono rotoriflessioni?
:::

::: exercise exr:isp-euler-eigen {level=3}
Dai una seconda dimostrazione del @thm:isp-euler con gli autovalori. Sia $A$ in $SO(3)$. Dimostra che ogni autovalore complesso di $A$ ha valore assoluto $1$, e che il polinomio caratteristico ha una radice reale. Usa il prodotto dei tre autovalori per dimostrare che $1$ è un autovalore.
:::

::: exercise exr:isp-five-solids-unique {level=3}
Dimostra che due poliedri regolari con lo stesso simbolo di Schläfli sono simili. Scalali in modo che abbiano spigoli uguali, manda un vertice del primo, con i suoi spigoli, su uno del secondo, e dimostra che l'isometria manda tutto il primo solido sul secondo.
:::

::: exercise exr:isp-pole-icosahedron {level=3}
Completa il caso $(2, 3, 5)$ del @thm:isp-finite-so3. Sia $\Omega$ l'orbita di $12$ poli. Dimostra che $-p$ sta in $\Omega$ per ogni $p$ in $\Omega$, e che gli altri $10$ punti formano due pentagoni regolari in piani perpendicolari a $p$. Poi dimostra che $\Omega$ è l'insieme dei vertici di un icosaedro regolare.
:::

::: exercise exr:isp-trace-class {level=3}
Dimostra che due elementi di $SO(3)$ sono coniugati in $SO(3)$ se e solo se hanno la stessa traccia. Vale lo stesso nel gruppo $\mathcal{O}$? In $\mathcal{I}$?
:::

::: exercise exr:isp-full-groups {level=3 compute=true}
Usa `Generate` di `examples/G2/rot3` con $-I$ tra i generatori per elencare i $120$ elementi di $\mathcal{I} \times \{\pm I\}$. Ordinali per determinante e traccia. Trova le $15$ riflessioni e i piani dei loro specchi, e verifica che gli altri elementi opposti sono rotoriflessioni. Fai lo stesso per i $48$ elementi del gruppo completo del cubo.
:::

::: exercise exr:isp-euler-sphere {level=4 source=euler1776}
Eulero enunciò il suo teorema per una sfera: in ogni moto di una sfera attorno al suo centro, un diametro resta fermo. Dimostra questo con la geometria e senza matrici. Supponiamo che il moto mandi un punto $A$ in $B$ e $B$ in $C$, e considera i piani che dividono a metà gli archi $AB$ e $BC$.
:::

::: exercise exr:isp-klein-vertices {level=4 source=klein1884}
Klein colloca l'icosaedro nella sfera unitaria con due vertici ai poli, e proietta la sfera stereograficamente dal polo nord sul piano complesso. Sia $\varepsilon = e^{2\pi i/5}$. Dimostra che i vertici vanno in $0$, $\infty$ e i dieci punti $\varepsilon^\nu(\varepsilon + \varepsilon^4)$ e $\varepsilon^\nu(\varepsilon^2 + \varepsilon^3)$ per $\nu = 0, \ldots, 4$.
:::

::: exercise exr:isp-dihedral-angle {level=4 source=coxeter1973}
Coxeter dà l'angolo diedro $\delta$ del poliedro regolare $\{p, q\}$ con $\sin(\delta/2) = \cos(\pi/q) / \sin(\pi/p)$. Dimostra questa formula, e calcola $\delta$ per i cinque solidi. Verifica i tuoi valori per il cubo e l'ottaedro con le coordinate del @thm:isp-five-solids.
:::

## Parliamone

- Un moto elicoidale non ha punti fissi, ma ha una retta fissa, il suo asse. Quali isometrie dello spazio hanno una retta fissa, e quali hanno un punto fisso?
- I cinque solidi platonici compaiono nei dadi, nelle molecole e nei virus. Perché molti virus hanno la forma di un icosaedro e non di un cubo?
- Progetto: costruisci in carta i modelli dei cinque solidi. Per ciascuno, segna gli assi delle rotazioni e conta le rotazioni con la @prop:isp-order.
