---
title: "Le superfici a curvatura costante e il teorema di Hilbert"
source: content/G3-curves-and-surfaces/12-constant-curvature/index.md
source_hash: "3c44c235"
translator: agent
reviewed_by: ""
---

Il piano, il cilindro e la sfera hanno curvatura gaussiana costante, e un piccolo pezzo di ognuna può scivolare sulla superficie senza allungarsi. In questo capitolo chiediamo quali altre superfici hanno curvatura costante e quanto possono essere grandi. Per $K = 1$ ci sono fusi e rigonfiamenti oltre alla sfera. Per $K = -1$ c'è la pseudosfera, la superficie generata da una trattrice, e la @fig:ccs-opening mostra alcune sue geodetiche. Il teorema di Minding dice che due superfici con la stessa curvatura costante sono localmente isometriche. Quindi ogni piccolo pezzo della pseudosfera è un pezzo di un modello, il piano iperbolico, che scriviamo come il semipiano superiore con la metrica $(du^2 + dv^2)/v^2$.

::: figure fig:ccs-opening {fig=g3-ccs-opening width=1.0}
A sinistra: la pseudosfera, con alcune sue geodetiche. A destra: le stesse geodetiche nel semipiano $v > 1$ del piano iperbolico, dove sono semicirconferenze con centro sull'asse $u$ e rette verticali. L'applicazione tra le due figure conserva lunghezze e angoli.
:::

La seconda metà del capitolo è globale. Il teorema di Liebmann dice che una superficie compatta connessa a curvatura costante è una sfera, e un lemma di Hilbert sui valori estremi delle curvature principali dà una dimostrazione breve. Il teorema di Hilbert dice che nessuna superficie completa nello spazio ha $K = -1$. Quindi il piano iperbolico non è una superficie in $\mathbb{R}^3$, e la pseudosfera deve avere un bordo. La dimostrazione segue le curve asintotiche, che formano una rete di rombi il cui angolo soddisfa l'equazione di sine-Gordon, e confronta due aree. L'ultima sezione racconta che cosa venne dopo Hilbert: il teorema di Efimov per $K \le -\delta < 0$, e il teorema di Nash e Kuiper, che dà immersioni isometriche solo di classe $C^1$.

## Obiettivi

Dopo questo capitolo saprai:

- trovare tutte le superfici di rotazione a curvatura costante $1$, $0$ o $-1$, e calcolare la trattrice e la pseudosfera;
- dimostrare il teorema di Minding con coordinate polari geodetiche, e scrivere isometrie locali esplicite tra superfici con la stessa curvatura costante;
- calcolare la curvatura, le geodetiche e le aree dei triangoli del semipiano iperbolico, e portare la pseudosfera nel semipiano;
- dimostrare il lemma di Hilbert, il teorema di Liebmann e il teorema secondo cui una superficie compatta con $K > 0$ e curvatura media costante è una sfera;
- dimostrare che le curve asintotiche di una superficie con $K = -1$ formano una rete di Chebyshev il cui angolo soddisfa l'equazione di sine-Gordon, e che ogni quadrilatero della rete ha area minore di $2\pi$;
- seguire la dimostrazione del teorema di Hilbert e indicare quali passi sono enunciati senza dimostrazione;
- risolvere l'equazione di sine-Gordon su una griglia, costruire la superficie con $K = -1$ dalla soluzione e verificarne la curvatura al computer.

## Che cosa ti serve

Ti servono le superfici di rotazione e la loro curvatura gaussiana $K = -\varphi''/\varphi$ (@prop:gcv-revolution), la prima forma fondamentale (@def:ffm-first-fundamental-form) e le isometrie locali (@def:ffm-local-isometry, @thm:ffm-isometry-criterion). Dal Capitolo 5 ti servono le curvature principali (@def:gmap-principal-curvatures), i punti ombelicali (@thm:gmap-umbilical) e le curve asintotiche (@def:gmap-asymptotic). Dal Capitolo 7 ti servono i simboli di Christoffel, le equazioni di Codazzi-Mainardi (@thm:egr-codazzi), la formula di Brioschi (@thm:egr-brioschi), le formule per $K$ in coordinate ortogonali e in coordinate isoterme (@thm:egr-orthogonal, @thm:egr-isothermal) e le superfici astratte (@def:egr-abstract-metric). Dal Capitolo 8 ti servono le geodetiche (@def:geo-geodesic), l'applicazione esponenziale (@def:geo-exponential-map) e le coordinate polari geodetiche con l'equazione del @thm:geo-jacobi-polar. I triangoli usano il teorema di Gauss-Bonnet locale (@thm:lgb-angle-sum). Da N1 ti servono il [[hyperbolic-cosine|coseno iperbolico]] e il [[hyperbolic-sine|seno iperbolico]], e da N2 le [[surface-of-revolution|superfici di rotazione]], le [[mixed-partial-derivative|derivate parziali miste]] e l'[[surface-area|area di una superficie]].
