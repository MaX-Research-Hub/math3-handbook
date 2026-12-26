---
title: Riepilogo
source: content/N3-real-analysis/14-stone-weierstrass/summary.md
source_hash: "1ad6e35b"
translator: agent
reviewed_by: ""
---

- I nuclei di Landau $Q_n = c_n (1 - t^2)^n$ sono polinomi con integrale $1$ la cui massa si concentra in $0$, con $c_n < \sqrt n$ (@lem:sw-landau-kernel). Gli integrali $\int f(x + t) Q_n(t) \, dt$ sono polinomi che tendono a $f$ uniformemente, e questo dimostra di nuovo il teorema di Weierstrass (@thm:sw-weierstrass).
- Un'algebra di funzioni su uno spazio metrico compatto $K$ è un sottospazio lineare di $C(K)$ chiuso per prodotto (@def:sw-subalgebra), e la sua chiusura è di nuovo un'algebra (@prop:sw-closure-algebra). Un'algebra densa separa i punti e non si annulla in alcun punto (@def:sw-separates-points). Le funzioni di un'algebra di questo tipo assumono due valori qualsiasi in due punti qualsiasi (@lem:sw-two-points).
- I polinomi $p_n$ di N1 tendono a $\sqrt t$ uniformemente su $[0, 1]$ e non hanno termine costante (@alg:sw-square-root). Quindi la chiusura di un'algebra contiene $|f|$ per ogni $f$ (@prop:sw-square-root), e con esso $\max(f, g)$ e $\min(f, g)$: è un reticolo di funzioni (@def:sw-lattice).
- Un reticolo che assume due valori qualsiasi in due punti qualsiasi è denso in $C(K)$, per due ragionamenti di compattezza (@thm:sw-lattice).
- Teorema di Stone-Weierstrass: un'algebra di $C(K)$ che separa i punti e non si annulla in alcun punto è densa (@thm:sw-stone-weierstrass). Il teorema richiede uno spazio compatto (@pit:sw-compact).
- Per le funzioni complesse l'algebra deve essere anche chiusa per coniugio (@thm:sw-complex): i polinomi in $z$ sulla circonferenza unitaria non approssimano $\bar z$. I polinomi trigonometrici (@def:sw-trigonometric-polynomial) sono densi nelle funzioni continue di periodo $2\pi$ (@cor:sw-trigonometric).
- Applicazioni: polinomi in più variabili su insiemi compatti di $\mathbb{R}^n$ (@cor:sw-several-variables), somme di prodotti su $K \times L$, la separabilità di $C(K)$ (@cor:sw-separable), i momenti di una funzione continua (@prop:sw-moments) e le somme esponenziali su $[0, \infty]$.
- Esiste una migliore approssimazione uniforme di grado $n$ (@def:sw-best-approximation, @prop:sw-best-exists). Un polinomio è una migliore approssimazione esattamente quando il suo errore equioscilla in $n + 2$ punti (@thm:sw-equioscillation), e segni alterni in $n + 2$ punti danno una stima dal basso dell'errore (@prop:sw-vallee-poussin).
- I polinomi di Chebyshev soddisfano $T_n(\cos\theta) = \cos n\theta$ (@def:sw-chebyshev-polynomial), e $2^{1-n} T_n$ è il polinomio monico di grado $n$ con la norma minima su $[-1, 1]$ (@prop:sw-chebyshev-minimal). L'algoritmo di Remez calcola l'approssimazione migliore mediante scambi del riferimento (@alg:sw-remez).
