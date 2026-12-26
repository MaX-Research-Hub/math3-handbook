---
title: Riepilogo
source: content/G1-topology/12-function-spaces/summary.md
source_hash: "0a2d3650"
translator: agent
reviewed_by: ""
---

- La topologia della convergenza puntuale su $Y^X$ è la topologia prodotto, e una rete converge esattamente quando converge in ogni punto (@def:fsp-pointwise, @prop:fsp-pointwise-product). I limiti puntuali di applicazioni continue possono non essere continui, e $C([0, 1], \mathbb{R})$ è denso in $\mathbb{R}^{[0, 1]}$.
- Per un codominio metrico, la metrica uniforme confronta le applicazioni su tutto $X$, la topologia della convergenza compatta su ogni insieme compatto (@def:fsp-compact-convergence). La topologia puntuale è la più grossolana delle tre e quella uniforme la più fine (@prop:fsp-comparison).
- La topologia compatto-aperta su $C(X, Y)$ ha gli insiemi $V(K, U)$ come sottobase (@def:fsp-compact-open). Per un codominio metrico coincide con la topologia della convergenza compatta (@thm:fsp-compact-open-metric) ed è di Hausdorff quando lo è $Y$ (@prop:fsp-hausdorff).
- Per un $X$ di Hausdorff localmente compatto, la valutazione $C(X, Y) \times X \to Y$ è continua (@def:fsp-evaluation, @thm:fsp-evaluation). Un'applicazione continua $f$ di due variabili dà un'applicazione continua $\hat{f}$ in uno spazio di applicazioni, e il viceversa vale quando il secondo fattore è di Hausdorff localmente compatto (@thm:fsp-exponential-law).
- Un'omotopia deforma un'applicazione in un'altra (@def:fsp-homotopy). Per un $X$ di Hausdorff localmente compatto, due applicazioni sono omotopiche esattamente quando un cammino in $C(X, Y)$ le collega (@prop:fsp-homotopy-paths).
- Su una famiglia equicontinua la topologia puntuale e quella compatto-aperta coincidono (@lem:fsp-equicontinuous-topologies). Per un $X$ di Hausdorff localmente compatto, una famiglia in $C(X, \mathbb{R}^n)$ ha chiusura compatta esattamente quando è equicontinua e puntualmente limitata (@thm:fsp-ascoli).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C(X, Y)$ | lo spazio delle applicazioni continue da $X$ a $Y$, con la topologia compatto-aperta | @sec:fsp-compact-open |
| $V(K, U)$ | l'insieme delle applicazioni continue $f$ con $f(K)$ in $U$, un insieme della sottobase della topologia compatto-aperta | @sec:fsp-compact-open |
| $B_K(f, \varepsilon)$ | le applicazioni $g$ con estremo superiore su $K$ di $d(f, g)$ minore di $\varepsilon$, un insieme della base della topologia della convergenza compatta | @sec:fsp-uniform |
| $\operatorname{ev}$ | l'applicazione di valutazione, $\operatorname{ev}(f, x) = f(x)$ | @sec:fsp-evaluation |
| $\hat{f}$ | l'applicazione della legge esponenziale che manda $x$ nell'applicazione $y \mapsto f(x, y)$ | @sec:fsp-evaluation |
