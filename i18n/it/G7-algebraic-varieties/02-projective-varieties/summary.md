---
title: Riepilogo
source: content/G7-algebraic-varieties/02-projective-varieties/summary.md
source_hash: "b5682373"
translator: agent
reviewed_by: ""
---

- I punti di $\mathbb{P}^n$ sono le rette per $0$ in $k^{n + 1}$ (@def:pvar-space). Gli $n + 1$ pezzi affini standard $x_i \ne 0$ ricoprono $\mathbb{P}^n$, e ognuno è una copia di $\mathbb{A}^n$ con la sua topologia (@prop:pvar-pieces). Un'ellisse, una parabola e un'iperbole sono tre viste di un'unica conica (@prop:pvar-three-views).
- Gli sottospazi lineari di dimensioni $r$ e $s$ con $r + s \ge n$ si incontrano sempre (@prop:pvar-linear).
- Una varietà proiettiva è l'insieme degli zeri comuni di alcune forme, e il suo ideale è omogeneo. Gli enunciati sulle varietà proiettive seguono dagli enunciati sui coni affini (@prop:pvar-cone).
- Le forme non hanno uno zero comune in $\mathbb{P}^n$ esattamente quando il loro ideale contiene tutte le forme di un certo grado. Altrimenti $I(V(J)) = \operatorname{rad}(J)$ (@thm:pvar-nullstellensatz).
- Una retta incontra un'ipersuperficie di grado $d$ che non la contiene in almeno un punto e al più $d$ punti (@prop:pvar-line-hypersurface).
- L'ideale della chiusura proiettiva di $X$ è generato dalle omogeneizzazioni di tutti gli elementi di $I(X)$ (@thm:pvar-closure). Quelle di un insieme di generatori potrebbero non bastare (@ex:pvar-extra-line).
- Se $\operatorname{char} k \ne 2$, due quadriche sono proiettivamente equivalenti esattamente quando hanno lo stesso rango (@thm:pvar-quadrics).
- La cubica sghemba è l'insieme degli zeri di tre quadriche, che ne generano l'ideale (@prop:pvar-twisted-cubic). Due qualsiasi di esse si incontrano nella cubica e in una retta (@prop:pvar-two-quadrics).
- Un'unica applicazione proiettiva porta $n + 2$ punti in posizione lineare generale in altri $n + 2$ punti (@prop:pvar-frames). Una conica passa per cinque punti, se non ce ne sono quattro su una retta (@prop:pvar-five-points).
- $\mathbb{P}^n(\mathbb{F}_q)$ ha $1 + q + \dots + q^n$ punti (@prop:pvar-count-space). Una conica di rango $3$ ha $q + 1$ punti quando $q$ è dispari (@prop:pvar-count-conic).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{P}^n$ | lo spazio proiettivo $n$-dimensionale su $k$; $\mathbb{P}^n(K)$ è lo stesso su un campo $K$ | @sec:pvar-space |
| $[a_0 : \dots : a_n]$ | il punto con queste coordinate omogenee | @sec:pvar-space |
| $U_i$ | il pezzo affine standard $x_i \ne 0$, con l'applicazione $\varphi_i$ in $\mathbb{A}^n$ | @sec:pvar-space |
| $H_\infty$ | l'iperpiano all'infinito $x_0 = 0$ | @sec:pvar-space |
| $\mathbb{P}(W)$ | il sottospazio lineare dei punti in $W \subseteq k^{n + 1}$ | @sec:pvar-space |
| $S_d$ | lo spazio delle forme di grado $d$ in $S = k[x_0, \dots, x_n]$ | @sec:pvar-varieties |
| $V_{\mathrm{aff}}(J)$ | l'insieme degli zeri di $J$ in $\mathbb{A}^{n + 1}$; $V(J)$ è quello in $\mathbb{P}^n$ | @sec:pvar-varieties |
| $C(X)$ | il cono affine su $X$ | @sec:pvar-varieties |
| $f^{\mathrm{h}}$ | l'omogeneizzazione di $f$ | @sec:pvar-closure |
| $\overline{X}$ | la chiusura proiettiva di $X$ | @sec:pvar-closure |
