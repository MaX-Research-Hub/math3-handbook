---
title: Riepilogo
source: content/N7-functional-analysis/09-compact-fredholm/summary.md
source_hash: "c85556a8"
translator: agent
reviewed_by: ""
---

- Un'equazione integrale con nucleo di rango finito è un sistema lineare (@alg:fred-degenerate). Ha una e una sola soluzione, a meno che non sia $\det(I - \lambda B) = 0$ (@sec:fred-examples).
- Gli operatori di rango finito sono compatti (@def:fred-finite-rank). Gli operatori compatti formano un ideale bilatero chiuso (@prop:fred-ideal) e mandano successioni debolmente convergenti in successioni convergenti in norma (@prop:fred-weak-to-norm). $V$, $K$ e $A$ sono compatti, mentre $S$ e $M$ non lo sono. Su uno spazio di Hilbert ogni operatore compatto è limite di operatori di rango finito (@prop:fred-finite-rank-limit).
- $T$ è compatto esattamente quando $T'$ è compatto (@thm:fred-schauder).
- Per $T$ compatto e $z \ne 0$, $z - T$ ha nucleo di dimensione finita e immagine chiusa (@thm:fred-riesz), e le catene dei nuclei e delle immagini delle sue potenze si fermano (@prop:fred-chains).
- $z - T$ è iniettivo esattamente quando è suriettivo, e $\dim \ker(z - T) = \dim \ker(z - T')$ (@thm:fred-alternative). L'equazione $(z - T) x = y$ ha soluzione esattamente quando $f(y) = 0$ per ogni $f$ con $T' f = z f$ (@prop:fred-solvability). Il metodo di Nyström risolve le equazioni numericamente (@alg:fred-nystrom).
- Lo spettro di un operatore compatto è numerabile, i suoi punti non nulli sono autovalori con autospazi di dimensione finita, e $0$ è il suo unico possibile punto di accumulazione (@thm:fred-spectrum). $\sigma(A) = \{0, \frac13\}$ (@prop:fred-kernel-xy), $\sigma(V) = \{0\}$ e gli autovalori di $K$ sono $1/(n^2 \pi^2)$.
- Un operatore di Fredholm ha nucleo e cokernel di dimensione finita (@def:fred-operator), e il suo indice è la loro differenza (@def:fred-index). $\operatorname{ind} S = -1$ (@prop:fred-shift-index). L'indice di un prodotto è la somma (@prop:fred-index-product). Piccole perturbazioni e perturbazioni compatte conservano l'indice (@prop:fred-open, @thm:fred-index-stable).
- Un'applicazione continua di un insieme convesso compatto in sé ha un punto fisso (@thm:fred-schauder-fixed-point). Da qui vengono il teorema di Peano (@cor:fred-peano) e le soluzioni di equazioni integrali non lineari (@cor:fred-nonlinear).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{coker} F$ | il cokernel $Y / \operatorname{ran} F$ di $F \in B(X, Y)$ | @sec:fred-index |
| $\operatorname{ind} F$ | l'indice di un operatore di Fredholm $F$ | @sec:fred-index |
