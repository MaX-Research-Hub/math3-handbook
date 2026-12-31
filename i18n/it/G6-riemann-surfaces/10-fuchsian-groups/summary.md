---
title: Riepilogo
source: content/G6-riemann-surfaces/10-fuchsian-groups/summary.md
source_hash: "6d9b94fe"
translator: agent
reviewed_by: ""
---

- Un poligono geodetico con $n$ vertici ha area $(n - 2) \pi$ meno la somma dei suoi angoli (@prop:fuch-triangle-area, @cor:fuch-polygon-area).
- La traccia dice se un elemento di $\operatorname{PSL}(2, \mathbb{R})$ è ellittico, parabolico o iperbolico. Un gruppo è fuchsiano, cioè discreto, esattamente quando agisce in modo propriamente discontinuo su $H$. Allora i suoi stabilizzatori sono gruppi ciclici finiti (@prop:fuch-trace-types, @def:fuch-fuchsian, @thm:fuch-discrete).
- Un dominio di Dirichlet è un dominio fondamentale convesso. I suoi accoppiamenti dei lati generano il gruppo (@def:fuch-dirichlet-domain, @lem:fuch-bisector, @thm:fuch-dirichlet, @def:fuch-side-pairing, @prop:fuch-pairings-generate). Per il gruppo modulare è il dominio modulare, e un algoritmo con le mosse $S$ e $T$ porta lì ogni punto (@prop:fuch-modular-domain, @alg:fuch-reduce).
- Un poligono compatto con accoppiamenti dei lati è un dominio fondamentale se ogni ciclo di vertici ha somma degli angoli $\frac{2 \pi}{m}$. Le relazioni vengono dai cicli (@thm:fuch-poincare-polygon). Esistono quindi superfici di ogni genere $g \geq 2$ e i gruppi triangolari (@prop:fuch-triangle-groups).
- L'area è $2 \pi (2g - 2 + s + \sum (1 - \frac{1}{m_i}))$ per la segnatura $(g; m_1, \dots, m_r; s)$ (@def:fuch-cusp, @def:fuch-signature, @thm:fuch-area). L'area minima è $\frac{\pi}{21}$, per $(0; 2, 3, 7)$ (@prop:fuch-least-area). Quindi una superficie compatta di genere $g \geq 2$ ha al più $84(g - 1)$ automorfismi (@prop:fuch-hurwitz-area).
- $H/\Gamma$ è una superficie di Riemann, e compatta con l'aggiunta delle cuspidi se $\Gamma$ ha indice finito nel gruppo modulare (@thm:fuch-quotient, @def:fuch-modular-curve). $X(1)$ è $\mathbb{P}^1$ con $j$ (@prop:fuch-j-invariant). Il genere di $X(\Gamma)$ segue dall'indice, dai punti ellittici e dalle cuspidi (@thm:fuch-genus-formula, @alg:fuch-genus). $X_0(11)$ ha genere $1$ (@prop:fuch-x011).
- I tori a meno di applicazioni biolomorfe sono i punti di $H/\operatorname{PSL}(2, \mathbb{Z})$ (@prop:fuch-moduli-tori). Per $g \geq 2$ ci sono $3g - 3$ differenziali quadratici olomorfi indipendenti (@prop:fuch-moduli-count).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Gamma_p$ | lo stabilizzatore di $p$ in $\Gamma$ | @sec:fuch-groups |
| $\Gamma(N)$, $\Gamma_0(N)$ | i gruppi di congruenza di livello $N$ | @sec:fuch-groups |
| $D_p$ | il dominio di Dirichlet con centro $p$ | @sec:fuch-dirichlet |
| $S$, $T$ | le applicazioni $-1/z$ e $z + 1$ | @sec:fuch-dirichlet |
| $\Delta(p, q, r)$ | il gruppo triangolare con gli angoli $\frac{\pi}{p}$, $\frac{\pi}{q}$, $\frac{\pi}{r}$ | @sec:fuch-polygon |
| $X(\Gamma)$, $X_0(N)$, $X(N)$ | le curve modulari dei gruppi $\Gamma$, $\Gamma_0(N)$, $\Gamma(N)$ | @sec:fuch-quotients |
| $\mathcal{M}_g$ | lo spazio dei moduli delle superfici di Riemann compatte di genere $g$ | @sec:fuch-moduli |
| $\mathcal{T}_g$ | lo spazio di Teichmüller di genere $g$ | @sec:fuch-moduli |
