---
title: Riepilogo
source: content/G17-geometric-group-theory/08-property-t/summary.md
source_hash: "7778add4"
translator: agent
reviewed_by: ""
---

- $(S, \varepsilon)$ è una coppia di Kazhdan di $G$ se ogni rappresentazione unitaria con un vettore $(S, \varepsilon)$-invariante ha un vettore fisso $\neq 0$ (@def:kazh-pair). $G$ ha la proprietà (T) se ha una coppia così (@def:kazh-property-t). Il vettore fisso è vicino a quello quasi invariante (@lem:kazh-near).
- Un gruppo con la proprietà (T) è finitamente generato (@thm:kazh-generated) e la sua abelianizzazione è finita (@cor:kazh-abelian). Se è amenabile, è finito (@thm:kazh-amenable).
- Per un gruppo finitamente generato la proprietà (T) significa che ogni azione isometrica affine su uno spazio di Hilbert ha un punto fisso (@thm:kazh-delorme-guichardet). Quindi il gruppo fissa un vertice in ogni albero su cui agisce senza inversioni (@cor:kazh-fa).
- Se il grafo link è connesso e $\lambda_1 > \frac12$, allora $G$ ha la proprietà (T) (@thm:kazh-zuk, @cor:kazh-triangular). Un gruppo infinito con sette generatori è un esempio (@ex:kazh-seven).
- La coppia di $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ e $\mathbb{Z}^2$ ha la proprietà (T) relativa (@thm:kazh-relative). Con la generazione limitata segue che $SL(3, \mathbb{Z})$ ha la proprietà (T) (@thm:kazh-sl3).
- I quozienti finiti di un gruppo con la proprietà (T) formano una famiglia di espansori se il loro ordine tende all'infinito (@thm:kazh-margulis).
- Se $\Delta^2 - \varepsilon\Delta$ è una somma di quadrati in $\mathbb{R}[G]$, allora $G$ ha la proprietà (T) (@prop:kazh-ozawa). Un piccolo errore di una soluzione numerica costa solo una piccola parte di $\varepsilon$ (@prop:kazh-rounding).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{H}^G$ | i vettori di $\mathcal{H}$ fissati da $G$ | @sec:kazh-pairs |
| $\alpha(g)$ | un'isometria affine $x \mapsto \pi(g)x + b(g)$ | @sec:kazh-affine |
| $b(g)$ | il cociclo, l'immagine di $0$ con $\alpha(g)$ | @sec:kazh-affine |
| $L(S)$ | il grafo link dell'insieme $S$ | @sec:kazh-zuk |
| $\lambda_1$ | il più piccolo autovalore positivo di $1 - A$ | @sec:kazh-zuk |
| $\mu_v$ | la misura del vettore $v$ sul toro $\mathbb{T}^2$ | @sec:kazh-sl3 |
| $e(x)$ | il numero $e^{2\pi ix}$ | @sec:kazh-sl3 |
| $\Gamma(G/N)$ | il grafo di Cayley del quoziente $G/N$ | @sec:kazh-expanders |
| $\mathbb{R}[G]$ | l'anello di gruppo di $G$ | @sec:kazh-computer |
| $\Delta$ | l'elemento $\lvert S \rvert - \sum_{s \in S} s$ dell'anello di gruppo | @sec:kazh-computer |
