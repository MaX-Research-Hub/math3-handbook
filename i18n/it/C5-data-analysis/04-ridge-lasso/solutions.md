---
title: Soluzioni
source: content/C5-data-analysis/04-ridge-lasso/solutions.md
source_hash: "71629b06"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rgl-opening
1. Dopo la centratura, ogni colonna di $X$ e il vettore $y$ hanno media 0. Con una colonna costante, le equazioni normali danno l'intercetta $\bar y - \bar x^{\mathsf T} b$, dove $\bar x$ è il vettore delle medie delle colonne. Entrambe le medie sono 0, quindi l'intercetta è 0. L'adattamento non ha bisogno di una colonna costante, e la previsione riaggiunge $\bar y$.
2. No. La colonna in milligrammi è 1000 volte la colonna in grammi, e lo è anche la sua scala $s_j$. La colonna standardizzata è la stessa, quindi anche il suo coefficiente è lo stesso.
3. L'adattamento è una regola fissata per vini nuovi, e non deve usare i dati di prova. Un insieme di prova con le proprie medie e scale cambierebbe la regola, e un singolo vino nuovo non ha alcuna scala.
:::

::: answer chk:rgl-ridge
1. Allora $H_\lambda = X (nI + \lambda I)^{-1} X^{\mathsf T} = X X^{\mathsf T} / (n + \lambda)$, e $\operatorname{df}(\lambda) = \operatorname{tr}(X^{\mathsf T} X)/(n + \lambda) = pn/(n + \lambda)$.
2. L'ultima direzione principale, con il valore singolare più piccolo. Il suo fattore è 0.243.
3. Il peso è $\lambda = \sigma^2/\tau^2$, quindi raddoppia. Più rumore significa che i dati meritano meno fiducia rispetto alla legge a priori.
:::

::: answer chk:rgl-lasso
1. Il risultato è $(2, 0, 0)$.
2. È 0. Un coefficiente non nullo richiede $x_j^{\mathsf T} r / n = \pm 0.1$ per l'@eq:rgl-kkt.
3. La somma dei quadrati cresce con $n$, ma la penalizzazione no. Senza il fattore $1/n$, lo stesso $\lambda$ dà una penalizzazione più debole all'aumentare delle righe. Con il fattore, il primo termine è una media e $\lambda$ ha lo stesso significato per ogni $n$.
:::

::: answer chk:rgl-coordinate
1. Qui $a_j = 1$ e $r = y$, quindi l'aggiornamento è $S_{0.1}(0.3) = 0.2$.
2. L'aggiornamento richiede il residuo $r_j = r + x_j b_j$ senza la colonna $j$. Allora $x_j^{\mathsf T} r_j / n = x_j^{\mathsf T} r / n + a_j b_j$.
3. Su una griglia fine, le soluzioni a pesi vicini sono vicine, quindi la partenza a caldo è vicina alla nuova soluzione e servono poche passate. Su una griglia grossa la partenza è più lontano.
:::

::: answer chk:rgl-path
1. Qui $x_j^{\mathsf T} y / n$ è la covarianza della misura $j$ con la qualità, con divisore $n$. La colonna ha scala 1, quindi questa è la correlazione moltiplicata per la scala di $y$. Quindi $\lambda_{\max}$ è la scala di $y$ per la correlazione in valore assoluto più grande.
2. Sia $x_1 = x_2$, e sia $c$ il punto di minimo del lasso con la singola colonna $x_1$. Allora $(c, 0)$ e $(0, c)$ danno lo stesso adattamento e la stessa norma 1, ed entrambi minimizzano. Lo stesso vale per ogni $(tc, (1-t)c)$ con $0 \le t \le 1$.
3. Sette: alcol, acidità volatile, solfati, anidride solforosa totale, cloruri, acidità fissa e pH. L'acidità fissa entra a 0.0624 e esce a 0.0418, quindi è presente a 0.05.
:::

::: answer chk:rgl-choose
1. Gli errori di prova lungo il percorso sono stime rumorose, e noi prendiamo il più piccolo tra molti. Il loro minimo tende a trovarsi sotto l'errore vero dell'adattamento scelto. L'insieme di prova ha anche scelto il peso, quindi non è più indipendente dall'adattamento.
2. No. Il guadagno è di circa 0.6 errori standard, e un guadagno così piccolo spesso deriva dal rumore dell'insieme di prova.
3. L'adattamento è $\hat y = (\mathbf{1}\mathbf{1}^{\mathsf T}/n) y$, e la traccia di $\mathbf{1}\mathbf{1}^{\mathsf T}/n$ è 1. In questo capitolo $y$ è centrato, la media non è contata, e questo adattamento ha 0 gradi di libertà oltre la media.
:::

::: answer chk:rgl-recovery
1. La stima dà 0, quindi $X\hat\beta_\lambda = 0$. Infatti $y = \varepsilon$, e la condizione su $\lambda$ dà $\lambda \ge 2\lambda_{\max}$. Per la @prop:rgl-lambda-max il lasso restituisce 0.
2. Allora $X_S^{\mathsf T} x_j = 0$ per ogni $j \notin S$, quindi ogni vettore nella definizione è 0. La sua norma 1 è $0 = 1 - 1$.
3. $2 \cdot 10 \cdot \ln 190 \approx 105$ righe.
:::

## Esercizi

::: solution exr:rgl-one-variable
Con una colonna, l'@eq:rgl-ridge è $(x^{\mathsf T} x + \lambda) b = x^{\mathsf T} y$. Il coefficiente dei minimi quadrati è $x^{\mathsf T} y / x^{\mathsf T} x$, quindi $\hat\beta_\lambda$ è questo coefficiente per $x^{\mathsf T} x / (x^{\mathsf T} x + \lambda)$. L'unico valore singolare è $d = \lVert x \rVert$, e l'@eq:rgl-df dà $\operatorname{df}(\lambda) = d^2/(d^2 + \lambda)$, lo stesso fattore. È $\frac12$ per $\lambda = x^{\mathsf T} x$.
:::

::: solution exr:rgl-soft-numbers
Per il @thm:rgl-orthonormal il lasso dà $S_1(z) = (2, 0, 0.2)$. La regressione ridge dà $nz/(n + n) = z/2 = (1.5, -0.25, 0.6)$. La soglia rigida a 1 mantiene gli elementi con $\lvert z_j \rvert > 1$ e dà $(3, 0, 1.2)$. Le norme 1 sono 2.2, 2.35 e 4.2, quindi il lasso ha quella più piccola. La regressione ridge mantiene tutte e tre gli elementi, e la soglia rigida lascia intatti gli elementi grandi.
:::

::: solution exr:rgl-augmented
Siano $\tilde X$ e $\tilde y$ la matrice e il vettore impilati. Allora $\tilde X^{\mathsf T} \tilde X = X^{\mathsf T} X + \lambda I$ e $\tilde X^{\mathsf T} \tilde y = X^{\mathsf T} y$, quindi le equazioni normali di $\tilde X$ sono l'@eq:rgl-ridge. Se $\tilde X v = 0$, le ultime $p$ righe danno $\sqrt{\lambda} v = 0$, quindi $v = 0$. Qualsiasi risolutore dei minimi quadrati può così calcolare la regressione ridge.
:::

::: solution exr:rgl-equal-columns
L'adattamento dipende solo da $s = b_1 + b_2$. Per un $s$ fissato, $b_1^2 + b_2^2$ è minimo in $b_1 = b_2 = s/2$, dove vale $s^2/2$. Quindi $s$ minimizza $\lVert y - xs \rVert^2 + \frac{\lambda}{2} s^2$, il che dà $s = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$. La regressione ridge divide il peso equamente. Il lasso ha lo stesso adattamento, ma ogni suddivisione di $s$ in due parti con lo stesso segno è un punto di minimo, quindi non ha motivo di mantenere entrambe le colonne.
:::

::: solution exr:rgl-lambda-max
Le due colonne sono ortogonali, e ciascuna ha il quadrato della lunghezza 4, quindi $X^{\mathsf T} X / n = I$. Inoltre $X^{\mathsf T} y / n = (8, 4)/4 = (2, 1)$, quindi $\lambda_{\max} = 2$. Per il @thm:rgl-orthonormal il lasso a $\frac12$ è $(S_{1/2}(2), S_{1/2}(1)) = (1.5, 0.5)$. Il residuo è $r = y - 1.5 x_1 - 0.5 x_2 = (1, 0, 0, -1)$. Allora $x_1^{\mathsf T} r / 4 = \frac12$ e $x_2^{\mathsf T} r / 4 = \frac12$, che sono $\lambda$ per i segni dei due coefficienti positivi, come richiede l'@eq:rgl-kkt.
:::

::: solution exr:rgl-wine-df
La funzione $\operatorname{df}$ scende da 11 a 0, quindi la bisezione su $\log \lambda$ trova un peso unico. È $\lambda \approx 997$, e il suo errore di prova è 0.447. Le prime cinque misure lungo il percorso del lasso sono alcol, acidità volatile, solfati, anidride solforosa totale e cloruri. I minimi quadrati su queste cinque hanno errore di prova 0.435. Quindi le cinque misure scelte predicono meglio della regressione ridge con cinque gradi di libertà distribuiti su tutte le undici. A $\lambda = 997$ la regressione ridge riduce fortemente anche i coefficienti delle misure forti.
:::

::: solution exr:rgl-df-derivative
Sia $X^{\mathsf T} X = W M W^{\mathsf T}$ con $W$ ortogonale e $M = \operatorname{diag}(\mu_1, \dots, \mu_p)$. La traccia non cambia per permutazioni cicliche dei fattori, quindi $\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$. La matrice nella traccia è $W (M + \lambda I)^{-1} M W^{\mathsf T}$, e la sua traccia è $\sum_j \mu_j / (\mu_j + \lambda)$. Questa è l'@eq:rgl-df con $\mu_j = d_j^2$. Ogni termine ha derivata $-\mu_j/(\mu_j + \lambda)^2$ e derivata seconda $2\mu_j/(\mu_j + \lambda)^3 \ge 0$. Quindi $\operatorname{df}$ decresce ed è convessa.
:::

::: solution exr:rgl-posterior-cov
Qui $V$ è ortogonale, e $X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$. Quindi la covarianza a posteriori è $\sigma^2 \sum_j v_j v_j^{\mathsf T} / (d_j^2 + \lambda)$. Per un vettore unitario $w$, la varianza a posteriori di $w^{\mathsf T} \beta$ è $\sigma^2 \sum_j (v_j^{\mathsf T} w)^2 / (d_j^2 + \lambda)$. Ogni termine è al più $\sigma^2 (v_j^{\mathsf T} w)^2 / d_j^2$, e un certo $v_j^{\mathsf T} w$ non è 0, quindi la somma è minore di $\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$. Per $\tau \to \infty$, $\lambda = \sigma^2/\tau^2 \to 0$, e la media $\hat\beta_\lambda = \sum_j d_j (u_j^{\mathsf T} y) v_j / (d_j^2 + \lambda)$ tende alla stima dei minimi quadrati $\sum_j (u_j^{\mathsf T} y) v_j / d_j$.
:::

::: solution exr:rgl-prior-lasso
Il logaritmo della densità a posteriori è, a meno di una costante,
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{\tau} \lVert b \rVert_1 = -\frac{n}{\sigma^2} \Big( \frac{1}{2n} \lVert y - Xb \rVert^2 + \frac{\sigma^2}{n\tau} \lVert b \rVert_1 \Big) . $$
La moda la massimizza, quindi minimizza l'@eq:rgl-lasso con $\lambda = \sigma^2/(n\tau)$. Nel modello con un coefficiente la moda è $S_\lambda(y)$ con $\lambda = \sigma^2/\tau$, ed è 0 per $\lvert y \rvert \le \sigma^2/\tau$. La densità a posteriori $\pi(b)$ è positiva ovunque. Per $y > 0$ e $b > 0$, $\pi(b)/\pi(-b) = e^{2yb/\sigma^2} > 1$. Quindi la massa sul lato positivo prevale su quella del lato negativo, e la media è positiva. Il caso $y < 0$ è l'immagine speculare. La media tiene conto di tutta la densità a posteriori e non ha motivo di essere esattamente 0.
:::

::: solution exr:rgl-orthonormal-net
Con $X^{\mathsf T} X = nI$, il primo termine è $\frac{1}{2n}\lVert y \rVert^2 - z^{\mathsf T} b + \frac12 \lVert b \rVert^2$. Quindi l'elastic net è una costante più una somma su $j$ di
$$ \frac{1 + \lambda(1 - \alpha)}{2} b_j^2 - z_j b_j + \lambda\alpha \lvert b_j \rvert . $$
Dividi per $1 + \lambda(1 - \alpha)$. Ogni termine è allora l'@eq:prox-soft con soglia $\lambda\alpha / (1 + \lambda(1 - \alpha))$ nel punto $z_j / (1 + \lambda(1 - \alpha))$. Il risultato è la formula. Un coefficiente è 0 esattamente quando $\lvert z_j \rvert \le \lambda\alpha$, come per il lasso con peso $\lambda\alpha$. Gli altri coefficienti sono sottoposti a soglia morbida e poi divisi per $1 + \lambda(1 - \alpha)$, come nella regressione ridge.
:::

::: solution exr:rgl-elastic-update
Fissa tutti i coefficienti tranne $b_j$. Come nella dimostrazione della @prop:rgl-coordinate-update, la funzione obiettivo in $b_j$ è, a meno di una costante,
$$ \frac{1}{2} \Big( \frac{\lVert x_j \rVert^2}{n} + \lambda(1 - \alpha) \Big) b_j^2 - \frac{x_j^{\mathsf T} r_j}{n} b_j + \lambda\alpha \lvert b_j \rvert . $$
La soluzione dell'@exr:rgl-orthonormal-net con una coordinata dà la formula. Per colonne uguali $x_j = x_k$, scambia $b_j$ e $b_k$ in un punto di minimo $\hat b$. L'adattamento ed entrambe le penalità non cambiano, quindi il risultato è anch'esso un punto di minimo. Per $\alpha < 1$ la funzione obiettivo è strettamente convessa, perché il termine $\lambda(1 - \alpha) \lVert b \rVert^2/2$ lo è. Quindi il punto di minimo è unico, e $\hat b_j = \hat b_k$.
:::

::: solution exr:rgl-wine-raw
In unità grezze $\lambda_{\max} = 4.896$, fissato dall'anidride solforosa totale. Le prime quattro a entrare sono anidride solforosa totale, alcol, anidride solforosa libera e acidità fissa. Nella @fig:rgl-lasso-path erano alcol, acidità volatile, solfati e anidride solforosa totale. Una colonna grezza è $s_j$ volte quella standardizzata, quindi la sua covarianza con $y$ è $s_j$ volte più grande. Le scale delle due forme di anidride solforosa sono circa 34 e 10 mg per litro, mentre quella dell'acidità volatile è 0.18 g per litro. Quindi la penalizzazione favorisce le colonne con scale grandi. Questo è il @pit:ols-ridge-scale per la norma 1: la scelta delle unità decide quali misure il lasso mantiene.
:::

::: solution exr:rgl-wine-seed
Con il seme 5 l'insieme di prova cambia, e cambiano anche le medie e le scale di addestramento. Il lasso ha il più piccolo errore di prova 0.435 a $\lambda \approx 0.0062$. Mantiene dieci misure, tutte tranne la densità. La regressione ridge ha il più piccolo errore di prova 0.430 a $\lambda = 10^{2.45} \approx 282$. I minimi quadrati danno 0.437, e la media 0.617. Le prime quattro misure lungo il percorso del lasso sono alcol, acidità volatile, solfati e anidride solforosa totale, come prima. Il percorso è stabile all'inizio, ma il peso scelto e il numero di misure mantenute no.
:::

::: solution exr:rgl-wine-path
Il metodo `Path` di `examples/C5/shrink/cd.go` fa questo con tolleranza $10^{-12}$. I coefficienti escono da 0 nell'ordine dei nodi della @sec:rgl-path: alcol, acidità volatile, solfati, anidride solforosa totale, cloruri, acidità fissa e pH, poi anidride solforosa libera, acido citrico, zucchero residuo e densità. L'acidità fissa torna a 0 vicino a 0.042 e ne esce di nuovo vicino a 0.0068. Gli errori di prova sono la curva del lasso della @fig:rgl-test-error, con il minimo 0.432 a 0.0298. L'intero percorso richiede 4938 passate. I primi pesi richiedono 1 o 2 passate, e il numero cresce man mano che entrano più colonne. Gli ultimi 19 pesi, dopo l'ingresso della densità, richiedono circa 140 ciascuno. La densità ha un fattore di inflazione della varianza grande, e la discesa per coordinate è lenta lungo colonne correlate.
:::

::: solution exr:rgl-lean
La matrice di Gram è semidefinita positiva per `Matrix.posSemidef_conjTranspose_mul_self`, come nell'@exr:dmx-lean. La matrice $tI$ è definita positiva per $t > 0$, per `Matrix.PosDef.one.smul`. La somma di una matrice semidefinita positiva e una definita positiva è definita positiva. La dimostrazione è passata con il Mathlib del manuale.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  have h : (Xᵀ * X).PosSemidef := by
    simpa using Matrix.posSemidef_conjTranspose_mul_self X
  exact Matrix.PosDef.posSemidef_add h (Matrix.PosDef.one.smul ht)
```
:::

::: solution exr:rgl-kkt-direct
Sia $r = y - X\hat b$ e $c_j = x_j^{\mathsf T} r / n$. Allora
$$ F(\hat b + t e_j) - F(\hat b) = -t c_j + \frac{t^2}{2n} \lVert x_j \rVert^2 + \lambda \big( \lvert \hat b_j + t \rvert - \lvert \hat b_j \rvert \big) . $$
Sia $\hat b$ un punto di minimo. Se $\hat b_j \ne 0$, per $t$ piccolo l'ultimo termine è $\lambda t \operatorname{sign} \hat b_j$. Dividi per $t > 0$ e per $t < 0$, e fai tendere $t \to 0$: questo dà $c_j \le \lambda \operatorname{sign} \hat b_j$ e $c_j \ge \lambda \operatorname{sign} \hat b_j$. Se $\hat b_j = 0$, l'ultimo termine è $\lambda \lvert t \rvert$, e gli stessi passaggi al limite danno $c_j \le \lambda$ e $c_j \ge -\lambda$.

Per il viceversa, sia $g = c/\lambda$. Per l'@eq:rgl-kkt, $\lvert g_j \rvert \le 1$ per ogni $j$ e $g^{\mathsf T} \hat b = \lVert \hat b \rVert_1$. Quindi $g^{\mathsf T} b \le \lVert b \rVert_1$ per ogni $b$. Sviluppa il quadrato:
$$ F(b) - F(\hat b) = \frac{1}{2n} \lVert X(b - \hat b) \rVert^2 - \lambda g^{\mathsf T} (b - \hat b) + \lambda \big( \lVert b \rVert_1 - \lVert \hat b \rVert_1 \big) . $$
Gli ultimi due termini insieme danno $\lambda( \lVert b \rVert_1 - g^{\mathsf T} b ) \ge 0$. Questo dà la disuguaglianza, e $\hat b$ minimizza.
:::

::: solution exr:rgl-unique
Per la @prop:rgl-fit-unique tutti i punti di minimo hanno lo stesso adattamento, quindi lo stesso residuo $r$ e lo stesso insieme $E$. Per l'@eq:rgl-kkt un coefficiente non nullo ha $\lvert x_j^{\mathsf T} r \rvert / n = \lambda$, quindi ogni punto di minimo è 0 fuori da $E$. Due punti di minimo $b$ e $b'$ soddisfano allora $X_E b_E = X_E b'_E$, e colonne indipendenti danno $b_E = b'_E$. Su $E$, l'@eq:rgl-kkt diventa $X_E^{\mathsf T} (y - X_E b_E) = n\lambda s$ con $s_j = x_j^{\mathsf T} r / (n\lambda)$, e risolvendo si ottiene l'@eq:rgl-piece con $A = E$. Alcuni elementi di $b_E$ possono essere 0. Per l'esempio, sia $x_1 = x_2 = x$ con $\lVert x \rVert^2 = n$, e $y = x$. Per $0 < \lambda < 1$, $E = \{1, 2\}$, e ogni $(t, 1 - \lambda - t)$ con $0 \le t \le 1 - \lambda$ minimizza.
:::

::: solution exr:rgl-path-two
Il primo coefficiente entra a $\lambda_1 = c_1$, e sul primo tratto $b = (c_1 - \lambda, 0)$. La covarianza della seconda colonna con il residuo è $c_2 - \rho(c_1 - \lambda)$. Raggiunge $+\lambda$ a $\lambda_2 = (c_2 - \rho c_1)/(1 - \rho)$, che sta in $(0, c_1)$ quando $c_2 > \rho c_1$. Raggiunge $-\lambda$ a $\lambda_2 = (\rho c_1 - c_2)/(1 + \rho)$, che è positivo quando $c_2 < \rho c_1$. Per $c_2 = \rho c_1$ il secondo coefficiente resta 0 fino a $\lambda = 0$. Sotto $\lambda_2$, l'@eq:rgl-piece con i segni $(1, s_2)$ dà
$$ b_1 = \frac{c_1 - \rho c_2 - \lambda(1 - \rho s_2)}{1 - \rho^2} , \qquad b_2 = \frac{c_2 - \rho c_1 - \lambda(s_2 - \rho)}{1 - \rho^2} . $$
A $\lambda_2$ questo dà $b_2 = 0$, e $b_2$ ha segno $s_2$ sotto $\lambda_2$. Si verifica che $b_1 > 0$ su $[0, \lambda_2]$, quindi non ci sono altri nodi. Quando $c_2 < \rho c_1$, la prima colonna spiega già più della covarianza $c_2$, e il secondo coefficiente la corregge con segno negativo.
:::

::: solution exr:rgl-fast-rate
Scrivi $\Delta = \hat\beta_\lambda - \beta^*$. Su $S$, $\lvert \hat\beta_j \rvert \ge \lvert \beta^*_j \rvert - \lvert \Delta_j \rvert$, e fuori da $S$, $\hat\beta_j = \Delta_j$. Questo dà la disuguaglianza dell'esercizio. Per la disuguaglianza di Hölder e la condizione su $\lambda$, l'@eq:rgl-basic dà
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{\lambda}{2} \lVert \Delta \rVert_1 + \lambda \Big( \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert \Big) = \frac{3\lambda}{2} \sum_{j \in S} \lvert \Delta_j \rvert - \frac{\lambda}{2} \sum_{j \notin S} \lvert \Delta_j \rvert . $$
Il primo membro è almeno 0, quindi $\Delta$ sta nel cono. Elimina l'ultimo termine, e usa $\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$ e la condizione:
$$ \kappa \lVert \Delta \rVert^2 \le \frac{1}{n} \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \lVert \Delta \rVert . $$
Quindi $\lVert \Delta \rVert \le 3\sqrt{k}\lambda/\kappa$, e poi $\frac1n \lVert X\Delta \rVert^2 \le 3\lambda\sqrt{k} \cdot 3\sqrt{k}\lambda/\kappa = 9k\lambda^2/\kappa$.
:::

::: solution exr:rgl-tibshirani
1. Sia $\hat b$ un punto di minimo dell'@eq:rgl-lasso, e sia $t = \lVert \hat b \rVert_1$. Per ogni $b$ con $\lVert b \rVert_1 \le t$, $F(b) \ge F(\hat b)$ dà $\frac{1}{2n}\lVert y - Xb \rVert^2 \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2 + \lambda(t - \lVert b \rVert_1) \ge \frac{1}{2n}\lVert y - X\hat b \rVert^2$. Quindi $\hat b$ risolve il problema vincolato. Ogni soluzione $b'$ del problema vincolato minimizza anche l'@eq:rgl-lasso: $\lVert y - Xb' \rVert^2 \le \lVert y - X\hat b \rVert^2$ e $\lVert b' \rVert_1 \le t$ danno $F(b') \le F(\hat b)$. Quindi i due problemi hanno le stesse soluzioni. Viceversa, sia $0 < t$ minore della minima norma 1 di una soluzione dei minimi quadrati, e sia $\hat b$ la soluzione del problema vincolato. Il vincolo è convesso e ha un punto interno, quindi le condizioni KKT danno un moltiplicatore $\lambda \ge 0$ per cui $\hat b$ minimizza $\frac{1}{2n}\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert_1$. Se $\lambda = 0$, $\hat b$ sarebbe una soluzione dei minimi quadrati con $\lVert \hat b \rVert_1 \le t$, il che è impossibile. Quindi $\lambda > 0$, e la complementarità dà $\lVert \hat b \rVert_1 = t$. La prima metà con questo $\lambda$ mostra allora che i due problemi hanno le stesse soluzioni.
2. Per ogni $s$, $s^{\mathsf T} b \le \lVert b \rVert_1$, con uguaglianza per $s_j = \operatorname{sign} b_j$. Quindi $\lVert b \rVert_1 = \max_s s^{\mathsf T} b$. Il problema minimizza una funzione quadratica convessa sotto $2^p$ vincoli lineari.
3. Per il @thm:rgl-orthonormal, $\lVert \hat\beta_\lambda \rVert_1 = \sum_j (\lvert z_j \rvert - \lambda)_+$. Questa è continua e lineare a tratti in $\lambda$, e decresce strettamente fino a raggiungere 0. Dato $t$, ordina $\lvert z_{(1)} \rvert \ge \dots \ge \lvert z_{(p)} \rvert$, poni $z_{(p+1)} = 0$, e prendi il più piccolo $m$ tale che $\sum_{i \le m} (\lvert z_{(i)} \rvert - \lvert z_{(m+1)} \rvert) \ge t$. Allora $\lambda = \big( \sum_{i \le m} \lvert z_{(i)} \rvert - t \big)/m$.
:::

::: solution exr:rgl-lars
1. Sia $c = X^{\mathsf T} (y - Xb)/n$. Un passo $b_A \leftarrow b_A + \gamma d_A$ cambia $c_A$ di $-\gamma X_A^{\mathsf T} X_A d_A / n = -\gamma s$. Ogni $c_j$ attivo ha segno $s_j$ e grandezza $C$, quindi ogni grandezza diventa $C - \gamma$.
2. Una covarianza inattiva diventa $c_k - \gamma a_k$, e entra quando la sua grandezza eguaglia $C - \gamma$. L'equazione $c_k - \gamma a_k = C - \gamma$ dà $\gamma = (C - c_k)/(1 - a_k)$, e $c_k - \gamma a_k = -(C - \gamma)$ dà $\gamma = (C + c_k)/(1 + a_k)$. La variabile entra alla più piccola di queste due quantità positive.
3. Senza la riga 9, un coefficiente attivo può attraversare 0 su un tratto mentre la sua covarianza mantiene il segno $s_j$. Oltre quel punto $b_j$ ha segno $-s_j$, e $c_j = \lambda s_j$ non è $\lambda \operatorname{sign} b_j$, quindi l'@eq:rgl-kkt non è soddisfatta. Prima del primo attraversamento di questo tipo, il percorso LARS soddisfa l'@eq:rgl-kkt per ogni $\lambda$, quindi è una soluzione del lasso. Dove il punto di minimo del lasso è unico, i due percorsi coincidono.
:::
