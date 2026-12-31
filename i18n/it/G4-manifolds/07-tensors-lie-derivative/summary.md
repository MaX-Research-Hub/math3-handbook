---
title: Riepilogo
source: content/G4-manifolds/07-tensors-lie-derivative/summary.md
source_hash: "bdb629b3"
translator: agent
reviewed_by: ""
---

- Un campo di covettori assegna un covettore $\omega_p \in T_p^*M$ a ogni punto (@def:tlie-covector-field). Il differenziale $df$ ne è uno, e un differenziale supera il test @eq:tlie-closed. Un'applicazione liscia dà un pullback dei campi di covettori, e gli integrali di linea di campi di covettori obbediscono alle regole della @def:tlie-line-integral. La forma angolare su $\mathbb{R}^2 \setminus \{0\}$ supera il test ma non è un differenziale (@prop:tlie-angle-form).
- I $k$-tensori covarianti su $T_pM$ formano il fibrato tensoriale $T^kT^*M$, con la legge di trasformazione delle componenti @eq:tlie-change-of-components. Un campo tensoriale è una sezione di questo fibrato (@def:tlie-tensor-field), e un'applicazione liscia dà un pullback dei campi tensoriali.
- Una metrica riemanniana è un campo tensoriale simmetrico liscio di ordine $2$ che è definito positivo in ogni punto (@def:tlie-riemannian-metric). Il pullback di una metrica con un'immersione è una metrica (@prop:tlie-induced-metric). La metrica rotonda di $S^2$ è $4(du^2 + dv^2)/(1 + u^2 + v^2)^2$ nella carta stereografica (@prop:tlie-round-metric). Il toro ha la metrica piatta e la metrica del toro di rotazione.
- Ogni varietà ammette una metrica riemanniana, incollata da metriche locali mediante una partizione dell'unità (@thm:tlie-metric-exists).
- Una metrica fornisce le lunghezze delle curve (@def:tlie-length) e la distanza riemanniana (@def:tlie-riemannian-distance). La distanza è una metrica che induce la topologia della varietà (@thm:tlie-distance-metrizes). Sulla sfera rotonda $S^2$ è l'angolo $\arccos(p \cdot q)$.
- Un'isometria conserva la metrica (@def:tlie-isometry). Le applicazioni ortogonali sono isometrie di $S^2$.
- Gli isomorfismi musicali abbassano e alzano gli indici con una metrica. Il gradiente $\operatorname{grad} f = (df)^\sharp$ ha componenti @eq:tlie-gradient-coordinates (@def:tlie-gradient). Su una sottovarietà di $\mathbb{R}^N$ è la proiezione del gradiente euclideo (@prop:tlie-gradient-height). L'altezza del toro in piedi ha un gradiente con quattro zeri.
- La derivata di Lie $\mathcal{L}_X A$ è la derivata in $t = 0$ del pullback $\theta_t^* A$ lungo il flusso di $X$ (@def:tlie-lie-derivative). Sulle funzioni è $Xf$, e sui campi vettoriali è la parentesi di Lie $[X, Y]$ (@thm:tlie-lie-bracket).
- La regola del prodotto e la formula @eq:tlie-lie-formula permettono di calcolare le derivate di Lie senza ricorrere al flusso (@prop:tlie-product-rule), e $\mathcal{L}_X df = d(Xf)$ (@prop:tlie-lie-d). Un campo tensoriale è invariante rispetto a un flusso esattamente quando la sua derivata di Lie è $0$ (@thm:tlie-invariance).
- Un campo di Killing è un campo tale che $\mathcal{L}_X g = 0$ (@def:tlie-killing), e i campi di Killing formano un'algebra di Lie. Su $\mathbb{R}^n$ sono i campi $A\mathbf{x} + \mathbf{b}$ con $A$ antisimmetrica (@prop:tlie-killing-plane). Sulla sfera rotonda $S^2$ sono i campi di rotazione $V_{\mathbf{a}}$ (@thm:tlie-killing-sphere). Il toro piatto ha due campi di Killing indipendenti e il toro di rotazione ne ha uno (@ex:tlie-killing-tori).
- La prima forma fondamentale di G3 è la metrica indotta di una superficie, e il Theorema Egregium fa della curvatura gaussiana una funzione della metrica (@sec:tlie-link-g3).
- Al computer, le lunghezze delle curve si ottengono con la regola di Simpson (@alg:tlie-length), e la derivata di Lie di una metrica si calcola con la formula o con il flusso (@alg:tlie-lie-derivative).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathfrak{X}^*(M)$ | lo spazio vettoriale dei campi di covettori lisci su una varietà $M$ | @sec:tlie-covectors |
| $T^k(V^*)$ | lo spazio vettoriale dei $k$-tensori covarianti su uno spazio vettoriale $V$ | @sec:tlie-tensor-bundles |
| $T^kT^*M$ | il fibrato dei $k$-tensori covarianti sugli spazi tangenti di $M$ | @sec:tlie-tensor-bundles |
| $F^*A$ | il pullback di un campo tensoriale covariante $A$ mediante un'applicazione liscia $F$ | @sec:tlie-tensor-bundles |
| $\langle v, w \rangle_g$ | il prodotto scalare di una metrica riemanniana $g$ su uno spazio tangente | @sec:tlie-metrics |
| $\lvert v \rvert_g$ | la lunghezza di un vettore tangente nella metrica $g$ | @sec:tlie-metrics |
| $L_g(\gamma)$ | la lunghezza di una curva liscia a tratti $\gamma$ nella metrica $g$ | @sec:tlie-metrics |
| $d_g(p, q)$ | la distanza riemanniana della metrica $g$ | @sec:tlie-metrics |
| $v^\flat$ | il covettore $g(v, \cdot)$ ottenuto abbassando $v$ | @sec:tlie-gradient |
| $\omega^\sharp$ | il vettore tangente ottenuto alzando il covettore $\omega$ | @sec:tlie-gradient |
| $\operatorname{grad} f$ | il gradiente di $f$ su una varietà riemanniana | @sec:tlie-gradient |
| $\theta_t^*$ | il pullback di campi tensoriali mediante il flusso di un campo vettoriale | @sec:tlie-lie-derivative |
| $\mathcal{L}_X$ | la derivata di Lie lungo il campo vettoriale $X$ | @sec:tlie-lie-derivative |
