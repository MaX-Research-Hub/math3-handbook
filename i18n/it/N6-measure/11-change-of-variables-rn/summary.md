---
title: Riepilogo
source: content/N6-measure/11-change-of-variables-rn/summary.md
source_hash: "bd60afbb"
translator: agent
reviewed_by: ""
---

- Un'applicazione lineare $T$ di $\mathbb{R}^n$ trasforma insiemi misurabili in insiemi misurabili, e $m(T(E)) = |\det T| \, m(E)$ (@thm:cvar-linear). La dimostrazione scompone $T$ in applicazioni elementari. Le rotazioni conservano la misura di Lebesgue (@prop:cvar-rotation).
- Per un'applicazione $\varphi$ di classe $C^1$, l'immagine di un piccolo cubo $Q(x, s)$ ha misura al più $(|\det D\varphi(x)| + \varepsilon) s^n$ (@prop:cvar-cube-image).
- Le applicazioni di Lipschitz trasformano insiemi di misura nulla in insiemi di misura nulla (@thm:cvar-lipschitz-null). Quindi le applicazioni di classe $C^1$ trasformano insiemi di misura nulla e insiemi misurabili in insiemi dello stesso tipo (@cor:cvar-c1-measurable), e i valori critici di un'applicazione di classe $C^1$ di $\mathbb{R}^n$ in $\mathbb{R}^n$ formano un insieme di misura nulla (@thm:cvar-sard).
- Per un diffeomorfismo $\varphi : U \to V$ di classe $C^1$, $m(\varphi(E)) = \int_E |\det D\varphi| \, dm$, e $\int_V f \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm$ per ogni $f \ge 0$ e ogni $f$ integrabile (@thm:cvar-change-of-variables). La dimostrazione deriva la misura $E \mapsto m(\varphi(E))$ con cubi piccoli e usa l'applicazione inversa per la disuguaglianza opposta.
- La misura superficiale sulla sfera è $\sigma(A) = n \, m(C_A)$ (@def:cvar-surface-measure). Ogni funzione di Borel $f \ge 0$ soddisfa $\int f \, dm = \int_0^\infty \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \, r^{n-1} \, dr$, e $\sigma$ è invariante per rotazioni (@thm:cvar-polar).
- Una funzione radiale $f(x) = f_0(|x|)$ ha $\int f \, dm = n \omega_n \int_0^\infty f_0(r) r^{n-1} \, dr$ (@def:cvar-radial). Quindi $|x|^{-a}$ è integrabile vicino a $0$ esattamente quando $a < n$, e vicino all'infinito esattamente quando $a > n$ (@prop:cvar-power-integrable).
- L'integrale gaussiano è $\int e^{-|x|^2} \, dm = \pi^{n/2}$ (@prop:cvar-gaussian). Con la formula radiale dà l'area $\sigma(S^{n-1}) = n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$ della sfera e il volume $\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$ della palla (@prop:cvar-sphere-area, @alg:cvar-ball-volume). L'area è massima per $n = 7$. La lunghezza di un vettore gaussiano standard in $\mathbb{R}^n$ dista quasi sempre meno di $2$ da $\sqrt n$.
- Se $X$ ha densità $f$, allora $\varphi(X)$ ha densità $f(\varphi^{-1}(y)) \, |\det D\varphi^{-1}(y)|$ (@prop:cvar-density). Il metodo di Box-Muller trasforma due valori uniformi e indipendenti in due valori normali standard indipendenti (@prop:cvar-box-muller).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\det D\varphi(x)$ | il determinante jacobiano di $\varphi$ in $x$ | @sec:cvar-cubes |
| $Q(x, s)$ | il cubo chiuso con centro $x$ e lato $s$ | @sec:cvar-cubes |
| $\lVert A \rVert$ | la norma operatore di una matrice $A$ | @sec:cvar-cubes |
| $S^{n-1}$ | la sfera unitaria di $\mathbb{R}^n$ | @sec:cvar-polar |
| $\omega_n$ | il volume della palla unitaria di $\mathbb{R}^n$ | @sec:cvar-polar |
| $C_A$ | il cono dei punti $r\xi$ con $0 < r < 1$ e $\xi \in A$ | @sec:cvar-polar |
| $\sigma$ | la misura superficiale su $S^{n-1}$ | @sec:cvar-polar |
