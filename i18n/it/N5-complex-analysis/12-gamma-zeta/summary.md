---
title: Riepilogo
source: content/N5-complex-analysis/12-gamma-zeta/summary.md
source_hash: "873a188e"
translator: agent
reviewed_by: ""
---

- Un elemento di funzione è una funzione olomorfa su un disco. Un prolungamento lungo un cammino è una catena di elementi su dischi che ricoprono il cammino, e il suo elemento finale non dipende dalla catena (@def:gz-function-element, @def:gz-continuation-path, @thm:gz-uniqueness).
- I prolungamenti lungo cammini omotopi con estremi fissi coincidono. Su una regione semplicemente connessa, un elemento che si prolunga lungo ogni cammino si estende alla regione intera (@thm:gz-monodromy). Lungo cammini attorno a $0$, $\log z$ e $\sqrt z$ cambiano valore.
- Una serie può avere la sua circonferenza di convergenza come bordo naturale, come $\sum z^{2^n}$ (@def:gz-natural-boundary, @prop:gz-lacunary). Il teorema delle lacune di Hadamard ne fornisce molti altri (@thm:gz-gap).
- L'integrale di Eulero definisce $\Gamma$ per $\operatorname{Re} z > 0$, e $\Gamma(z + 1) = z \Gamma(z)$ la prolunga a $\mathbb{C}$ privato degli interi $n \le 0$, nei quali ha poli semplici con residui $\frac{(-1)^n}{n!}$ (@thm:gz-gamma-continuation, @prop:gz-gamma-residues).
- Il limite di Gauss e il prodotto di Weierstrass mostrano che $\frac1\Gamma$ è intera, quindi $\Gamma$ non ha zeri (@thm:gz-gamma-product, @cor:gz-gamma-no-zeros). Seguono la formula di riflessione $\Gamma(z) \Gamma(1 - z) = \frac{\pi}{\sin \pi z}$ e la formula di duplicazione (@thm:gz-reflection, @thm:gz-duplication). La funzione beta è $\frac{\Gamma(a) \Gamma(b)}{\Gamma(a + b)}$ (@def:gz-beta, @prop:gz-beta-gamma).
- La funzione zeta $\sum n^{-s}$ è olomorfa per $\operatorname{Re} s > 1$ e coincide con il prodotto di Eulero sui primi, quindi qui non ha zeri (@def:gz-zeta, @thm:gz-euler-product). Si prolunga a $\operatorname{Re} s > 0$ con un polo semplice in $1$ di residuo $1$ (@thm:gz-zeta-continuation).
- La funzione theta soddisfa $\theta(\frac1t) = \sqrt t \, \theta(t)$ (@def:gz-theta, @prop:gz-theta). Con l'integrale di Riemann si ottengono l'equazione funzionale $\Lambda(s) = \Lambda(1 - s)$ per $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$, e il prolungamento di $\zeta$ a $\mathbb{C} \setminus \{1\}$ (@thm:gz-functional-equation).
- La funzione $\zeta$ ha gli zeri banali $-2, -4, -6, \dots$, e $\zeta(-n) = (-1)^n \frac{B_{n + 1}}{n + 1}$ (@prop:gz-zeta-bernoulli). I suoi altri zeri stanno nella striscia $0 \le \operatorname{Re} s \le 1$, simmetrici rispetto alla retta $\operatorname{Re} s = \frac12$.
- Si ha $\zeta(1 + it) \ne 0$ per $t \ne 0$ reale, per la disuguaglianza $3 + 4 \cos \phi + \cos 2\phi \ge 0$ (@thm:gz-no-zeros-line). È la base analitica del teorema dei numeri primi $\pi(x) \sim \frac{x}{\ln x}$ (@thm:gz-prime-number). L'ipotesi di Riemann afferma che tutti gli zeri nella striscia stanno sulla retta $\operatorname{Re} s = \frac12$.
- La serie di Lanczos con la formula di riflessione calcola $\Gamma$, e i pesi di Borwein calcolano $\zeta$. I cambi di segno della funzione di Hardy trovano gli zeri $14.1347$, $21.0220$ e $25.0109$ sulla retta critica (@alg:gz-lanczos, @alg:gz-zeta).
