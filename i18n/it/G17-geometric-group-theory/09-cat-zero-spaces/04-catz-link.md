---
title: Un criterio locale
source: content/G17-geometric-group-theory/09-cat-zero-spaces/04-catz-link.md
source_hash: "c796974c"
translator: agent
reviewed_by: ""
---

Per gli spazi formati da poligoni esiste un criterio che guarda solo gli angoli. Enunciamo due teoremi senza dimostrazione e li usiamo per i gruppi.

Un *complesso di poligoni* è uno spazio connesso $K$ che si ottiene da poligoni convessi in $E^2$ incollando i lati con isometrie. La distanza di due punti è l'estremo inferiore delle lunghezze dei cammini formati da un numero finito di segmenti. Diciamo che $K$ ha *un numero finito di forme* se i suoi poligoni sono congruenti a un numero finito di poligoni. Allora $K$ è uno spazio geodetico completo [@bridsonhaefliger1999, Theorem I.7.50].

::: definition def:catz-link (Link di un vertice)
Sia $v$ un vertice di un complesso $K$ di poligoni. Il link di $v$ è un grafo. I suoi vertici sono gli inizi dei lati di $K$ in $v$. Per ogni angolo di un poligono in $v$ il link ha un lato, che unisce i due lati dell'angolo. La lunghezza di questo lato è l'ampiezza dell'angolo.
:::

Un lato di $K$ con tutti e due gli estremi in $v$ dà due vertici del link (@fig:catz-links).

::: figure fig:catz-links {fig=g17-catz-links width=1.0}
Tre complessi (in alto) e il link di un vertice (in basso). (a) Un quadrato con lati opposti incollati è un toro. Il suo link è un laccio di quattro lati. (b) In un vertice di un cubo si incontrano tre quadrati, e il laccio ha lunghezza soltanto $\frac{3\pi}{2}$. (c) Sette triangoli con lati $x_i, x_{i+1}, x_{i+3}$, di cui due sono disegnati. Il link ha $14$ vertici (vuoti per l'inizio di un lato $x_i$) e $21$ lati di lunghezza $\frac\pi3$, e i suoi lacci più corti hanno sei lati.
:::

::: definition def:catz-nonpositive (Curvatura non positiva)
Uno spazio metrico $X$ ha curvatura non positiva se per ogni $x \in X$ esiste una palla $B(x, r)$ con $r > 0$ che è uno spazio CAT(0) rispetto alla distanza di $X$.
:::

Una circonferenza ha curvatura non positiva, poiché le sue palle piccole sono segmenti. Ma non è uno spazio CAT(0).

::: theorem thm:catz-link-condition (Condizione sul link)
Sia $K$ un complesso di poligoni con un numero finito di forme. Allora $K$ ha curvatura non positiva esattamente quando per ogni vertice $v$ ogni laccio iniettivo nel link di $v$ ha lunghezza almeno $2\pi$.
:::

Questa è la **condizione sul link** per i complessi di dimensione $2$. Non la dimostriamo. La fonte è [@bridsonhaefliger1999, Teorema II.5.5 e Lemma II.5.6], che tratta anche i complessi di poliedri.

::: theorem thm:catz-cartan-hadamard (Cartan e Hadamard per spazi metrici)
Sia $X$ uno spazio metrico connesso e completo che ha curvatura non positiva. Allora il suo rivestimento universale, con la distanza data dalle lunghezze dei cammini come nel @cor:qiso-universal-cover, è uno spazio CAT(0).
:::

Anche questo teorema è enunciato senza dimostrazione [@bridsonhaefliger1999, Teorema II.4.1]. Per le varietà il teorema è in G8.

::: corollary cor:catz-complexes (Gruppi dei complessi)
Sia $K$ un complesso finito di poligoni che soddisfa la condizione sul link. Allora il suo rivestimento universale $\widetilde K$ è uno spazio CAT(0) contraibile, $\pi_1(K)$ vi agisce geometricamente e $\pi_1(K)$ non ha torsione. Quindi è infinito o banale.
:::

::: proof
Lo spazio $K$ è compatto, completo e geodetico. Per i due teoremi $\widetilde K$ è CAT(0), ed è contraibile per la @prop:catz-geodesics. Per il @cor:qiso-universal-cover il gruppo del rivestimento agisce geometricamente e liberamente. Per il @lem:catz-proper $\widetilde K$ è completo, quindi per il @thm:catz-fixed-point è possibile solo il sottogruppo finito banale.
:::

::: example ex:catz-cones (Coni)
Incolla $k$ quadranti in ciclo attorno a un angolo comune. Il risultato è un cono con angolo totale $\theta = \frac{k\pi}{2}$ nel suo vertice (@fig:catz-cones).

1. Sia $k = 3$. Due punti a distanza $1$ dal vertice, con angolo $\frac{3\pi}{4}$ tra loro da tutte e due le parti, sono uniti da due geodetiche di lunghezza $2\sin\frac{3\pi}{8} = 1.848$. Quindi il cono non è uno spazio CAT(0).
2. Sia $k = 5$. Taglia i quadranti in quadrati unitari. Il link del vertice è un laccio di lunghezza $\frac{5\pi}{2}$, e tutti gli altri link sono lacci di lunghezza $2\pi$. Il cono è semplicemente connesso, quindi è uno spazio CAT(0).
:::

::: figure fig:catz-cones {fig=g17-catz-cones width=1.0}
Coni con angoli totali $\frac{3\pi}{2}$, $2\pi$ e $\frac{5\pi}{2}$, aperti con un taglio. I due bordi del taglio si incollano. In (a) due geodetiche uniscono $p$ e $q$, e la seconda attraversa il taglio. In (c) il cono non entra nel piano, quindi un quarto è disegnato separatamente. La geodetica da $p$ a $q$ passa per il vertice.
:::

::: example ex:catz-seven (Un gruppo con sette generatori)
Sia $G$ il gruppo con generatori $x_0, \dots, x_6$ e relazioni $x_i x_{i+1} x_{i+3} = 1$ per $i = 0, \dots, 6$, con indici mod $7$. Incolla sette triangoli equilateri di lato $1$ lungo queste parole. Il complesso $K$ ha un vertice, sette lati e sette triangoli, e $\pi_1(K) = G$.

Il link ha i $14$ vertici $x_i^-$ e $x_i^+$, l'inizio e la fine del lato $x_i$. L'angolo tra $x_i$ e $x_{i+1}$ unisce $x_i^+$ a $x_{i+1}^-$. Con gli altri due angoli vedi che $x_j^+$ è unito a $x_{j+1}^-$, $x_{j+2}^-$ e $x_{j+4}^-$. Le sei differenze tra due dei numeri $1, 2, 4$ sono i sei numeri $1, \dots, 6$ mod $7$, ognuno una volta. Quindi due vertici diversi $x_j^+$ e $x_k^+$ hanno esattamente un vicino comune. Quindi non c'è nessun laccio con due o quattro lati. Ogni laccio ha un numero pari di lati, quindi la sua lunghezza è almeno $6 \cdot \frac\pi3 = 2\pi$.

Per il @cor:catz-complexes il gruppo $G$ è infinito o banale. Non è banale, poiché i vettori
$$ (1,0,0),\ (0,1,0),\ (0,0,1),\ (1,1,0),\ (0,1,1),\ (1,1,1),\ (1,0,1) \in (\mathbb{Z}/2)^3 $$
soddisfano le sette relazioni in quest'ordine. Quindi $G$ è un gruppo infinito senza torsione. Il Capitolo 8 studia lo stesso gruppo con lo stesso grafo.
:::

::: check chk:catz-link
1. Le quattro facce di un tetraedro regolare formano un complesso di triangoli. Calcola la lunghezza del link di un vertice. Perché con lo stesso incollamento nessun'altra scelta di triangoli può soddisfare la condizione sul link?
2. La relazione $tat^{-1}a^{-2} = 1$ di $BS(1, 2)$ dà un pentagono regolare con lati incollati. Trova un laccio di tre lati nel suo link, e confronta la sua lunghezza con $2\pi$.
:::
