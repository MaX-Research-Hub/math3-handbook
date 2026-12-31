---
title: Complessi cubici
source: content/G17-geometric-group-theory/11-cube-complexes/02-spcc-cubes.md
source_hash: "b3723514"
translator: agent
reviewed_by: ""
---

::: definition def:spcc-cube-complex (Complesso cubico)
Un **complesso cubico** è un complesso di celle connesso $X$ con le seguenti proprietà. Ogni $n$-cella è una copia del cubo $[0, 1]^n$. L'applicazione di incollaggio della $n$-cella manda ognuna delle sue $2n$ facce con un'isometria su una faccia $[0, 1]^{n-1}$ di un cubo, seguita dall'applicazione di una $(n-1)$-cella in $X$. Le dimensioni delle celle sono limitate.
:::

La dimensione massima di una cella è la dimensione di $X$. La distanza di due punti è l'estremo inferiore delle lunghezze dei cammini formati da un numero finito di segmenti, come nella Sezione 9.4. Allora $X$ è uno spazio geodetico completo [@bridsonhaefliger1999, Theorem I.7.50]. Un complesso di celle di dimensione al più $2$ i cui lati stanno tutti in quadrati è un complesso di poligoni come nel Capitolo 9, e lo chiamiamo *complesso di quadrati*.

Due facce dello stesso cubo si possono incollare tra loro. Per esempio, un toro è un quadrato con i lati opposti incollati. Un grafo è un complesso cubico di dimensione $1$.

## Link e complessi flag

Sia $x$ un vertice di $X$. Ognuno degli angoli di un $n$-cubo in $x$, con $n \geq 1$, determina un simplesso con $n$ vertici, uno per ogni lato del cubo in quell'angolo. Il *link* $\operatorname{lk}(x)$ si ottiene incollando questi simplessi, così come $X$ si ottiene incollando i cubi. I suoi vertici sono i lati orientati di $X$ che partono da $x$. Un laccio in $x$ ne dà due. In dimensione $2$ questo è il grafo della @def:catz-link, e ogni lato del grafo ha lunghezza $\frac\pi2$.

Un link può avere un simplesso i cui vertici non sono tutti distinti, oppure due simplessi con gli stessi vertici. La definizione seguente esclude tutti e due i casi.

::: definition def:spcc-flag (Complesso flag)
Un complesso simpliciale è un **complesso flag** se ogni insieme finito di vertici a due a due uniti da lati è l'insieme dei vertici di un simplesso. Diciamo che un link *è flag* se è un complesso simpliciale e un complesso flag.
:::

In un complesso flag il grafo dei vertici e dei lati determina tutti gli altri simplessi. Quindi il link conosce un cubo appena conosce i quadrati in un angolo (@fig:spcc-flag).

::: figure fig:spcc-flag {fig=g17-spcc-flag width=1.0}
Tre quadrati in un angolo, e il link di quell'angolo. (a) I tre quadrati senza il cubo. Il link è un triangolo senza il suo interno, quindi non è flag. Attorno al vertice c'è solo l'angolo $\frac{3\pi}{2}$. (b) Con il cubo pieno il triangolo è riempito, e il link è flag. (c) Quattro quadrati in un vertice. Il link ha quattro vertici, e non ce ne sono tre a due a due uniti.
:::

::: theorem thm:spcc-gromov (Condizione di Gromov sul link)
Un complesso cubico è a curvatura non positiva esattamente quando il link di ogni vertice è un flag.
:::

Lo dimostriamo per i complessi di quadrati. Per dimensioni superiori lo enunciamo soltanto: la fonte è [@gromov1987], con dimostrazioni in [@bridsonhaefliger1999, Theorem II.5.20]. Se un cubo è incollato a se stesso, prima taglia ogni $n$-cubo in $2^n$ cubi uguali, per due volte. Allora i cubi sono incorporati e la condizione sui link afferma lo stesso.

::: proof
Sia $X$ di dimensione al più $2$. Se un lato di $X$ non sta in nessun quadrato, incolla un quadrato lungo questo lato. Questo non cambia il fatto che $X$ sia a curvatura non positiva o no, né che un link sia flag o no, poiché la proiezione del quadrato su questo lato non allunga nessun cammino. Quindi possiamo applicare il @thm:catz-link-condition. Nel link di un vertice un laccio iniettivo con $k$ lati ha lunghezza $\frac{k\pi}{2}$. Quindi $X$ è a curvatura non positiva esattamente quando nessun link ha un laccio iniettivo con $1$, $2$ o $3$ lati.

Un laccio con un lato è un lato da un vertice a se stesso. Un laccio con due lati è una coppia di lati con gli stessi estremi. Un grafo è un complesso simpliciale esattamente quando non ha né l'uno né l'altro. In un grafo così un laccio con tre lati corrisponde a tre vertici a due a due uniti. Il link di un complesso di quadrati non contiene $2$-simplessi, quindi è un complesso flag esattamente quando non esiste una terna così.
:::

::: corollary cor:spcc-cover (Rivestimenti universali)
Sia $X$ un complesso cubico in cui ogni link è flag. Allora il suo rivestimento universale è uno spazio CAT(0), quindi è contraibile.
:::

::: proof
Per il @thm:spcc-gromov $X$ è a curvatura non positiva, ed è completo. Così si applica il @thm:catz-cartan-hadamard. Uno spazio CAT(0) è contraibile lungo le sue geodetiche, per la @prop:catz-geodesics.

La dimostrazione si basa sul @thm:catz-cartan-hadamard, e in dimensione almeno $3$ sul @thm:spcc-gromov. Li abbiamo enunciati tutti e due senza dimostrazione. Anche le parti 2 e 3 della @prop:spcc-salvetti si basano su questi teoremi.
:::

::: example ex:spcc-cubes (Quattro complessi)
1. La superficie di un cubo ha in ogni vertice il link della @fig:spcc-flag (a). Non è a curvatura non positiva, mentre il cubo pieno lo è.
2. Il toro ottenuto da un quadrato con la parola $[a, b]$ ha un vertice. Siano $a^+$ e $a^-$ i lati orientati $a$ e $\bar a$ che partono da lì (nella Sezione 9.4 i segni sono invertiti). Il link è il laccio $a^+, b^+, a^-, b^-$ con quattro lati.
3. La *bottiglia di Klein* ottenuta da un quadrato con la parola $a\,a\,b\,b$ ha un vertice. In un angolo tra due lati $s, t$ della parola i lati orientati $\bar s$ e $t$ sono uniti. Quindi i lati del link sono $a^-a^+$, $a^-b^+$, $b^-b^+$ e $b^-a^+$. Formano un laccio $a^+, a^-, b^+, b^-$ con quattro lati, e il link è flag.
4. Siano $T_1$ e $T_2$ alberi. Il loro prodotto è un complesso di quadrati con un quadrato per ogni coppia di lati. Nel link di $(x, y)$ ogni lato di $T_1$ in $x$ è unito a ogni lato di $T_2$ in $y$, e non ci sono altri lati. Quindi tutti i lacci hanno un numero pari di lati, e il numero $2$ non compare. Il link è flag.
:::

::: check chk:spcc-cubes
1. Incolla due quadrati lungo tutto il loro bordo. Qual è il link di un vertice, e quale condizione non è soddisfatta?
2. Quanti vertici, lati e triangoli ha il link di un vertice nel complesso cubico $\mathbb{R}^3$ con vertici in $\mathbb{Z}^3$?
:::
