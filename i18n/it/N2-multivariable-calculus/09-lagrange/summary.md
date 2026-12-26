---
title: Riassunto
source: content/N2-multivariable-calculus/09-lagrange/summary.md
source_hash: "0e87691d"
translator: agent
reviewed_by: ""
---

- Un estremo vincolato è un valore massimo o minimo di $f$ tra i punti di un insieme $S$, spesso un insieme di livello $\{g = c\}$ (@def:constrained-extremum). In un punto di questo tipo il gradiente di $f$ non è per forza nullo, ma è ortogonale alla velocità di ogni curva in $S$ passante per il punto (@prop:lag-curve-velocity).
- Se $f$ ha un estremo locale su $\{g = c\}$ in $\mathbf{a}$ e $\nabla g(\mathbf{a}) \ne \mathbf{0}$, allora $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$ per un numero $\lambda$, il moltiplicatore di Lagrange (@thm:lagrange-one-constraint, @def:lagrange-multiplier). La dimostrazione scrive l'insieme di livello come un grafico con il teorema delle funzioni implicite.
- I candidati sono i punti critici della funzione di Lagrange $L = f - \lambda (g - c)$, insieme ai punti dove $\nabla g = \mathbf{0}$. La regola non fornisce candidati per il secondo tipo di punti, e questi possono essere estremi (@pit:lag-degenerate).
- Con $m$ vincoli i cui gradienti sono linearmente indipendenti in $\mathbf{a}$, $\nabla f(\mathbf{a})$ è una combinazione degli $m$ gradienti (@thm:lagrange-several-constraints). La dimostrazione mostra che $\nabla f(\mathbf{a})$ è ortogonale al nucleo di $D\mathbf{g}(\mathbf{a})$, quindi appartiene allo spazio delle righe.
- Il moltiplicatore è il tasso con cui il valore estremo varia al variare del livello $c$ (@prop:lag-multiplier-rate).
- I moltiplicatori trovano la più grande scatola in un ellissoide e il punto più vicino di una curva, e dimostrano la disuguaglianza tra le medie (@prop:lag-am-gm). I valori estremi di $\mathbf{x} \cdot A\mathbf{x}$ sulla sfera unitaria sono l'autovalore massimo e quello minimo di una matrice simmetrica $A$, assunti negli autovettori (@prop:rayleigh-quotient-extremum).
- Su una regione $g \le c$, un punto di estremo è un punto critico all'interno oppure un punto del bordo. Un massimo sul bordo ha $\lambda \ge 0$, e un minimo ha $\lambda \le 0$ (@prop:lag-boundary-sign). Le condizioni di Karush, Kuhn e Tucker estendono questo a più disuguaglianze (@rem:lag-kkt).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L$ | la funzione di Lagrange di $f$ e un vincolo $g = c$ | @sec:lag-theorem |
