---
title: Riepilogo
source: content/N6-measure/07-fubini-tonelli/summary.md
source_hash: "7894f6b6"
translator: agent
reviewed_by: ""
---

- I rettangoli misurabili $A \times B$ generano la σ-algebra prodotto $\mathcal{A} \otimes \mathcal{B}$ (@def:fub-product-sigma). Gli insiemi di Borel del piano sono $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$ (@prop:fub-borel-plane). Ogni sezione $E_x$ o $E^y$ di un insieme misurabile, e ogni sezione di una funzione misurabile, è misurabile (@def:fub-section, @prop:fub-sections).
- Per $\mu$ e $\nu$ σ-finite, le funzioni $\nu(E_x)$ e $\mu(E^y)$ sono misurabili, e i due modi di integrarle danno lo stesso numero (@thm:fub-product-measure). Questo numero è la misura prodotto $(\mu \otimes \nu)(E)$, l'unica misura tale che $(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$ (@def:fub-product-measure). Sugli insiemi di Borel, $m \otimes m = m_2$.
- Teorema di Tonelli: per una funzione misurabile $f \ge 0$, l'integrale doppio ed entrambi gli integrali iterati sono uguali, in $[0, \infty]$ (@thm:fub-tonelli). Teorema di Fubini: lo stesso vale per una funzione integrabile, dove gli integrali interni esistono quasi ovunque (@thm:fub-fubini). Di solito si usa Tonelli per $|f|$ e poi Fubini per $f$. Per misure complete e per il completamento del prodotto, lo stesso vale per quasi ogni sezione (@thm:fub-complete).
- Ogni condizione è necessaria. Una serie doppia e una funzione sul quadrato unitario hanno somme e integrali iterati pari a $1$ e $0$, e a $\frac{\pi}{4}$ e $-\frac{\pi}{4}$ (@prop:fub-double-series, @prop:fub-bad-function, @alg:fub-double-series). La misura di conteggio su $[0, 1]$ non è σ-finita, e la diagonale ha allora due aree.
- La formula a strati $\int f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt$ calcola un integrale dalle misure degli insiemi $\{f > t\}$ (@prop:fub-layer-cake). La convoluzione $f * g$ di funzioni integrabili è integrabile, con $\int f * g = \int f \int g$ (@def:fub-convolution, @prop:fub-convolution-l1). Il teorema di Tonelli dà anche $\int e^{-x^2} \, dx = \sqrt\pi$ senza coordinate polari (@ex:fub-gaussian).
- La legge congiunta di variabili casuali indipendenti è il prodotto delle loro leggi. Le cifre binarie di un punto uniforme sono monete equilibrate indipendenti (@thm:fub-binary-digits), e distribuire le cifre dà una successione di variabili indipendenti con leggi qualsiasi (@prop:fub-independent-sequences, @alg:fub-digits). La formula della coda $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$ vale per ogni $X \ge 0$ (@prop:fub-tail-formula, @sec:fub-link-p1).
- La dimostrazione di Etemadi dà la legge forte dei grandi numeri per variabili indipendenti a due a due con la stessa legge e media finita (@thm:fub-strong-law). Usa il troncamento, la disuguaglianza di Chebyshev lungo $k_n = \lfloor \alpha^n \rfloor$, il lemma di Borel-Cantelli, e somme monotone. Così quasi ogni numero è normale (@sec:fub-strong-law).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{A} \otimes \mathcal{B}$ | la σ-algebra prodotto, generata dai rettangoli misurabili | @sec:fub-rectangles |
| $E_x$, $E^y$ | la sezione verticale in $x$ e la sezione orizzontale in $y$ di un insieme $E$ in $X \times Y$ | @sec:fub-rectangles |
| $f_x$, $f^y$ | le sezioni $y \mapsto f(x, y)$ e $x \mapsto f(x, y)$ di una funzione $f$ su $X \times Y$ | @sec:fub-rectangles |
| $\mu \otimes \nu$ | la misura prodotto di due misure σ-finite | @sec:fub-product-measure |
| $f * g$ | la convoluzione di due funzioni integrabili su $\mathbb{R}^n$ | @sec:fub-uses |
| $d_k(x)$ | la $k$-esima cifra binaria di un numero $x \in [0, 1)$ | @sec:fub-link-p1
