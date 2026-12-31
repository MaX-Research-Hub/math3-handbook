---
title: Riepilogo
source: content/G13-schemes/07-proj/summary.md
source_hash: "5e35fb14"
translator: agent
reviewed_by: ""
---

- I punti di $\operatorname{Proj} S_\bullet$ sono i primi omogenei che non contengono $S_+$. Per $f$ omogeneo di grado positivo $D_+(f)$ è affine con l'anello $S_{(f)}$ delle frazioni di grado $0$ (@thm:prj-proj).
- Proj è sempre separato su $S_0$, ma non sempre quasicompatto (@prop:prj-separated). Per un anello polinomiale in grado $1$ è $\mathbb{P}^n_A$ (@prop:prj-projective-space).
- I multipli di un grado $d$ danno lo stesso Proj (@prop:prj-veronese). $\mathbb{P}(1, 1, 2)$ è un cono in $\mathbb{P}^3$ (@prop:prj-weighted).
- Se $S_\bullet$ è generato da un numero finito di elementi di grado $1$, i sottoschemi chiusi corrispondono agli ideali omogenei saturati (@thm:prj-saturation).
- Gli omomorfismi di anelli graduati danno morfismi tra aperti (@prop:prj-maps), e Proj commuta con il cambio di base (@prop:prj-base-change).
- $\mathbb{P}^n_S \to S$ è proprio (@thm:prj-space-proper). L'immagine di $V_+(I)$ è l'insieme degli zeri di $I^{\mathrm{sat}} \cap A$, e di determinati minori (@thm:prj-elimination).
- Un morfismo proiettivo è un'immersione chiusa in $\mathbb{P}^n_S$ seguita dalla proiezione (@def:prj-projective). I morfismi proiettivi sono propri (@thm:prj-projective-proper). I cambi di base e le composizioni di morfismi proiettivi sono proiettivi, grazie all'embedding di Segre (@prop:prj-segre).
- Lo scoppiamento rispetto a $I$ è $\operatorname{Proj} A[It]$, con i pezzi $\operatorname{Spec} A[I/f]$, su cui $I$ è generato da $f$ (@prop:prj-blow-up-pieces). In un punto di una varietà è lo scoppiamento di G7 (@prop:prj-blow-up-g7).
- Essere quasi-proiettivo e proprio insieme significa essere proiettivo (@prop:prj-quasi-proper). Ogni schema separato di tipo finito su una base noetheriana ha sopra di sé uno schema quasi-proiettivo, isomorfo su un aperto denso (@thm:prj-chow). Uno schema proprio può non essere proiettivo (@ex:prj-hironaka).
- L'eliminazione calcola le saturazioni, e queste decidono se due ideali definiscono lo stesso sottoschema (@alg:prj-saturate).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S_\bullet$ | un anello graduato con parti $S_n$, $n \ge 0$ | @sec:prj-proj |
| $S_+$ | l'ideale irrilevante, la somma degli $S_n$ con $n \ge 1$ | @sec:prj-proj |
| $\operatorname{Proj} S_\bullet$ | lo schema dei primi omogenei che non contengono $S_+$ | @sec:prj-proj |
| $D_+(f)$, $V_+(I)$ | i punti $\mathfrak{p}$ con $f \notin \mathfrak{p}$, con $I \subseteq \mathfrak{p}$ | @sec:prj-proj |
| $S_{(f)}$ | la parte di grado $0$ di $S_f$ | @sec:prj-proj |
| $\mathbb{P}_A(a_0, \dots, a_n)$ | lo spazio proiettivo pesato | @sec:prj-examples |
| $S_\bullet^{(d)}$ | l'anello graduato con $S_{nd}$ in grado $n$ | @sec:prj-examples |
| $I^{\mathrm{sat}}$ | la saturazione di $I$ | @sec:prj-examples |
| $\operatorname{Bl}_Z X$ | lo scoppiamento di $X$ in $Z$ | @sec:prj-blow-up |
| $A[I/f]$ | il sottoanello di $A_f$ generato da $A$ e dagli $a/f$ con $a \in I$ | @sec:prj-blow-up |
| $(I : x_i^\infty)$ | gli $F$ con $x_i^NF \in I$ per qualche $N$ | @sec:prj-computing |
