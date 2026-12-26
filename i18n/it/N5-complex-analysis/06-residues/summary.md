---
title: Riepilogo
source: content/N5-complex-analysis/06-residues/summary.md
source_hash: "f3849c81"
translator: agent
reviewed_by: ""
---

- Il residuo di $f$ in una singolarità isolata $a$ è il coefficiente $c_{-1}$ della sua serie di Laurent, e $\oint_{C(a, r)} f \, dz = 2\pi i \operatorname{Res}(f, a)$ (@def:res-residue).
- In un polo semplice il residuo è $\lim (z - a) f(z)$, e per $f = \frac{g}{h}$ con uno zero semplice di $h$ è $\frac{g(a)}{h'(a)}$ (@prop:res-simple-pole). In un polo di ordine $m$ si ottiene da $m - 1$ derivate di $(z - a)^m f$ (@prop:res-higher-pole), oppure da una breve serie.
- Il teorema dei residui (@thm:res-residue-theorem): $\oint_\Gamma f \, dz = 2\pi i \sum n(\Gamma, a) \operatorname{Res}(f, a)$. Con il residuo in $\infty$ (@def:res-residue-infinity), i residui di una funzione razionale hanno somma $0$ (@thm:res-sphere-sum).
- Gli integrali di $R(\cos \theta, \sin \theta)$ su un periodo diventano integrali lungo la circonferenza unitaria (@prop:res-trigonometric).
- Per una funzione razionale con $\deg Q \ge \deg P + 2$, l'integrale sulla retta è $2\pi i$ volte la somma dei residui nel semipiano superiore, poiché l'integrale sull'arco tende a $0$ (@prop:res-arc-estimate, @prop:res-rational).
- Il lemma di Jordan (@thm:res-jordan-lemma) maggiora l'integrale sull'arco di $f(z) e^{iaz}$ con $\frac{\pi}{a} M(R)$ e fornisce gli integrali di Fourier di funzioni razionali.
- Un polo sulla retta viene evitato con una piccola semicirconferenza, che dà $-\pi i$ volte il suo residuo quando viene percorsa in senso orario (@lem:res-small-arc). Questo dimostra che $\int_0^\infty \frac{\sin x}{x} \, dx = \frac{\pi}{2}$ (@prop:res-dirichlet-integral) e definisce i valori principali (@def:res-principal-value).
- Un rettangolo sposta l'integrale gaussiano su una retta parallela e fornisce la sua trasformata di Fourier (@prop:res-gaussian-fourier).
- La curva a buco di serratura attorno a un taglio dà $\int_0^\infty \frac{x^{a-1}}{1 + x} \, dx = \frac{\pi}{\sin \pi a}$ (@prop:res-keyhole).
- La funzione $\pi \cot \pi z$ ha residuo $1$ in ogni intero ed è limitata sui quadrati $C_N$, quindi $\sum f(n)$ è meno la somma dei residui di $\pi f(z) \cot \pi z$ nei poli di $f$ (@thm:res-series-sum). Questo dà $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ (@prop:res-basel).
- Un settore di angolo $\frac{\pi}{4}$ dà gli integrali di Fresnel $\sqrt{\pi/8}$ (@prop:res-fresnel).
- Un residuo si può calcolare numericamente con il metodo dei trapezi su una circonferenza piccola, e gli integrali reali si possono verificare con una quadratura (@alg:res-numeric).
