---
title: "Coordinate polari e curve polari"
source: content/S24-precalculus/07-polar-curves/index.md
source_hash: "bb629577"
translator: agent
reviewed_by: ""
---

Un disco in vinile gira $33\frac{1}{3}$ volte al minuto e un lato dura 20 minuti. La puntina entra nel solco a 146 mm dal centro e ne esce a 60 mm. Che curva è il solco? Quanto distano due spire vicine? E quanto sarebbe lungo, disteso in linea retta?

La @fig:plr-opening suggerisce un modo di descrivere il solco. I suoi punti non sono facili da dare con $x$ e $y$, ma ciascuno si trova a una certa distanza dal centro in una certa direzione, e la distanza varia in modo regolare quando la direzione gira. Distanza e direzione sono le coordinate polari di un punto. Con queste coordinate il solco ha equazione $r = a\theta$, e molte altre curve hanno equazioni brevi: circonferenze passanti per il centro, cuori, fiori con tre o otto petali e le orbite dei pianeti. Alla fine della @sec:plr-curves risponderemo a tutte e tre le domande sul disco. Le spire distano circa 0.13 mm l'una dall'altra e il solco è lungo circa 431 metri.

::: figure fig:plr-opening {fig=s24-plr-opening width=0.45}
Un solco che gira attorno al centro $O$ avvicinandosi in modo costante, disegnato con sole cinque spire. Il punto $P$ è determinato dalla sua distanza $r$ da $O$ e dall'angolo $\theta$ della semiretta $OP$. Su ogni semiretta uscente da $O$ le spire sono equidistanti.
:::

::: note {for=teachers}
La @sec:plr-coordinates converte con l'argomento di S23. La @sec:plr-negative-radius ammette un raggio negativo e stabilisce la regola che un punto appartiene a una curva quando uno dei suoi nomi soddisfa l'equazione. La @sec:plr-roses conta i petali di una rosa e ne calcola l'area con somme di settori. La @sec:plr-conics colloca il fuoco di una conica nel polo. Gli errori tipici sono segnare un raggio negativo sulla semiretta di angolo $\theta$ e prendere $\theta = \arctan\frac{y}{x}$ in ogni quadrante.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. convertire tra coordinate polari e cartesiane e calcolare la distanza tra due punti dati in coordinate polari;
2. elencare tutti i nomi polari di un punto, compresi i raggi negativi, e stabilire se un punto appartiene a una curva polare;
3. riscrivere equazioni di circonferenze e rette in forma polare e viceversa, e ruotare una curva polare attorno al polo;
4. disegnare spirali, cardioidi, lumache di Pascal e rose da una tabella e dalle loro simmetrie, e contare i petali di una rosa;
5. calcolare l'area di un petalo con somme di settori sottili;
6. scrivere una conica con un fuoco nel polo nella forma $r = \frac{ep}{1 - e\cos\theta}$, riconoscerne il tipo e i vertici e applicarla alle orbite.

## Che cosa ti serve

Da S12 servono la [[distance-formula|formula della distanza]] e l'[[equation-of-circle|equazione della circonferenza]]. Da S19 servono i [[radian|radianti]], la [[unit-circle|circonferenza goniometrica]], il [[trigonometric-function|seno e coseno di un numero reale]], la [[pythagorean-identity|prima relazione fondamentale]], le [[addition-formulas|formule di addizione]], le [[double-angle-formulas|formule di duplicazione]] e il [[law-of-cosines|teorema del coseno]]. Servono inoltre la @prop:uci-point sulle coordinate di un punto a una data distanza e angolo, e la @prop:rad-arc-sector sull'area di un settore. Da S23 servono il [[modulus|modulo]], l'[[argument|argomento]] e la [[polar-form|forma trigonometrica]] di un numero complesso, il criterio di perpendicolarità con il prodotto scalare (@cor:dot-perpendicular) e le somme di coseni del @thm:moivre-cos-sum. Da questo libro servono le [[parametric-curve|curve parametriche]] della @sec:pmc-motion e la cardioide dell'@exr:pmc-cardioid, l'ellisse e l'iperbole (@sec:con-ellipse e @sec:con-hyperbola), e il fuoco, la direttrice e l'eccentricità della @sec:fdx-eccentricity.
