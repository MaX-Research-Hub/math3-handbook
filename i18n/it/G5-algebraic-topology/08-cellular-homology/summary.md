---
title: Riepilogo
source: content/G5-algebraic-topology/08-cellular-homology/summary.md
source_hash: "215e81c3"
translator: agent
reviewed_by: ""
---

- L'icosaedro richiede $62$ simplessi per $S^2$, mentre a una struttura CW bastano due celle. L'omologia cellulare ha un generatore per ogni cella. Per il piano proiettivo e il toro, il bordo della $2$-cella conta quante volte il suo laccio di attaccamento percorre ogni lato (@sec:cell-examples).
- Il grado di un'applicazione $f \colon S^n \to S^n$ è l'intero per cui $f_*$ moltiplica $H_n(S^n)$. È moltiplicativo e invariante per omotopia, non cambia con la sospensione, e una riflessione ha grado $-1$ (@def:cell-degree, @thm:cell-degree-properties).
- L'applicazione antipodale di $S^n$ ha grado $(-1)^{n+1}$, e un'applicazione senza punti fissi le è omotopa. Quindi $S^n$ ammette un campo vettoriale tangente senza zeri esattamente quando $n$ è dispari. Il grado è la somma dei gradi locali nei punti di una controimmagine finita (@prop:cell-antipodal, @prop:cell-hairy-ball, @def:cell-local-degree, @lem:cell-local-sum).
- La coppia $(X^k, X^{k-1})$ ha omologia solo in grado $k$, libera sulle $k$-celle. Le applicazioni di connessione di queste coppie formano il complesso di catene cellulare, e la sua omologia è l'omologia singolare di $X$ (@lem:cell-skeleta, @def:cell-cellular-complex, @thm:cell-cellular-singular).
- Il coefficiente della $e_\beta$-cella in $d_k(e_\alpha)$ è il grado dell'applicazione di attaccamento di $e_\alpha$ seguita dalla contrazione sulla sfera $X^{k-1} / (X^{k-1} \setminus e_\beta)$ (@thm:cell-boundary-formula).
- Il bordo cellulare di $\mathbb{R}P^n$ è $0$ e $\pm 2$ a seconda della parità, quindi $H_k(\mathbb{R}P^n)$ è $\mathbb{Z}/2$ per $k$ dispari con $k < n$. Tutti i bordi di $\mathbb{C}P^n$ sono $0$. Una superficie chiusa prende la sua omologia dalle lettere attorte della sua parola (@prop:cell-rpn, @prop:cell-cpn, @alg:cell-projective, @prop:cell-surfaces).
- La caratteristica di Eulero di un complesso CW finito è la somma alternata del numero delle celle. Coincide con la somma alternata dei numeri di Betti, quindi non dipende dalle celle, e dà la formula di Eulero $V - E + F = 2$ (@def:cell-euler, @thm:cell-euler-invariance, @alg:cell-euler, @cor:cell-euler-polyhedra).
- Un rivestimento a $k$ fogli di un complesso CW finito moltiplica la caratteristica di Eulero per $k$. Questo limita i rivestimenti tra superfici e dà il rango dei sottogruppi di indice finito di un gruppo libero (@prop:cell-covering-euler).
- Ogni applicazione tra complessi CW è omotopa a un'applicazione cellulare, che manda ogni scheletro nello scheletro della stessa dimensione. Quindi ogni applicazione $S^k \to S^n$ con $k < n$ è omotopa a una costante (@def:cell-cellular-map, @thm:cell-approximation, @cor:cell-spheres-homotopy).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\deg(f)$ | il grado di un'applicazione $f$ tra sfere o tra superfici chiuse orientate, l'intero tale che $f_*[X] = \deg(f) [Y]$ | @sec:cell-degree |
| $\deg f \vert_x$ | il grado locale di un'applicazione $f$ in un punto isolato $x$ della controimmagine di un punto | @sec:cell-degree |
| $C^{\mathrm{CW}}_n(X)$ | il gruppo delle $n$-catene cellulari di un complesso CW $X$, $H_n(X^n, X^{n-1})$ | @sec:cell-cellular |
| $H^{\mathrm{CW}}_n(X)$ | l'$n$-esima omologia cellulare di un complesso CW $X$ | @sec:cell-cellular |
| $\chi(X)$ | la caratteristica di Eulero di un complesso CW finito, la somma alternata del numero delle celle | @sec:cell-euler |
