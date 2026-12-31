---
title: Esercizi
source: content/G8-riemannian-geometry/10-space-forms/exercises.md
source_hash: "293cbea2"
translator: agent
reviewed_by: ""
---

::: exercise exr:scc-volume {level=1}
Trova i volumi di $L(p, q)$ e $\mathbb{R}P^3$ con $K = 1$. Quale volume ha $SO(3)$ se la metrica è scalata in modo che la rotazione di $\theta \le \pi$ abbia distanza $\theta$ da $1$? Qual è allora $K$?
:::

::: exercise exr:scc-area {level=1}
1. Trova l'area di una superficie chiusa orientabile di genere $g \ge 2$ con $K = -1$, e con $K = k < 0$.
2. Una superficie iperbolica chiusa con $K = -1$ è suddivisa in $N$ triangoli con tutti gli angoli $\frac{\pi}{7}$. Trova $N$ per il genere $3$.
:::

::: exercise exr:scc-seven {level=1}
Quali degli spazi lenticolari $L(7, 1), \dots, L(7, 6)$ sono isometrici tra loro? Quanti sono distinti?
:::

::: exercise exr:scc-spherical-triangle {level=1}
1. Dimostra con l'@eq:scc-angle-law che la somma degli angoli di un triangolo in $S^2$ è maggiore di $\pi$.
2. Un triangolo in $S^2$ ha tre angoli di $120°$. Trova la sua area e il suo lato. Quanti triangoli di questo tipo ricoprono la sfera?
:::

::: exercise exr:scc-hyperboloid {level=2}
Dimostra l'@eq:scc-side-law per $k = -1$ con il modello dell'iperboloide.
:::

::: exercise exr:scc-orientable {level=2}
Dimostra che ogni forma spaziale sferica di dimensione dispari è orientabile.
:::

::: exercise exr:scc-rpn {level=2}
Dimostra che il gruppo di isometrie di $\mathbb{R}P^n$, $n \ge 2$, è $O(n+1)/\{1, -1\}$, e che è isomorfo a $SO(n+1)$ per $n$ pari.
:::

::: exercise exr:scc-even-order {level=2}
Un gruppo finito $G$ agisca liberamente e in modo continuo su uno spazio $X$ come nella @prop:lef-free-action.

1. Dimostra che $|G|$ divide $\chi(X)$. Usa il fatto che $\frac{1}{|G|}\sum_{g \in G} \operatorname{tr}(g)$ è la dimensione dello spazio dei vettori fissi, per ogni rappresentazione di $G$.
2. Che cosa segue per $S^n$ e per $S^n \times S^n$ con $n$ pari? Quale parte del @thm:scc-even non segue?
3. Trova un gruppo di ordine $4$ che agisce liberamente per isometrie su $S^2 \times S^2$.
:::

::: exercise exr:scc-klein-group {level=2}
Sia $\Gamma = \langle \alpha, \beta \rangle$ il gruppo di $K_{a,b}$ nell'@eq:scc-klein.

1. Dimostra che $\alpha\beta\alpha^{-1} = \beta^{-1}$, e che ogni elemento è $\beta^l\alpha^m$ per un'unica coppia di interi $l$, $m$.
2. Dimostra che $\langle \alpha^2, \beta \rangle \cong \mathbb{Z}^2$ ha indice $2$.
3. Quale superficie è $\mathbb{R}^2/\langle \alpha, \beta^2 \rangle$? La bottiglia di Klein si riveste da sé con due fogli?
:::

::: exercise exr:scc-quaternion {level=3}
$Q_8$ agisca su $S^3$ per moltiplicazione a sinistra, e sia $M = S^3/Q_8$.

1. Trova $\mathrm{vol}(M)$ e $H_1(M)$, e dimostra che le isometrie di $M$ agiscono transitivamente.
2. Dimostra che il gruppo di isometrie di $M$ è isomorfo a $S_3 \times SO(3)$. Puoi usare il fatto che ogni elemento di $O(4)$ è $x \mapsto pxq^{-1}$ oppure $x \mapsto p\bar{x}q^{-1}$ con quaternioni unitari $p$, $q$.
:::

::: exercise exr:scc-noncompact {level=3}
Sia $M$ una superficie piatta connessa completa che non è compatta. Dimostra che $M$ è il piano, un cilindro $\mathbb{R}^2/\langle (x, y) \mapsto (x + c, y) \rangle$ o un nastro di Möbius $\mathbb{R}^2/\langle (x, y) \mapsto (x + c, -y) \rangle$. Dimostra che un punto o una geodetica chiusa di $M$ è un retratto per deformazione di $M$.
:::

::: exercise exr:scc-hw-homology {level=3}
Dimostra che $H_1$ della varietà di Hantzsche-Wendt è $(\mathbb{Z}/4)^2$.
:::

::: exercise exr:scc-opposite {level=3}
Incolla i lati opposti di un poligono regolare con $N$ lati per traslazioni, in una geometria dove vale la condizione del @thm:scc-gluing.

1. Sia $N = 4g$ con $g \ge 2$. Dimostra che tutti i vertici stanno in una sola classe. Trova l'angolo, il raggio della circonferenza circoscritta e il genere.
2. Sia $N = 4g + 2$ con $g \ge 1$. Dimostra che ci sono due classi di vertici. Trova l'angolo e il genere. Che cosa succede per $g = 1$?
:::

::: exercise exr:scc-seifert-weber {level=3}
Numera le facce di un dodecaedro: $0$ è quella superiore, $1, \dots, 5$ sono le sue vicine nel loro ordine, e $f'$ è opposta a $f$. Incolla $f'$ a $f$ con una rotazione di $\frac{3}{10}$. Dimostra che gli spigoli formano sei classi di cinque. Deduci da $\chi = 0$ che c'è una sola classe di vertici.
:::

::: exercise exr:scc-buser {level=4 source=buser1985}
Fai una seconda dimostrazione del Passo 3 del @thm:scc-bieberbach, senza il Passo 1. Supponi che $\Gamma$ abbia elementi con $0 < |A - 1| \le \frac12$, e prendi un $g$ di questo tipo con $|a|$ minimo. Sia $E$ lo spazio dei vettori $x$ con $|(A - 1)x| = |A - 1|\,|x|$. Considera gli $h \in \Gamma$ con $|B - 1|$ piccolo e con $b$ più vicino a $E$ che a $E^\perp$. Prendi un $b \ne 0$ di norma minima, e considera $[g, h]$. Poi confronta la tua dimostrazione con quella geometrica nell'articolo.
:::

::: exercise exr:scc-wolf {level=4 source=wolf2011}
Cerca l'elenco dei gruppi finiti che agiscono liberamente per isometrie su $S^3$, cioè dei gruppi finiti che sono $\pi_1$ di una forma spaziale sferica di dimensione $3$. Verifica per ogni gruppo dell'elenco che agisce effettivamente in questo modo.
:::

::: exercise exr:scc-words {level=2 compute=true}
Calcola tutte le parole ridotte di al massimo $8$ lettere nel gruppo dell'ottagono con numeri esatti. Elenca le dieci lunghezze minori delle geodetiche chiuse, ognuna con il numero minimo di lettere. Come fai a sapere che nessuna lunghezza manca?
:::

::: exercise exr:scc-lean {level=2 lean=true}
Dimostra in Lean il passo del @thm:scc-even per $n = 2$.

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  sorry
```
:::
