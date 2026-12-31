---
title: Riepilogo
source: content/G8-riemannian-geometry/11-symmetric-spaces/summary.md
source_hash: "66421aaf"
translator: agent
reviewed_by: ""
---

- Uno spazio simmetrico ha in ogni punto $p$ un'isometria $s_p$ con derivata $-1$. È completo e omogeneo (@thm:rsym-homogeneous). Le sue trasvezioni $s_{\gamma(t/2)}s_{\gamma(0)}$ realizzano il trasporto parallelo lungo $\gamma$ (@prop:rsym-transvection).
- La forma locale della condizione è $\nabla R = 0$ (@thm:rsym-parallel-curvature). Se $M$ è completo e semplicemente connesso, la forma locale basta (@thm:rsym-global). Lo spazio lenticolare $L(5, 1)$ è solo localmente simmetrico (@ex:rsym-lens).
- Un gruppo di Lie con un'involuzione e un sottogruppo compatto $K$ dà uno spazio simmetrico $G/K$ (@thm:rsym-pair), e ogni spazio simmetrico ha questa forma (@prop:rsym-converse).
- $R(X, Y)Z = -[[X, Y], Z]$ su $\mathfrak{p}$, e le geodetiche da $o$ sono $\exp(tX)o$ (@thm:rsym-curvature). I sistemi tripli di Lie sono gli spazi tangenti delle sottovarietà totalmente geodetiche (@prop:rsym-triple).
- Il tipo compatto ha curvatura $\ge 0$ e un $\pi_1$ finito, mentre il tipo non compatto è una varietà di Hadamard (@thm:rsym-types). La dualità cambia il segno della curvatura (@prop:rsym-dual). Uno spazio simmetrico semplicemente connesso è un prodotto dei tre tipi (@prop:rsym-splitting).
- In $\mathcal{P}_n$ la distanza è $|\log(A^{-1/2}BA^{-1/2})|$, e la geodetica è $A^{1/2}(A^{-1/2}BA^{-1/2})^tA^{1/2}$ (@thm:rsym-spd). La parte con determinante $1$ è $\mathrm{SL}(n, \mathbb{R})/\mathrm{SO}(n)$ (@prop:rsym-spd-one).
- I piatti per $o$ sono sottospazi abeliani di $\mathfrak{p}$ (@lem:rsym-flats). Tutti i piatti massimali sono simili tra loro, e ogni geodetica ne contiene uno (@thm:rsym-maximal-flats). Per $\mathcal{P}_n^1$ questo è il teorema spettrale.
- Ogni sottogruppo compatto di $\mathrm{SL}(n, \mathbb{R})$ è coniugato a un sottogruppo di $\mathrm{SO}(n)$ (@cor:rsym-maximal-compact).
- I punti di una varietà di Hadamard hanno un unico centro di massa $c$, e $d(x, c) \le |\operatorname{grad} f(x)|$ (@prop:rsym-mean).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $s_p$ | la simmetria in $p$ | @sec:rsym-definition |
| $\tau_t$ | la trasvezione di $t$ lungo una geodetica | @sec:rsym-definition |
| $\mathfrak{k}$ | l'algebra di Lie del sottogruppo $K$ di una coppia simmetrica $(G, K)$ | @sec:rsym-pairs |
| $\mathfrak{p}$ | l'autospazio dell'involuzione di una coppia simmetrica relativo all'autovalore $-1$ | @sec:rsym-pairs |
| $X^*$ | il campo di Killing di $X \in \mathfrak{g}$ | @sec:rsym-curvature |
| $\mathfrak{g}^*$ | l'algebra di Lie $\mathfrak{k} \oplus i\mathfrak{p}$ della coppia duale | @sec:rsym-duality |
| $\mathcal{P}_n$, $\mathcal{P}_n^1$ | le matrici definite positive, e quelle con determinante $1$ | @sec:rsym-spd |
| $\mathfrak{a}$ | un sottospazio abeliano massimale di $\mathfrak{p}$ | @sec:rsym-rank |
