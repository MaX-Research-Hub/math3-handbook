---
title: Riepilogo
source: content/G6-riemann-surfaces/01-riemann-surfaces/summary.md
source_hash: "a7123196"
translator: agent
reviewed_by: ""
---

- Una superficie di Riemann è uno spazio topologico connesso di Hausdorff con base numerabile e un atlante olomorfo massimale. È una superficie liscia orientabile, poiché un'applicazione di transizione olomorfa ha determinante jacobiano $|f'|^2 > 0$ (@def:rsurf-complex-chart, @def:rsurf-holomorphic-atlas, @def:rsurf-riemann-surface, @prop:rsurf-orientable).
- I primi esempi sono gli insiemi aperti di $\mathbb{C}$, la sfera $\mathbb{P}^1$ con le carte $z$ e $1/z$ e i tori $\mathbb{C}/\Lambda$, la cui applicazione quoziente è un rivestimento (@ex:rsurf-sphere, @ex:rsurf-torus).
- L'ordine di una funzione meromorfa in un punto non dipende dalla carta. Una funzione olomorfa su una superficie compatta è costante. Le funzioni meromorfe su $\mathbb{P}^1$ sono le funzioni razionali e i loro ordini hanno somma $0$ (@def:rsurf-meromorphic, @thm:rsurf-compact-constant, @prop:rsurf-sphere-functions).
- Un'applicazione olomorfa si scrive $z \mapsto z^k$ in carte opportune. È quindi aperta, e un'applicazione da una superficie compatta è suriettiva o costante. Le funzioni meromorfe sono le applicazioni olomorfe in $\mathbb{P}^1$ diverse dalla costante $\infty$ (@thm:rsurf-local-normal-form, @thm:rsurf-open-mapping, @prop:rsurf-onto, @prop:rsurf-meromorphic-maps).
- Gli automorfismi di $\mathbb{P}^1$ sono le applicazioni di Möbius e quelli di $\mathbb{C}$ sono le applicazioni $az + b$ (@thm:rsurf-automorphisms).
- Sia $F(x, y) = 0$ una curva piana senza zeri comuni di $F$, $F_x$ e $F_y$. Ogni componente connessa è una superficie di Riemann, con $x$ o $y$ come carta in ogni punto. Una curva proiettiva liscia è compatta, quindi le sue componenti sono superfici di Riemann compatte, e le curve di Fermat e la quartica di Klein sono lisce. Una seconda carta completa $y^2 = x^5 - 1$ con un punto all'infinito (@thm:rsurf-affine-curve, @thm:rsurf-projective-curve, @prop:rsurf-fermat-klein-smooth, @eq:rsurf-second-chart).
- Una superficie di Riemann compatta è omeomorfa a $S^2$ o a $M_g$, e il suo genere $g$ soddisfa $\chi = 2 - 2g$. La sfera ha genere $0$ e ogni toro genere $1$ (@def:rsurf-genus, @eq:rsurf-euler-genus).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{P}^1$ | la sfera di Riemann, $\mathbb{C}$ con il punto $\infty$, con le carte $z$ e $1/z$ | @sec:rsurf-first-examples |
| $H$ | il semipiano superiore $\operatorname{Im} z > 0$ | @sec:rsurf-first-examples |
| $\mathbb{D}$ | il disco unitario $\lvert z \rvert < 1$ | @sec:rsurf-first-examples |
| $\operatorname{ord}_p f$ | l'ordine di una funzione meromorfa $f$ in un punto $p$ | @sec:rsurf-functions |
| $\operatorname{Aut}(X)$ | il gruppo degli automorfismi di una superficie di Riemann $X$ | @sec:rsurf-maps |
| $\mathbb{P}^2$ | il piano proiettivo complesso, le rette per $0$ in $\mathbb{C}^3$, con coordinate omogenee $(x : y : z)$ | @sec:rsurf-projective-curves |
| $g(X)$ | il genere di una superficie di Riemann compatta $X$ | @sec:rsurf-genus |
| $\chi(X)$ | la caratteristica di Eulero di una superficie di Riemann compatta $X$ | @sec:rsurf-genus |
