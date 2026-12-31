---
title: Campi vettoriali sulle superfici di G3
source: content/G4-manifolds/05-vector-fields-flows/08-vff-link-g3.md
source_hash: "de5d1028"
translator: agent
reviewed_by: ""
---

G3 usa campi vettoriali tangenti a superfici regolari per dimostrare il teorema di Poincaré e Hopf. Questa sezione mostra che si tratta dei campi vettoriali della @sec:vff-fields, e legge gli zeri di G3 con i flussi di questo capitolo.

## Campi tangenti e i loro zeri {#sec:vff-link-g3-zeros link=G3}

Sia $S$ una [[regular-surface|superficie regolare]]. G3 chiama campo vettoriale su $S$ un'applicazione $\mathbf{w} \colon S \to \mathbb{R}^3$ con $\mathbf{w}(\mathbf{p})$ nel [[tangent-plane-surface|piano tangente]] in ogni $\mathbf{p}$, ed è liscio quando le sue componenti in ogni parametrizzazione sono lisce. Per l'identificazione del piano tangente con $T_{\mathbf{p}}S$ nel Capitolo 2, un $\mathbf{w}$ di questo tipo è un campo vettoriale nel senso della @def:vff-vector-field. Le sue componenti nella carta $\mathbf{x}^{-1}$ sono le funzioni $a$ e $b$ con $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$, quindi le due nozioni di liscezza coincidono, come nella @prop:vff-restriction. I campi di G3 sono i campi vettoriali lisci su $S$ come varietà $2$-dimensionale.

G3 definisce l'[[index-of-vector-field|indice]] di uno zero isolato come numero di avvolgimento del campo lungo una piccola circonferenza (@def:ggb-index). Le quattro immagini della @fig:vff-singular-points hanno indici $1$, $1$, $-1$ e $1$: la sorgente, il pozzo e il centro compiono un giro nello stesso senso della circonferenza, e la sella ne compie uno nel senso opposto. Il [[poincare-hopf-theorem|teorema di Poincaré-Hopf]] (@thm:ggb-poincare-hopf) afferma che su una superficie compatta orientata gli indici di un campo con zeri isolati hanno per somma la caratteristica di Eulero.

Il campo di rotazione dell'@ex:vff-sphere-rotation ha due zeri, i poli. Sono tutti e due centri, per l'@eq:vff-stereographic-rotation e il suo analogo per la carta $\varphi_S$, ognuno con indice $1$, e $1 + 1 = 2 = \chi(S^2)$. Il campo $\partial/\partial u + \alpha \, \partial/\partial v$ sul toro non ha zeri, e $\chi(T^2) = 0$. Il gradiente della funzione altezza sul toro in piedi ha quattro zeri: una sorgente in basso, un pozzo in alto e due selle, con somma $1 + 1 - 1 - 1 = 0$.

Il [[hairy-ball-theorem|teorema della palla pelosa]] (@thm:ggb-hairy-ball) ne segue: ogni campo su $S^2$ ha uno zero. Le sfere di dimensione dispari della @prop:vff-odd-spheres mostrano che la dimensione conta. Il Capitolo 10 dimostra il teorema per ogni sfera di dimensione pari, usando il grado dell'applicazione antipodale invece della curvatura.
