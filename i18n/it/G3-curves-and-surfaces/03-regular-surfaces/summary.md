---
title: Riepilogo
source: content/G3-curves-and-surfaces/03-regular-surfaces/summary.md
source_hash: "603a7820"
translator: agent
reviewed_by: ""
---

- Una superficie regolare è un insieme $S \subseteq \mathbb{R}^3$ in cui ogni punto ha una carta (@def:rsf-regular-surface). Una carta è un'applicazione liscia di un insieme aperto del piano che è un omeomorfismo su un pezzo aperto di $S$ e ha differenziale iniettivo. La sfera ha sei carte a grafico, una carta in latitudine e longitudine, e due carte stereografiche (@prop:rsf-stereographic).
- Il grafico di una funzione liscia e un insieme di livello $F^{-1}(c)$ di un valore regolare $c$ sono superfici regolari (@thm:rsf-graph, @thm:rsf-level-set). Ogni superficie regolare è localmente un grafico su un piano di coordinate (@prop:rsf-local-graph), e il cono non è regolare nel suo vertice (@prop:rsf-cone).
- Un cambio di parametri tra due carte è un diffeomorfismo (@thm:rsf-change-of-parameters). Così le funzioni lisce e le applicazioni lisce su superfici si possono controllare in una carta attorno a ogni punto (@def:rsf-smooth-function, @def:rsf-smooth-map).
- Il piano tangente $T_{\mathbf{p}}S$ è l'insieme delle velocità delle curve su $S$ per $\mathbf{p}$. È l'immagine di $d\mathbf{x}$, generato da $\mathbf{x}_u$ e $\mathbf{x}_v$, e per un insieme di livello è $\nabla F(\mathbf{p})^\perp$ (@thm:rsf-tangent-plane, @cor:rsf-level-tangent). Un'applicazione liscia ha un differenziale lineare tra piani tangenti, ed è un diffeomorfismo locale dove il differenziale è invertibile (@prop:rsf-differential, @thm:rsf-inverse-function).
- Una superficie è orientabile quando ha un campo di normali unitarie continuo. Questo vale esattamente quando ha un atlante i cui cambi di parametri hanno determinante jacobiano positivo (@thm:rsf-orientable-atlas). Gli insiemi di livello di valori regolari sono orientabili (@prop:rsf-level-orientable), e la banda di Möbius non lo è.
- Le superfici di rotazione sono regolari (@prop:rsf-revolution). Una superficie rigata $\boldsymbol{\alpha}(t) + v\,\mathbf{w}(t)$ è regolare dove $\boldsymbol{\alpha}' \times \mathbf{w} + v\,\mathbf{w}' \times \mathbf{w} \ne \mathbf{0}$, e l'iperboloide a una falda è doppiamente rigato (@prop:rsf-hyperboloid-ruled). Il tubo di raggio $r$ attorno a una curva è regolare dove $r\kappa\cos\theta \ne 1$ (@eq:rsf-tube-normal).
- Al computer le normali si ottengono dai prodotti vettoriali di differenze centrali, un test su una griglia trova il valore minimo dell'elemento di area, e una maglia triangolare approssima l'area con un errore dell'ordine di $1/n^2$ (@alg:rsf-surface, @alg:rsf-mesh). Questi test non dimostrano la regolarità né che una carta sia iniettiva, come mostra la superficie di Enneper.
