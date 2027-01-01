---
title: Esercizi
source: content/C5-data-analysis/04-ridge-lasso/exercises.md
source_hash: "6ca6a64b"
translator: agent
reviewed_by: ""
---

::: exercise exr:rgl-one-variable {level=1}
Sia $X$ con una sola colonna $x \ne 0$. Dimostra che la regressione ridge dà $\hat\beta_\lambda = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda)$, e che questo è il coefficiente dei minimi quadrati moltiplicato per $\operatorname{df}(\lambda)$. Per quali valori di $\lambda$ è la metà del coefficiente dei minimi quadrati?
:::

::: exercise exr:rgl-soft-numbers {level=1}
Sia $X^{\mathsf T} X = n I$ con tre colonne, e siano i coefficienti dei minimi quadrati $z = (3, -0.5, 1.2)$. Determina la soluzione del lasso per $\lambda = 1$, la soluzione ridge per $\lambda = n$ e la soluzione con soglia rigida a 1. Quale soluzione ha la norma 1 minima?
:::

::: exercise exr:rgl-augmented {level=1}
Dimostra che lo stimatore ridge @eq:rgl-ridge è lo stimatore dei minimi quadrati per la matrice $X$ con le $p$ righe di $\sqrt{\lambda} I$ aggiunte sotto, e per il vettore $y$ con $p$ zeri aggiunti. Perché questa matrice ha colonne indipendenti per ogni $X$ quando $\lambda > 0$?
:::

::: exercise exr:rgl-equal-columns {level=1}
Sia $X$ con due colonne uguali $x_1 = x_2 = x$. Dimostra che la regressione ridge assegna a entrambe lo stesso coefficiente, ciascuno pari a $\frac12 x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$. Confronta con il lasso, che può dividere il peso in molti modi (@exr:rgl-unique).
:::

::: exercise exr:rgl-lambda-max {level=1}
Sia $n = 4$, sia $X$ con le colonne $(1, 1, -1, -1)$ e $(1, -1, 1, -1)$, e sia $y = (3, 1, -1, -3)$. Calcola $\lambda_{\max}$ e la soluzione del lasso per $\lambda = \frac12$. Verifica l'@eq:rgl-kkt sulla tua soluzione.
:::

::: exercise exr:rgl-wine-df {level=1 compute=true}
Trova il peso ridge $\lambda$ con $\operatorname{df}(\lambda) = 5$ sui vini di addestramento, per bisezione sull'@eq:rgl-df. Qual è il suo errore di prova? Confrontalo con l'adattamento dei minimi quadrati sulle cinque misure che entrano per prime nel percorso del lasso.
:::

::: exercise exr:rgl-df-derivative {level=2}
Dimostra di nuovo @thm:rgl-effective-df senza la SVD di $X$: usa gli autovalori $\mu_j$ di $X^{\mathsf T} X$ e l'identità $\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$. Poi mostra che $\operatorname{df}'(\lambda) = -\sum_j \mu_j / (\mu_j + \lambda)^2$ e che $\operatorname{df}$ è convessa su $[0, \infty)$.
:::

::: exercise exr:rgl-posterior-cov {level=2}
Sia $X$ di rango $p$ e sia $X = UDV^{\mathsf T}$ la sua SVD sottile. Nella parte 2 della @prop:rgl-ridge-prior, scrivi la covarianza a posteriori $\sigma^2 (X^{\mathsf T} X + \lambda I)^{-1}$ in termini di $V$ e degli $d_j$. Dimostra che per ogni versore $w$ la varianza a posteriori di $w^{\mathsf T} \beta$ è minore di $\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$. Qual è il limite della media a posteriori per $\tau \to \infty$?
:::

::: exercise exr:rgl-prior-lasso {level=2}
Nella parte 2 della @prop:rgl-ridge-prior, assegna a ciascun $\beta_j$ una legge a priori di Laplace indipendente con densità $\frac{1}{2\tau} e^{-\lvert b \rvert / \tau}$. Dimostra che la moda a posteriori risolve l'@eq:rgl-lasso con $\lambda = \sigma^2 / (n\tau)$. Nel modello con un solo coefficiente, $X = \mathbf{1}$ e $n = 1$, spiega perché la media a posteriori non è 0 quando $y \ne 0$, mentre la moda è 0 per $\lvert y \rvert$ piccolo.
:::

::: exercise exr:rgl-orthonormal-net {level=2}
Sia $X^{\mathsf T} X = nI$ e $z = X^{\mathsf T} y / n$. Dimostra che l'elastic net @eq:rgl-elastic-net ha soluzione
$$ \hat b_j = \frac{S_{\lambda\alpha}(z_j)}{1 + \lambda(1 - \alpha)} . $$
Confrontala con il @thm:rgl-orthonormal: quali coefficienti sono 0, e come vengono ridotti gli altri?
:::

::: exercise exr:rgl-elastic-update {level=2}
Dimostra che l'aggiornamento per coordinate dell'elastic net è
$$ b_j = \frac{S_{\lambda\alpha}\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n + \lambda(1 - \alpha)} , $$
nella notazione della @prop:rgl-coordinate-update. Dimostra che due colonne uguali ricevono coefficienti uguali nel punto di minimo quando $\alpha < 1$.
:::

::: exercise exr:rgl-wine-raw {level=2 compute=true}
Adatta il percorso del lasso dei vini con LARS usando le misure centrate nelle loro unità originali, senza la divisione per $s_j$. Quali quattro misure entrano per prime, e qual è $\lambda_{\max}$? Confronta con la @fig:rgl-lasso-path e spiega la differenza con il @pit:ols-ridge-scale.
:::

::: exercise exr:rgl-wine-seed {level=2 compute=true}
Ripeti la @fig:rgl-test-error con l'insieme di prova estratto secondo la stessa regola con seme 5. Quali pesi hanno il minor errore di prova, e quali misure mantiene il lasso scelto? Le prime quattro misure del percorso del lasso cambiano?
:::

::: exercise exr:rgl-wine-path {level=2 compute=true}
Scrivi la discesa per coordinate con partenze a caldo per i 100 pesi della @sec:rgl-coordinate. Registra l'ordine in cui i coefficienti escono da 0 e l'errore di prova per ogni peso, e confronta l'ordine con i nodi della @sec:rgl-path. Quante passate complete servono per ogni peso?
:::

::: exercise exr:rgl-lean {level=2 lean=true}
Dimostra in Lean, con Mathlib, che $X^{\mathsf T} X + t I$ è definita positiva per ogni matrice reale $X$ e ogni $t > 0$. Quindi lo stimatore ridge @eq:rgl-ridge esiste. Usa `Matrix.posSemidef_conjTranspose_mul_self` e `Matrix.PosDef.posSemidef_add`.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  sorry
```
:::

::: lean exr:rgl-lean
:::

::: exercise exr:rgl-kkt-direct {level=3}
Dimostra il @thm:rgl-lasso-kkt senza sottodifferenziali. Per la direzione «solo se», confronta $F(\hat b + t e_j)$ con $F(\hat b)$ per $t$ piccolo di entrambi i segni. Per la direzione «se», mostra dall'@eq:rgl-kkt che $F(b) - F(\hat b) \ge \frac{1}{2n} \lVert X(b - \hat b) \rVert^2$ per ogni $b$.
:::

::: exercise exr:rgl-unique {level=3}
Sia $E$ l'insieme della @prop:rgl-fit-unique, e supponi che le colonne di $X_E$ siano linearmente indipendenti. Dimostra che il lasso ha un punto di minimo unico, e che è il vettore dell'@eq:rgl-piece con $A = E$ e i segni $s_j = x_j^{\mathsf T} r / (n\lambda)$. Da' un esempio con due colonne in cui $X_E$ ha colonne dipendenti e il punto di minimo non è unico.
:::

::: exercise exr:rgl-path-two {level=3}
Sia $X^{\mathsf T} X / n = \begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$ con $0 < \rho < 1$, e $X^{\mathsf T} y / n = (c_1, c_2)$ con $c_1 > c_2 > 0$. Calcola l'intero percorso lasso con l'@eq:rgl-piece: il nodo in cui entra il secondo coefficiente, e i due tratti. Dimostra che il secondo coefficiente entra con segno positivo se $c_2 > \rho c_1$ e con segno negativo se $c_2 < \rho c_1$, benché la sua colonna abbia covarianza positiva con $y$.
:::

::: exercise exr:rgl-fast-rate {level=3}
Dimostra la @prop:rgl-fast-rate. Dall'@eq:rgl-basic e da $\lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \le \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert$, mostra che $\Delta$ appartiene al cono della @def:rgl-restricted-eigenvalue. Poi usa $\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$.
:::

::: exercise exr:rgl-tibshirani {level=4 source=tibshirani1996}
R. Tibshirani ha definito il lasso come minimi quadrati sotto il vincolo $\lVert b \rVert_1 \le t$.

1. Dimostra che per ogni $\lambda > 0$ esiste un $t$ con le stesse soluzioni, e che per ogni $t > 0$ inferiore alla norma 1 minima di una soluzione dei minimi quadrati esiste un $\lambda$ di questo tipo. Usa il @thm:rgl-lasso-kkt e le [[karush-kuhn-tucker-conditions|condizioni KKT]].
2. Dimostra che $\lVert b \rVert_1 \le t$ vale se e solo se $s^{\mathsf T} b \le t$ per tutti i $2^p$ vettori di segni $s$, e quindi che il problema è un programma quadratico.
3. Per colonne ortonormali, trova $\lambda$ come funzione di $t$.
:::

::: exercise exr:rgl-lars {level=4 source=efron2004}
La regressione ad angolo minimo senza la modifica del lasso non rimuove mai una variabile.

1. Dimostra che lungo la direzione $d_A$ dell'@alg:rgl-lars tutte le covarianze attive decrescono alla stessa velocità, e quindi restano uguali in valore assoluto.
2. Ricava il passo della riga 4: con $C = \lambda$, la variabile successiva entra a $\gamma = \min^+ \{ (C - c_k)/(1 - a_k), (C + c_k)/(1 + a_k) \}$ su $k \notin A$, dove $\min^+$ prende il valore positivo minimo.
3. Dimostra che senza la riga 9 un coefficiente può cambiare segno all'interno di un tratto, e che il risultato viola allora l'@eq:rgl-kkt. Concludi che i due percorsi coincidono fino al primo cambio di segno di questo tipo.
:::

## Approfondimenti

- Sui vini il lasso e la regressione ridge non predicono meglio dei minimi quadrati, entro il rumore di 400 vini di prova. Vale la pena segnalare un modello più semplice con sei misure quando predice altrettanto bene, e perché?
- Il lasso ha scelto sei misure con una divisione e dieci con un'altra. Che cosa ci dice questo riguardo all'idea di considerare le misure scelte come cause della qualità?
- I teoremi della @sec:rgl-recovery presuppongono un vero $\beta^*$ sparso. È una convinzione ragionevole riguardo alla chimica del vino?
