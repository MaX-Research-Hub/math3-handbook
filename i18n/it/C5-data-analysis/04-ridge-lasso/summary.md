---
title: Riepilogo
source: content/C5-data-analysis/04-ridge-lasso/summary.md
source_hash: "0b5f174b"
translator: agent
reviewed_by: ""
---

- Il capitolo analizza la qualità di 1599 vini rossi attraverso undici misurazioni standardizzate, con 1199 vini per l'addestramento e 400 per la prova (@eq:rgl-test-error). I minimi quadrati hanno un errore di prova pari a 0.436 e le due colonne collineari, acidità fissa e densità, hanno gli intervalli più ampi.
- La regressione ridge minimizza $\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$ (@eq:rgl-ridge). Nella SVD $X = UDV^{\mathsf T}$ moltiplica la componente di $y$ lungo il punteggio principale $j$ per $d_j^2/(d_j^2 + \lambda)$ (@eq:rgl-ridge-svd), quindi riduce maggiormente dove i dati variano meno. L'@alg:rgl-ridge calcola un intero percorso a partire da una sola SVD.
- I gradi di libertà effettivi di un adattamento lineare $Hy$ sono $\operatorname{tr} H$ (@def:rgl-effective-df). Per la regressione ridge sono $\sum_j d_j^2/(d_j^2 + \lambda)$, che decrescono da $p$ a 0 (@thm:rgl-effective-df). La regressione ridge è anche un problema di minimi quadrati in una palla, e la media a posteriori sotto una legge a priori normale con $\lambda = \sigma^2/\tau^2$ (@prop:rgl-ridge-prior).
- Il lasso minimizza $\frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$ (@eq:rgl-lasso). Un vettore è una soluzione esattamente quando ogni covarianza $x_j^{\mathsf T} r / n$ è uguale a $\lambda \operatorname{sign} b_j$ sui coefficienti non nulli e appartiene a $[-\lambda, \lambda]$ sugli altri (@thm:rgl-lasso-kkt). Con colonne ortonormali il lasso applica soglie morbide, la regressione ridge riscala e la selezione del sottoinsieme migliore applica soglie rigide ai coefficienti dei minimi quadrati (@thm:rgl-orthonormal).
- La discesa per coordinate aggiorna un coefficiente alla volta con soglia morbida (@prop:rgl-coordinate-update, @alg:rgl-lasso-cd). Con partenze a caldo calcola 100 pesi in poche migliaia di passate poco costose e batte il metodo del gradiente prossimale del Capitolo 4 sui vini.
- Il percorso del lasso inizia in $\lambda_{\max} = \lVert X^{\mathsf T} y \rVert_\infty / n$ (@prop:rgl-lambda-max), ha un adattamento unico (@prop:rgl-fit-unique) ed è lineare a tratti (@thm:rgl-path-linear). La regressione ad angolo minimo con la modifica del lasso la segue nodo dopo nodo (@alg:rgl-lars). Sui vini un coefficiente esce dal percorso e vi rientra.
- Sui vini di prova la regressione ridge raggiunge 0.430 e il lasso 0.432 con sei misurazioni. Entrambi i miglioramenti rispetto ai minimi quadrati rientrano in un errore standard. L'errore minimo di prova lungo un percorso è ottimistico e una scelta onesta di $\lambda$ richiede dati non usati per la prova.
- Se $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$, l'errore dell'adattamento è al più $3\lambda \lVert \beta^* \rVert_1$ per qualsiasi matrice del disegno (@thm:rgl-slow-rate). Sotto la condizione di autovalore ristretto è dell'ordine $k\lambda^2/\kappa$ (@def:rgl-restricted-eigenvalue, @prop:rgl-fast-rate). Sotto la condizione di irrappresentabilità e con coefficienti abbastanza grandi, il lasso individua il supporto (@def:rgl-irrepresentable, @thm:rgl-support).
- La elastic net aggiunge una penalità ridge al lasso (@def:rgl-elastic-net). Mantiene insieme gruppi di colonne correlate e ha una soluzione unica.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lambda$ | il peso della penalizzazione | @sec:rgl-ridge |
| $\hat\beta_\lambda$ | la stima ridge o lasso con peso $\lambda$ | @sec:rgl-ridge |
| $H_\lambda$ | la matrice cappello $X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T}$ della regressione ridge | @sec:rgl-ridge |
| $\operatorname{df}(\lambda)$ | i gradi di libertà effettivi di un adattamento | @sec:rgl-ridge |
| $F(b)$ | la funzione obiettivo del lasso | @sec:rgl-lasso |
| $S_\lambda$ | soglia morbida a $\lambda$ | @sec:rgl-lasso |
| $\lambda_{\max}$ | il peso più piccolo per cui la soluzione del lasso è 0 | @sec:rgl-path |
| $\beta^*$ | i coefficienti veri, con supporto $S$ di dimensione $k$ | @sec:rgl-recovery |
| $\kappa$ | la costante della condizione di autovalore ristretto | @sec:rgl-recovery |
| $\gamma$ | la costante della condizione di irrappresentabilità | @sec:rgl-recovery |
| $\alpha$ | la quota della norma 1 nella penalizzazione dell'elastic net | @sec:rgl-recovery |
