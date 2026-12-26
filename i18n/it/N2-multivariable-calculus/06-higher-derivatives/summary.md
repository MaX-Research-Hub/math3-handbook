---
title: Riassunto
source: content/N2-multivariable-calculus/06-higher-derivatives/summary.md
source_hash: "5907a158"
translator: agent
reviewed_by: ""
---

- Le derivate parziali seconde di $f$ in $\mathbf{a}$ formano la matrice hessiana $H_f(\mathbf{a})$, la matrice jacobiana del gradiente (@def:hessian).
- Se le derivate parziali miste $f_{xy}$ e $f_{yx}$ esistono in un intorno di un punto e sono continue in esso, allora coincidono in quel punto (@thm:schwarz). La dimostrazione scrive la differenza doppia $S(h, k)$ in due modi. Dunque la matrice hessiana di una funzione di classe $C^2$ è simmetrica (@prop:hessian-symmetric). Senza la continuità le derivate parziali miste possono essere diverse (@ex:hder-peano-counterexample).
- Una funzione è di classe $C^k$ se tutte le sue derivate parziali di ordine fino a $k$ esistono e sono continue (@def:class-ck-rn). Somme, prodotti, quozienti e composizioni di tali funzioni sono di classe $C^k$, e per esse l'ordine delle derivate parziali non conta.
- Lungo un segmento, $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ ha $\varphi'' = \mathbf{h}^{\mathsf T} H_f \mathbf{h}$, e la formula di Taylor di ordine 1 per $\varphi$ dà la formula di Taylor di ordine due in $\mathbb{R}^n$: $f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h} + o(\lVert \mathbf{h} \rVert^2)$ (@thm:taylor-second-order-rn).
- Con i multi-indici, la formula di Taylor di ordine $k$ si scrive $f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{a}) \, \mathbf{h}^\alpha / \alpha! + o(\lVert \mathbf{h} \rVert^k)$, la formula di una variabile con $\alpha$ al posto di $k$ (@thm:taylor-higher-order-rn).
- Il laplaciano $\Delta f$ è la traccia della matrice hessiana, e una funzione armonica soddisfa $\Delta f = 0$ (@def:laplacian, @def:harmonic). La formula a cinque punti approssima $\Delta u$ con un errore dell'ordine di $h^2$ (@prop:hder-five-point). Una funzione con $\Delta u > 0$ non ha massimi locali (@prop:hder-no-interior-max), e una funzione armonica su un insieme limitato raggiunge il massimo sul bordo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H_f(\mathbf{a})$ | la matrice hessiana di una funzione $f$ in un punto $\mathbf{a}$ | @sec:hder-hessian |
| $\partial^\alpha$ | la derivata parziale di multi-indice $\alpha$ | @sec:hder-multi-index |
| $\Delta$ | il laplaciano di una funzione, la traccia della sua matrice hessiana | @sec:hder-laplacian |
