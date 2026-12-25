---
title: I solidi platonici
source: content/G2-classical-geometry/03-space-isometries/03-isp-platonic.md
source_hash: "e8619ec4"
translator: agent
reviewed_by: ""
---

Un cubo ha sei facce quadrate, tre a ciascun vertice, e ogni faccia, spigolo e vertice è come tutti gli altri. Altri quattro solidi hanno questa proprietà, e nessun altro. Euclide concluse gli *Elementi* con questo fatto [@heath1908]. In questa sezione lo dimostriamo con la formula di Eulero e costruiamo i cinque solidi con le coordinate.

Un poliedro convesso è un'intersezione limitata di un numero finito di semispazi chiusi, con un punto interno. Il suo bordo è formato da poligoni convessi, le facce. Due facce si incontrano in uno spigolo o in un vertice oppure non si incontrano affatto, e ogni spigolo appartiene esattamente a due facce. Due facce con uno spigolo in comune formano un angolo, l'angolo diedro in quello spigolo.

::: definition def:isp-regular-polyhedron (Poliedro regolare) {lean="none: the definition uses the faces and dihedral angles of a convex polyhedron, which this library has not defined yet"}
Un **poliedro regolare** è un poliedro convesso con queste proprietà: tutte le sue facce sono poligoni regolari congruenti, in ogni vertice si incontra lo stesso numero di facce e tutti i suoi angoli diedri sono uguali. Un poliedro regolare è chiamato anche **solido platonico**.
:::

::: definition def:isp-schlafli (Simbolo di Schläfli) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
Un poliedro regolare le cui facce sono $p$-agoni regolari, con $q$ facce in ogni vertice, ha **simbolo di Schläfli** $\{p, q\}$.
:::

Una faccia ha almeno $3$ lati e un vertice appartiene ad almeno $3$ facce, quindi $p \ge 3$ e $q \ge 3$. Il cubo è $\{4, 3\}$. Ludwig Schläfli usò questi simboli per le figure regolari in ogni dimensione [@schlafli1901].

::: proposition prop:isp-schlafli-inequality (La disuguaglianza di Schläfli)
Un poliedro regolare $\{p, q\}$ con $V$ vertici, $E$ spigoli e $F$ facce soddisfa
$$\frac{1}{p} + \frac{1}{q} = \frac{1}{2} + \frac{1}{E}, \qquad V = \frac{2E}{q}, \qquad F = \frac{2E}{p}.$$
In particolare $(p - 2)(q - 2) < 4$.
:::

::: proof
Contiamo le coppie (faccia, spigolo di quella faccia). Ogni faccia ha $p$ spigoli e ogni spigolo appartiene a $2$ facce, quindi $pF = 2E$. Contiamo le coppie (vertice, spigolo in quel vertice) allo stesso modo. Ogni vertice appartiene a $q$ spigoli e ogni spigolo ha $2$ estremi, quindi $qV = 2E$. Sostituiamo $V = 2E/q$ e $F = 2E/p$ nella formula di Eulero $V - E + F = 2$, che il @thm:sph-legendre-euler dimostra per ogni poliedro convesso. Dividiamo per $2E$:
$$\frac{1}{q} - \frac{1}{2} + \frac{1}{p} = \frac{1}{E}.$$
Il membro di destra è positivo, quindi $1/p + 1/q > 1/2$. Moltiplichiamo per $2pq$: $2q + 2p > pq$, che è $(p - 2)(q - 2) < 4$.
:::

::: lean prop:isp-schlafli-inequality
:::

Le coppie $(p, q)$ con $p, q \ge 3$ e $(p - 2)(q - 2) < 4$ sono $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ e $(5, 3)$. Per ciascuna, la formula dà $E$, e poi $V$ e $F$.

| Simbolo | Nome | $V$ | $E$ | $F$ |
|---|---|---|---|---|
| $\{3, 3\}$ | tetraedro | $4$ | $6$ | $4$ |
| $\{4, 3\}$ | cubo | $8$ | $12$ | $6$ |
| $\{3, 4\}$ | ottaedro | $6$ | $12$ | $8$ |
| $\{5, 3\}$ | dodecaedro | $20$ | $30$ | $12$ |
| $\{3, 5\}$ | icosaedro | $12$ | $30$ | $20$ |

C'è un secondo punto di vista sulla disuguaglianza, quello di Euclide. Un angolo di un $p$-agono regolare è $(1 - 2/p)\pi$. In un vertice di un poliedro convesso gli angoli delle facce hanno somma minore di $2\pi$, poiché le facce si piegano fuori dal piano. Quindi $q(1 - 2/p)\pi < 2\pi$, e questa è di nuovo $(p - 2)(q - 2) < 4$. La @fig:isp-schlafli mostra i cinque casi. Sei triangoli, quattro quadrati o tre esagoni riempiono esattamente l'angolo $2\pi$, quindi restano piani e ricoprono il piano, come nel Capitolo 4.

::: figure fig:isp-schlafli {fig=g2-isp-schlafli width=1}
Le facce in un vertice, distese nel piano. Per $\{3, 3\}$, $\{3, 4\}$, $\{3, 5\}$, $\{4, 3\}$ e $\{5, 3\}$ resta un vuoto, e chiudendo il vuoto le facce si piegano in un vertice. Tre esagoni $\{6, 3\}$ non lasciano vuoto e restano piani.
:::

## I cinque solidi esistono

::: theorem thm:isp-five-solids (I cinque poliedri regolari) {lean="none: the statement uses regular polyhedra, which this library has not defined yet"}
Il simbolo di Schläfli di un poliedro regolare è uno tra $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ e $\{3, 5\}$. Per ciascuno di questi simboli esiste un poliedro regolare.
:::

::: proof
La prima affermazione è la @prop:isp-schlafli-inequality e la lista che segue. Per la seconda, sia $\varphi = (1 + \sqrt{5})/2$, quindi $\varphi^2 = \varphi + 1$. Prendiamo gli inviluppi convessi di questi punti.

1. Tetraedro: $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$, $(-1, -1, 1)$.
2. Cubo: gli $8$ punti $(\pm 1, \pm 1, \pm 1)$.
3. Ottaedro: i $6$ punti $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$, $(0, 0, \pm 1)$.
4. Icosaedro: i $12$ punti $(0, \pm 1, \pm\varphi)$, $(\pm 1, \pm\varphi, 0)$, $(\pm\varphi, 0, \pm 1)$.
5. Dodecaedro: gli $8$ punti $(\pm 1, \pm 1, \pm 1)$ e i $12$ punti $(0, \pm\varphi, \pm\varphi^{-1})$, $(\pm\varphi^{-1}, 0, \pm\varphi)$, $(\pm\varphi, \pm\varphi^{-1}, 0)$.

In ogni caso le facce e il loro numero si possono verificare a mano, e l'@exr:isp-icosahedron-edges lo fa per l'icosaedro. Ogni modello è anche regolare. Nella @sec:isp-solid-groups troviamo, per ogni modello, un gruppo di rotazioni che manda il modello su sé stesso e trasforma ogni spigolo orientato in ogni altro spigolo orientato. Una rotazione conserva lunghezze e angoli. Quindi tutte le facce sono congruenti, tutti i vertici appartengono allo stesso numero di facce e tutti gli angoli diedri sono uguali. Le facce sono regolari perché una rotazione attorno al centro di una faccia permuta ciclicamente i suoi spigoli.
:::

::: example ex:isp-icosahedron
Nell'icosaedro, prendi il vertice $a = (0, 1, \varphi)$. Con $\varphi^2 = \varphi + 1$, il quadrato della distanza da $a$ a $(1, \varphi, 0)$ è $1 + (\varphi - 1)^2 + \varphi^2 = 4$. I cinque vertici alla distanza $2$ da $a$ sono $(0, -1, \varphi)$, $(\pm 1, \varphi, 0)$ e $(\pm\varphi, 0, 1)$, e gli altri sei sono più lontani. Gli spigoli hanno lunghezza $2$, cinque di essi partono da $a$ e finiscono nei vertici di un pentagono regolare. In $a$ si incontrano cinque triangoli, come dice $\{3, 5\}$.
:::

La @fig:isp-opening all'inizio del capitolo mostra i cinque modelli. Il teorema non dice nulla sull'unicità. Due poliedri regolari con lo stesso simbolo sono simili, e l'@exr:isp-five-solids-unique chiede una dimostrazione. La dimostrazione costruisce il solido faccia per faccia: le facce in un vertice sono determinate da $p$ e $q$ a meno di un'isometria, e lo sono anche le facce adiacenti [@coxeter1948].

## Duali

Metti un punto al centro di ogni faccia di un cubo. I sei punti sono i vertici di un ottaedro. Metti un punto al centro di ogni faccia di quell'ottaedro: gli otto punti sono i vertici di un cubo più piccolo.

::: definition def:isp-dual (Poliedro duale) {lean="none: the definition uses regular polyhedra, which this library has not defined yet"}
Il **poliedro duale** di un poliedro regolare $P$ è l'inviluppo convesso dei centri delle facce di $P$.
:::

Se $P$ è $\{p, q\}$, il suo duale è $\{q, p\}$. Una faccia di $P$ dà un vertice del duale, e le $q$ facce in un vertice di $P$ danno una faccia del duale con $q$ lati. Quindi il duale del tetraedro è un tetraedro, il cubo e l'ottaedro sono duali l'uno dell'altro, e il dodecaedro e l'icosaedro sono duali l'uno dell'altro. La @fig:isp-duals mostra le tre coppie.

::: example ex:isp-cube-dual
I centri delle facce del cubo $(\pm 1, \pm 1, \pm 1)$ sono $(\pm 1, 0, 0)$, $(0, \pm 1, 0)$ e $(0, 0, \pm 1)$. Questi sono i vertici dell'ottaedro del @thm:isp-five-solids. Il centro della faccia $x + y + z = 1$ di quell'ottaedro è $(1/3, 1/3, 1/3)$, quindi il duale dell'ottaedro è il cubo con vertici $(\pm 1/3, \pm 1/3, \pm 1/3)$.
:::

::: figure fig:isp-duals {fig=g2-isp-duals width=1}
Le tre coppie duali. Ogni solido è disegnato con il suo duale all'interno, i cui vertici sono i centri delle facce. (a) Il tetraedro e il suo tetraedro duale. (b) Il cubo e l'ottaedro. (c) Il dodecaedro e l'icosaedro.
:::

::: check chk:isp-platonic
1. Usa la @prop:isp-schlafli-inequality per trovare $E$ per $\{3, 5\}$.
2. Quale simbolo è il duale di $\{5, 3\}$?
3. Perché nessun poliedro regolare può avere facce esagonali?
:::
