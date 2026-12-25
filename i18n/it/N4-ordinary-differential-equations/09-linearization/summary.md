---
title: Riepilogo
source: content/N4-ordinary-differential-equations/09-linearization/summary.md
source_hash: "5895109e"
translator: agent
reviewed_by: ""
---

- Un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ è uno zero di $\mathbf{f}$ (@eq:lzn-system). Il pendolo, il sistema predatore-preda, le specie in competizione e il modello SIR (@eq:lzn-sir) hanno equilibri isolati oppure, per il modello SIR, un intero segmento di equilibri. Il modello SIR ha la soglia $\rho = \gamma/\beta$: gli infetti crescono esattamente quando $S > \rho$ (@ex:lzn-sir).
- La linearizzazione in $\mathbf{p}$ è $\mathbf{y}' = A\mathbf{y}$ con matrice jacobiana $A = D\mathbf{f}(\mathbf{p})$ (@def:lzn-linearization). La derivata dell'applicazione al tempo $t$ in $\mathbf{p}$ è $e^{tA}$ (@prop:lzn-flow-derivative), ma questo di per sé non dice nulla sul comportamento per $t \to \infty$.
- Per ogni $\varepsilon > 0$ esiste un prodotto interno nel quale $(A\mathbf{y}, \mathbf{y})_* \le (\alpha + \varepsilon)|\mathbf{y}|_*^2$, dove $\alpha$ è la massima parte reale di un autovalore (@lem:lzn-adapted). La norma euclidea può crescere lungo soluzioni che tendono a $\mathbf{0}$ (@fig:lzn-adapted-norm).
- Se tutti gli autovalori di $A$ hanno parte reale negativa, allora $\mathbf{p}$ attrae le soluzioni vicine con ogni tasso $\mu < -\alpha$ (@thm:lzn-attracting). Se tutti hanno parte reale positiva, le soluzioni vicine si allontanano (@prop:lzn-repelling).
- Un equilibrio è iperbolico se nessun autovalore ha parte reale $0$ (@def:lzn-hyperbolic), e allora $\mathbb{R}^n = E^s \oplus E^u$. Intorno a un equilibrio iperbolico il flusso è topologicamente coniugato (@def:lzn-conjugate) alla sua linearizzazione (@thm:lzn-hartman-grobman). In dimensione uno la coniugazione si costruisce a partire dal tempo necessario per raggiungere un punto (@prop:lzn-one-dimension). Una coniugazione conserva le orbite e il verso del tempo, ma non distingue un nodo da un fuoco, né i tassi.
- L'insieme stabile di un equilibrio iperbolico è una varietà liscia: vicino a $\mathbf{p}$ è il grafico di un'applicazione da $E^s$ a $E^u$ tangente a $E^s$ (@def:lzn-stable-set, @thm:lzn-stable-manifold). Per una sella piana con una parte non lineare di costante di Lipschitz piccola, una contrazione sulle funzioni limitate dà il grafico (@prop:lzn-planar-saddle). Le immagini di $E^s$ all'indietro nel tempo vi convergono (@fig:lzn-graph-transform).
- I rami delle varietà di una sella piana si calcolano integrando da un punto vicino alla sella lungo un autovettore, in avanti per quella instabile e all'indietro per quella stabile (@alg:lzn-unstable-manifold). Nell'equazione di Duffing smorzata la varietà stabile separa i bacini dei due pozzi (@fig:lzn-stable-manifold).
- In un centro decidono i termini di ordine superiore: $x' = -y + \varepsilon x r^2$, $y' = x + \varepsilon y r^2$ attrae, respinge o ha orbite chiuse secondo il segno di $\varepsilon$ (@prop:lzn-center-fails).
- Gli equilibri iperbolici persistono sotto piccole variazioni di un parametro. Nella biforcazione sella-nodo un nodo e una sella si incontrano e scompaiono (@eq:lzn-saddle-node). Nella biforcazione di Hopf una coppia di autovalori complessi attraversa l'asse immaginario e nasce un'orbita periodica di raggio circa $\sqrt\mu$ (@thm:lzn-hopf, @fig:lzn-hopf).
