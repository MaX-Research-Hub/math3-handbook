---
title: Riepilogo
source: content/N5-complex-analysis/11-entire/summary.md
source_hash: "579bd5f9"
translator: agent
reviewed_by: ""
---

- Un prodotto infinito $\prod (1 + a_n)$ converge quando $\sum |a_n| < \infty$, e un prodotto di funzioni olomorfe con $\sum |a_n(z)|$ localmente uniformemente limitato è olomorfo, con gli zeri dei suoi fattori (@thm:ent-product-convergence, @thm:ent-product-holomorphic).
- Il seno ha il prodotto $\sin \pi z = \pi z \prod_{n \ge 1} (1 - z^2/n^2)$, che segue dalla decomposizione in fratti semplici di $\pi \cot \pi z$ (@prop:ent-cotangent, @thm:ent-sine-product). I prodotti parziali hanno un errore che decresce come $1/N$.
- I fattori elementari $E_p$ soddisfano $|1 - E_p(w)| \le |w|^{p+1}$ per $|w| \le 1$. Con essi ogni successione di punti priva di punti di accumulazione finiti è l'insieme degli zeri di una funzione intera, e ogni funzione intera è $z^m e^{g}$ moltiplicato per un prodotto sui suoi zeri (@prop:ent-elementary-bound, @thm:ent-weierstrass).
- Il teorema di Mittag-Leffler fornisce una funzione meromorfa con poli e parti principali assegnati. Ogni funzione meromorfa su $\mathbb{C}$ è un quoziente di due funzioni intere (@thm:ent-mittag-leffler, @thm:ent-quotient).
- La formula di Jensen dà la media di $\log |f|$ su una circonferenza a partire da $\log |f(0)|$ e dagli zeri interni. Limita il numero degli zeri in termini della crescita di $f$ (@thm:ent-jensen).
- L'ordine di una funzione intera misura la crescita di $M(r)$. L'esponente di convergenza degli zeri è al più l'ordine (@def:ent-order, @prop:ent-zero-count).
- Il teorema di Hadamard afferma che una funzione di ordine finito $\rho$ è $z^m e^{g}$ moltiplicato per un prodotto canonico, con un polinomio $g$ di grado al più $\rho$. Una funzione il cui ordine non è intero ha infiniti zeri (@thm:ent-hadamard, @cor:ent-noninteger-order).
- I prodotti di Blaschke finiti sono le applicazioni olomorfe del disco in sé che si estendono in modo continuo al disco chiuso con $|B| = 1$ sulla circonferenza. Una successione nel disco è l'insieme degli zeri di una funzione olomorfa limitata quando $\sum (1 - |a_n|) < \infty$ (@cor:ent-finite-blaschke, @thm:ent-blaschke-condition).
