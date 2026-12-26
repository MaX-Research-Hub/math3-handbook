---
title: Riassunto
source: content/N2-multivariable-calculus/07-extrema/summary.md
source_hash: "1f13f232"
translator: agent
reviewed_by: ""
---

- In un estremo locale interno di una funzione differenziabile il gradiente è nullo (@thm:fermat-rn). Un punto tale che $\nabla f(\mathbf{a}) = \mathbf{0}$ è un punto critico (@def:critical-point). Non ogni punto critico è un estremo, e un estremo sul bordo o in un punto dove la funzione non è differenziabile non è sempre un punto critico.
- Una matrice simmetrica è definita positiva, definita negativa, indefinita o semidefinita secondo i segni dei suoi autovalori. Una forma definita positiva soddisfa $\mathbf{h}^{\mathsf T} A \mathbf{h} \ge \lambda_{\min} \lVert \mathbf{h} \rVert^2$ (@lem:ext-definite-bound). Per una matrice $2 \times 2$ decidono il determinante e un elemento della diagonale (@prop:ext-two-by-two-forms).
- In un punto critico di una funzione di classe $C^2$, una matrice hessiana definita positiva dà un minimo locale stretto, una definita negativa un massimo locale stretto e una indefinita nessun estremo (@thm:second-derivative-test-rn). In due variabili, $D = f_{xx} f_{yy} - f_{xy}^2 > 0$ dà un estremo, del segno di $f_{xx}$, e $D < 0$ dà un punto di sella (@prop:two-by-two-test).
- Un punto critico senza estremo è un punto di sella (@def:saddle-point). Quando la matrice hessiana è singolare, il criterio non decide e contano i termini di ordine superiore, come per $x^2 \pm y^4$ e la sella della scimmia. Un minimo su ogni retta passante per un punto non dà un minimo nel punto (@ex:ext-peano).
- Una funzione continua su un insieme compatto assume i suoi estremi in punti critici interni o sul bordo (@prop:ext-candidates): basta confrontare i valori. Una funzione continua coerciva su $\mathbb{R}^n$ ha un minimo globale (@prop:ext-coercive-min).
- L'errore quadratico $\lVert A\mathbf{x} - \mathbf{b} \rVert^2$ ha gradiente $2A^{\mathsf T}(A\mathbf{x} - \mathbf{b})$ e i suoi punti di minimo sono le soluzioni delle equazioni normali (@prop:least-squares-minimum).
- Una funzione di classe $C^2$ su un insieme aperto convesso è convessa esattamente quando la sua matrice hessiana è semidefinita positiva ovunque (@prop:ext-convex-hessian), e ogni punto critico di una funzione convessa è un minimo globale (@thm:convex-critical-global).
- La discesa del gradiente si muove lungo $-\nabla f$ (@alg:gradient-descent). Su una forma quadratica con passo fisso converge per $0 < t < 2/\lambda_{\max}$, nel caso migliore con fattore $(\kappa - 1)/(\kappa + 1)$ per passo, ed è lenta quando $\kappa = \lambda_{\max}/\lambda_{\min}$ è grande.
