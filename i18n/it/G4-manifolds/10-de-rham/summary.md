---
title: Riepilogo
source: content/G4-manifolds/10-de-rham/summary.md
source_hash: "be32906f"
translator: agent
reviewed_by: ""
---

- Il gruppo di de Rham $H^k(M)$ è lo spazio delle $k$-forme chiuse modulo quelle esatte (@def:drc-de-rham-group). $H^0(M)$ è lo spazio delle funzioni localmente costanti (@prop:drc-h0), e $H^1(S^1) \cong \mathbb{R}$ con $\int_{S^1}$ (@prop:drc-circle). Un'applicazione liscia induce un'applicazione lineare $F^*$ nel verso opposto (@def:drc-induced-map).
- Per l'operatore di omotopia $K$ e una forma $\omega$ su $M \times \mathbb{R}$ si ha $d K\omega + K d\omega = i_1^*\omega - i_0^*\omega$ (@lem:drc-homotopy-formula). Quindi applicazioni omotope inducono la stessa applicazione in coomologia (@thm:drc-homotopy-invariance), e un insieme aperto stellato ha i gruppi di un punto (@thm:drc-poincare-lemma).
- Un ricoprimento aperto $M = U \cup V$ dà la successione esatta lunga di Mayer-Vietoris (@thm:drc-mayer-vietoris), con l'applicazione di connessione dell'@eq:drc-connecting.
- $H^k(S^n)$ è $\mathbb{R}$ per $k = 0, n$ e $0$ altrimenti (@thm:drc-spheres). Il toro ha numeri di Betti $1, 2, 1$, con $H^1(T^2)$ dato dai periodi (@prop:drc-torus). I numeri di Betti definiscono la caratteristica di Eulero (@def:drc-betti-number).
- $\mathbb{R}P^n$ ha le classi invarianti di $S^n$: i gruppi di un punto per $n$ pari, e un $\mathbb{R}$ aggiuntivo in grado $n$ per $n$ dispari (@prop:drc-projective). Su una varietà compatta connessa, $H^n(M) \cong \mathbb{R}$ con l'integrale se $M$ è orientabile, e $H^n(M) = 0$ se non è orientabile (@thm:drc-top-cohomology).
- Il grado di un'applicazione tra varietà compatte, connesse e orientabili della stessa dimensione è un intero, il conteggio con segno delle controimmagini di un valore regolare (@def:drc-degree, @prop:drc-degree-count). L'applicazione antipodale di $S^n$ ha grado $(-1)^{n+1}$ (@prop:drc-antipodal), quindi le sfere di dimensione pari non ammettono campi vettoriali privi di zeri (@prop:drc-hairy-ball). Ogni polinomio complesso di grado positivo ha una radice (@prop:drc-fundamental-algebra).
- Il teorema di de Rham: l'integrazione lungo catene è un isomorfismo di $H^k(M)$ sul duale dell'omologia singolare reale (@thm:drc-de-rham). Su una varietà compatta orientabile, la dualità di Poincaré dà $b_k = b_{n-k}$ (@prop:drc-poincare-duality).
- La caratteristica di Eulero di de Rham coincide con il conteggio $V - E + F$ di G3 (@prop:drc-euler). Per l'iniettività nella parte 1 del @thm:drc-top-cohomology, che abbiamo enunciato senza dimostrazione, la forma di curvatura $K \, dA$ ha classe $2\pi\chi$ volte il generatore. L'applicazione di Gauss di una superficie ha grado $\frac{1}{2}\chi$ (@eq:drc-gauss-map-degree).
- Al calcolatore, i numeri di Betti si ottengono dai ranghi delle matrici di bordo di una triangolazione (@alg:drc-betti), e il grado dal metodo di Newton e dai segni dei determinanti jacobiani (@alg:drc-degree).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H^k(M)$ | il $k$-esimo gruppo di coomologia di de Rham di una varietà $M$ | @sec:drc-definition |
| $[\omega]$ | la classe di coomologia di una forma chiusa $\omega$ | @sec:drc-definition |
| $F^*$ | l'applicazione indotta in coomologia da un'applicazione liscia $F$ | @sec:drc-definition |
| $\delta$ | l'applicazione di connessione della successione di Mayer-Vietoris | @sec:drc-mayer-vietoris |
| $b_k(M)$ | il $k$-esimo numero di Betti, $\dim H^k(M)$ | @sec:drc-spheres-tori |
| $\chi(M)$ | la caratteristica di Eulero $\sum_k (-1)^k b_k(M)$ | @sec:drc-spheres-tori |
| $\deg(F)$ | il grado di un'applicazione liscia tra varietà compatte orientabili | @sec:drc-degree |
