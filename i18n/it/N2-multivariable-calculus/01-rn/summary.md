---
title: Riepilogo
source: content/N2-multivariable-calculus/01-rn/summary.md
source_hash: "d8cfe0ef"
translator: agent
reviewed_by: ""
---

- Un punto di $\mathbb{R}^n$ è un elenco $(x_1, \dots, x_n)$ di numeri reali. Sommiamo punti e moltiplichiamo punti per numeri coordinata per coordinata, come vettori, e ogni punto è $x_1 \mathbf{e}_1 + \dots + x_n \mathbf{e}_n$.
- La norma euclidea $\lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$ è la lunghezza di un vettore. La disuguaglianza di Cauchy-Schwarz $|\mathbf{x} \cdot \mathbf{y}| \le \lVert \mathbf{x} \rVert \lVert \mathbf{y} \rVert$ dà la disuguaglianza triangolare (@prop:rn-cauchy-schwarz-sums).
- La distanza $d(\mathbf{x}, \mathbf{y}) = \lVert \mathbf{x} - \mathbf{y} \rVert$ è positiva per due punti distinti, è simmetrica e soddisfa la disuguaglianza triangolare (@prop:rn-distance-rules). Ogni differenza tra coordinate è al più la distanza.
- Una norma è una funzione che soddisfa le tre regole della lunghezza. La norma del massimo $\lVert \mathbf{x} \rVert_\infty$ e la norma 1 $\lVert \mathbf{x} \rVert_1$ sono norme, e vale $\lVert \mathbf{x} \rVert_\infty \le \lVert \mathbf{x} \rVert \le \lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$ (@prop:rn-norm-inequalities).
- Due norme qualunque su $\mathbb{R}^n$ sono equivalenti (@thm:norms-equivalent). Quindi limiti, insiemi aperti e continuità nel prossimo capitolo non dipendono dalla norma. Sugli spazi di funzioni ciò non è vero.
- La norma operatore $\lVert T \rVert$ è la massima dilatazione $\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$ di un'applicazione lineare. Essa è al più la norma di Frobenius e coincide con il valore singolare massimo. Soddisfa $\lVert ST \rVert \le \lVert S \rVert \lVert T \rVert$ (@prop:rn-operator-norm-rules).
- Ogni applicazione lineare $T$ di $\mathbb{R}^n$ soddisfa $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$, quindi è continua (@prop:linear-maps-continuous).
- Un iperpiano $\mathbf{a} \cdot \mathbf{x} = b$ con $\mathbf{a} \ne \mathbf{0}$ ha dimensione $n - 1$ e vettore normale $\mathbf{a}$. La sua distanza da un punto $\mathbf{q}$ è $|\mathbf{a} \cdot \mathbf{q} - b| / \lVert \mathbf{a} \rVert$ (@prop:rn-distance-hyperplane).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{R}^n$ | lo spazio degli elenchi di $n$ numeri reali | @sec:rn-points |
| $\mathbf{e}_i$ | l'$i$-esimo vettore della base standard di $\mathbb{R}^n$ | @sec:rn-points |
| $\lVert \mathbf{x} \rVert$ | la norma euclidea di un vettore, la sua lunghezza | @sec:rn-norm |
| $d(\mathbf{x}, \mathbf{y})$ | la distanza euclidea tra due punti di $\mathbb{R}^n$, la norma della loro differenza | @sec:rn-norm |
| $\lVert \mathbf{x} \rVert_\infty$ | la norma del massimo di un vettore, il valore assoluto massimo di una coordinata | @sec:rn-other-norms |
| $\lVert \mathbf{x} \rVert_1$ | la norma 1 di un vettore, la somma dei valori assoluti delle coordinate | @sec:rn-other-norms |
| $\lVert T \rVert$ | la norma operatore di un'applicazione lineare, la sua massima dilatazione | @sec:rn-linear-maps |
