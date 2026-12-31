---
title: Riepilogo
source: content/T1-elementary-number-theory/08-pell/summary.md
source_hash: "7d0ea268"
translator: agent
reviewed_by: ""
---

- L'equazione di Pell è $x^2 - d y^2 = 1$ con $d$ intero positivo non quadrato (@def:pell-equation). Le sue soluzioni sono i numeri $x + y\sqrt d$ di norma 1 in $\mathbb{Z}[\sqrt d]$, e la composizione di Brahmagupta le moltiplica (@prop:pell-composition).
- Ogni soluzione positiva di $x^2 - d y^2 = \pm 1$ è una convergente di $\sqrt d$, e vale $p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$ (@lem:pell-norm-q). Le soluzioni sono le convergenti $p_{jk-1}/q_{jk-1}$ alle estremità dei periodi (@thm:pell-from-cf), quindi una soluzione esiste sempre (@thm:pell-existence).
- La soluzione fondamentale $\varepsilon = x_1 + y_1\sqrt d$ è quella minima (@def:pell-fundamental). Tutte le soluzioni sono $\pm\varepsilon^n$ (@thm:pell-all-solutions), e vale $u_{n+1} = 2x_1 u_n - u_{n-1}$ (@prop:pell-recurrence).
- Il metodo chakravala compone una terna corrente $a^2 - d b^2 = k$ con $m^2 - d$ e divide per $k^2$ (@prop:pell-chakravala, @alg:pell-chakravala). Raggiunge la soluzione fondamentale in meno passaggi della frazione continua.
- L'equazione negativa $x^2 - d y^2 = -1$ è risolvibile esattamente quando il periodo di $\sqrt d$ ha lunghezza dispari, e in tal caso il quadrato della sua soluzione minima è $\varepsilon$ (@thm:pell-negative). Le soluzioni di $x^2 - d y^2 = N$ si suddividono in un numero finito di classi, ognuna con un rappresentante in una finestra limitata (@prop:pell-general-classes).
- Il problema dei buoi porta a $h^2 - 410286423278424\, t^2 = 1$, la cui soluzione minima dà una risposta di 206545 cifre.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | l'anello dei numeri $x + y \sqrt{d}$ con $x$ e $y$ interi | @sec:pell-composition |
| $N(x + y\sqrt d)$ | la norma $x^2 - d y^2$ di $x + y\sqrt{d}$ | @sec:pell-composition |
| $x_1 + y_1\sqrt d$ | la soluzione fondamentale di $x^2 - d y^2 = 1$, indicata anche con $\varepsilon$ | @sec:pell-all |
