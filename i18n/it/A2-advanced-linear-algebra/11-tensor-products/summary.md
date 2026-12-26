---
title: Riepilogo
source: content/A2-advanced-linear-algebra/11-tensor-products/summary.md
source_hash: "ce65db67"
translator: agent
reviewed_by: ""
---

- Un'applicazione bilineare è lineare in ciascun argomento quando l'altro è fissato (@def:tp-bilinear). È determinata dai suoi valori su coppie di vettori di base, scelti liberamente (@prop:tp-bilinear-basis).
- Il prodotto tensoriale $V \otimes W$ con l'applicazione bilineare $(v, w) \mapsto v \otimes w$ trasforma ogni applicazione bilineare su $V \times W$ in un'unica applicazione lineare su $V \otimes W$ (@def:tp-tensor-product). Esiste come quoziente di uno spazio libero ed è unico a meno di un isomorfismo (@thm:tp-universal).
- I tensori puri $v \otimes w$ generano $V \otimes W$ (@prop:tp-sum-of-pure), ma la maggior parte dei tensori non è pura (@pit:tp-not-pure).
- Se $e_i$ e $f_j$ sono basi, gli $e_i \otimes f_j$ formano una base e $\dim(V \otimes W) = \dim V \dim W$ (@thm:tp-basis). Un tensore in $F^m \otimes F^n$ è una matrice $m \times n$ e il suo rango tensoriale è il rango di quella matrice (@def:tp-tensor-rank, @prop:tp-rank-matrix).
- Il prodotto tensoriale è commutativo, associativo, ha $F$ come unità ed è distributivo rispetto alle somme dirette, a meno di isomorfismi naturali (@thm:tp-isomorphisms).
- Con tre fattori il rango è difficile da calcolare, dipende dal campo e può saltare in un limite (@eq:tp-w-tensor).
- La matrice di $S \otimes T$ (@prop:tp-map-product) è il prodotto di Kronecker $A \otimes B$ (@def:tp-kronecker, @thm:tp-kronecker-matrix). I suoi prodotti, l'inversa, la traccia, gli autovalori e il determinante derivano dai fattori (@prop:tp-kronecker-rules, @prop:tp-kronecker-eigen, @prop:tp-kronecker-det).
- L'identità con vec $\operatorname{vec}(AXB) = (B^{\mathsf T} \otimes A)\operatorname{vec} X$ trasforma le equazioni matriciali in sistemi lineari (@prop:tp-vec) e fornisce un prodotto rapido con una matrice di Kronecker (@alg:tp-vec-trick). L'equazione di Sylvester $AX + XB = C$ ha esattamente una soluzione quando $A$ e $-B$ non hanno autovalori comuni (@cor:tp-sylvester).
- In dimensione finita $V^{*} \otimes W \cong \operatorname{Hom}(V, W)$ tramite $\alpha \otimes w \mapsto (v \mapsto \alpha(v) w)$ (@thm:tp-hom). Il rango del tensore è il rango dell'applicazione.
- La contrazione $\alpha \otimes v \mapsto \alpha(v)$ dà la traccia senza bisogno di una base (@def:tp-contraction, @prop:tp-trace-contraction), e anche la composizione di applicazioni è una contrazione.
- La complessificazione $V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$ è uno spazio complesso con la stessa dimensione di $V$, e $T_{\mathbb{C}} = \mathrm{id} \otimes T$ ha la stessa matrice di $T$ (@def:tp-complexification, @prop:tp-complex-basis). Un autovettore $x + iy$ per un autovalore non reale $a + ib$ dà un piano reale su cui $T$ agisce come $\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$ (@prop:tp-real-plane).
- Un'applicazione bilineare è un tensore in $U^{*} \otimes V^{*} \otimes W$, e il suo rango è il numero minimo di prodotti necessari a un algoritmo bilineare (@eq:tp-bilinear-algorithm). I sette prodotti di Strassen mostrano che il tensore $\langle 2, 2, 2 \rangle$ della moltiplicazione di matrici $2 \times 2$ ha rango al massimo 7 (@prop:tp-strassen); Winograd ha dimostrato che è esattamente 7.
- Applicata a blocchi, l'identità di Strassen moltiplica matrici $n \times n$ con $O(n^{\log_2 7})$ operazioni (@alg:tp-strassen). Ogni limite sul rango di $\langle m, m, m \rangle$ limita l'esponente $\omega$ (@def:tp-omega, @thm:tp-rank-omega). I migliori limiti nella @fig:tp-omega-bounds sono $2 \le \omega < 2.3714$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V \otimes W$ | il prodotto tensoriale degli spazi vettoriali $V$ e $W$ | @sec:tp-construction |
| $v \otimes w$ | il tensore puro di $v \in V$ e $w \in W$ | @sec:tp-construction |
| $x^{\otimes 3}$ | il tensore $x \otimes x \otimes x$ | @sec:tp-bases |
| $S \otimes T$ | il prodotto tensoriale di due applicazioni lineari | @sec:tp-kronecker |
| $A \otimes B$ | il prodotto di Kronecker di due matrici, con blocchi $a_{ij} B$ | @sec:tp-kronecker |
| $\operatorname{vec} X$ | le colonne della matrice $X$ impilate in un'unica colonna | @sec:tp-kronecker |
| $V \otimes_{\mathbb{R}} W$ | il prodotto tensoriale su $\mathbb{R}$, quando il campo va specificato | @sec:tp-extension |
| $V_{\mathbb{C}}$, $T_{\mathbb{C}}$ | la complessificazione di uno spazio reale e di un'applicazione lineare reale | @sec:tp-extension |
| $x + iy$ | l'elemento $1 \otimes x + i \otimes y$ di $V_{\mathbb{C}}$ | @sec:tp-extension |
| $\langle m, n, p \rangle$ | il tensore del prodotto di una matrice $m \times n$ per una matrice $n \times p$ | @sec:tp-rank |
| $M_1, \dots, M_7$ | i sette prodotti di Strassen | @sec:tp-rank |
| $\omega$ | l'esponente della moltiplicazione di matrici | @sec:tp-rank |
