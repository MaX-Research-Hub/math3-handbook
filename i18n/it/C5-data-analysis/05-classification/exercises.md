---
title: Esercizi
source: content/C5-data-analysis/05-classification/exercises.md
source_hash: "d458d121"
translator: agent
reviewed_by: ""
---

::: exercise exr:clf-bayes-1d {level=1}
La classe 0 è normale con media $a$ e la classe 1 è normale con media $b > a$, entrambe con varianza $s^2$, e le probabilità a priori sono uguali. Trova il classificatore di Bayes e dimostra che $R^* = \Phi(-(b - a) / (2 s))$.
:::

::: exercise exr:clf-logit {level=1}
Trova il logit $\log (p / (1 - p))$ di $p = 0.1$, $0.5$ e $0.99$. Dimostra che il logit è l'inversa della funzione logistica $\sigma$, e che $\sigma(-t) = 1 - \sigma(t)$.
:::

::: exercise exr:clf-sens-spec {level=1}
Dalla matrice di confusione della @sec:clf-opening, trova la sensibilità, la specificità e il tasso di errore della regola a soglia. Quale numero interesserebbe di più un paziente con un tumore benigno?
:::

::: exercise exr:clf-penguins-two {level=1 compute=true}
Mantieni i pinguini Adelie e Chinstrap e la loro lunghezza e profondità del becco. Adatta l'LDA e il modello logistico, disegna entrambi i confini sui punti e conta gli errori di addestramento di ciascuno.
:::

::: exercise exr:clf-cost-matrix {level=2}
Sia $C_{kl} \ge 0$ il costo di assegnare alla classe $l$ un punto della classe $k$, con $C_{kk} = 0$. Dimostra che il costo atteso minimo si ottiene assegnando a $x$ la classe $l$ che minimizza $\sum_k C_{kl} \, p_k(x)$. Dimostra che questo dà la @prop:clf-cost-threshold per $K = 2$.
:::

::: exercise exr:clf-concave {level=2}
Dimostra il viceversa della @prop:clf-concave: se $X$ non ha rango massimo per colonne, allora $\ell$ non è strettamente concava. Come appaiono i punti di massimo in tal caso, se esiste uno?
:::

::: exercise exr:clf-softmax-hessian {level=2}
Dimostra la @prop:clf-softmax-hessian. Per la semidefinitività, mostra che per un punto la matrice $\operatorname{diag}(p) - p p^T$ è la matrice di covarianza di un vettore aleatorio unitario $e_Y$ con $P(Y = k) = p_k$.
:::

::: exercise exr:clf-first-step-midpoint {level=2}
Nella @prop:clf-first-step, supponi che le due classi abbiano dimensioni uguali, $n_0 = n_1$. Dimostra che la regola del primo passo IRLS da $\beta = 0$ assegna $x$ alla classe 1 esattamente quando lo fa l'LDA.
:::

::: exercise exr:clf-auc-small {level=2}
Cinque positivi hanno punteggi 0.9, 0.8, 0.6, 0.6, 0.3 e quattro negativi hanno 0.7, 0.6, 0.2, 0.1. Disegna la curva ROC e trova l'AUC sia con l'@alg:clf-roc sia contando le coppie.
:::

::: exercise exr:clf-digits-k {level=2 compute=true}
Sulle cifre con la suddivisione della @sec:clf-irls, trova gli errori di prova del k-NN per $k = 1, \dots, 15$. Poi standardizza ogni pixel con le medie e le deviazioni standard dell'addestramento, escludendo i pixel costanti, e ripeti. Perché la standardizzazione non aiuta qui?
:::

::: exercise exr:clf-ridge-path {level=2 compute=true}
Adatta il modello logistico penalizzato @eq:clf-ridge su tutte le 30 misurazioni dei tumori di addestramento per $\lambda = 10^{-3}, 10^{-2}, \dots, 10^{2}$. Traccia $|\beta|$, il numero di passi IRLS e gli errori di prova in funzione di $\lambda$.
:::

::: exercise exr:clf-lean-sigmoid {level=2 lean=true}
In Lean con Mathlib, dimostra che la funzione logistica soddisfa $\sigma(-x) = 1 - \sigma(x)$. Mathlib definisce `Real.sigmoid x = (1 + exp (-x))⁻¹`.

```lean
import Mathlib.Analysis.SpecialFunctions.Sigmoid

theorem clf_sigmoid_neg (x : ℝ) : Real.sigmoid (-x) = 1 - Real.sigmoid x := by
  sorry
```
:::

::: lean exr:clf-lean-sigmoid
:::

::: exercise exr:clf-tumour-four {level=2 compute=true}
Con le 10 misurazioni medie e la suddivisione della @sec:clf-opening, calcola gli errori di prova di LDA, QDA, del modello logistico e del 5-NN. Poi ripeti con tutte le 30 misurazioni, con il modello logistico penalizzato con $\lambda = 1$.
:::

::: exercise exr:clf-excess-risk {level=3}
Per due classi, mostra che ogni classificatore $g$ soddisfa $R(g) - R^* = E\big[ |2 p(X) - 1| \, \mathbf{1}\{g(X) \ne g^*(X)\} \big]$. Deduci che se $\hat p$ stima $p$ e $g$ sceglie la classe 1 quando $\hat p > 1/2$, allora $R(g) - R^* \le 2 E |\hat p(X) - p(X)|$.
:::

::: exercise exr:clf-fisher-nearest-mean {level=3}
Riscala le direzioni del @thm:clf-fisher in modo che $w_j^T S_W w_j = 1$. Mostra che $S_W^{-1} = \sum_j w_j w_j^T$, e che $w_j^T \hat\mu_k$ è lo stesso per tutti i $k$ quando $\lambda_j = 0$. Deduci che l'LDA con probabilità a priori uguali assegna a $x$ la classe la cui media è più vicina nelle prime $K - 1$ coordinate discriminanti.
:::

::: exercise exr:clf-separation-limits {level=3}
Quattro punti su una retta, con un'intercetta, sono $x = -1$ e $x = 0$ nella classe 0, e $x = 0$ e $x = 1$ nella classe 1. Mostra che la separazione è quasi completa, e che $\sup \ell = -2 \log 2$ non è raggiunto. In caso di separazione completa, mostra che $\sup \ell = 0$.
:::

::: exercise exr:clf-auc-ranks {level=3}
Ordina tutti gli $n$ punteggi dal più piccolo al più grande, assegnando ai punteggi uguali la media dei loro ranghi, e sia $S_1$ la somma dei ranghi dei positivi. Mostra che l'AUC è uguale a $\big( S_1 - n_1 (n_1 + 1) / 2 \big) / (n_0 n_1)$.
:::

::: exercise exr:clf-cover-hart {level=4 source=cover1967}
Supponi il limite $R_{\mathrm{NN}} = E[2 p(X)(1 - p(X))]$ della @prop:clf-cover-hart. Dimostra le disuguaglianze $R^* \le R_{\mathrm{NN}} \le 2 R^* (1 - R^*)$ con la disuguaglianza di Jensen. Per $K$ classi il limite è $E[1 - \sum_k p_k(X)^2]$; dimostra che $R_{\mathrm{NN}} \le R^* (2 - K R^* / (K - 1))$.
:::

::: exercise exr:clf-albert-anderson {level=4 source=albert1984}
Rimuovi la condizione di rango del @thm:clf-logistic-existence. Mostra che $\ell$ ha un punto di massimo esattamente quando nessun $b$ con $X b \ne 0$ separa le classi, e che in tal caso i punti di massimo formano l'insieme $\hat\beta + \ker X$.
:::

## Approfondimenti

- Un classificatore per tumori commette 9 errori su 169. Vorresti sapere che tipo di errore commette prima di fidartene?
- Il modello logistico fornisce una probabilità. Come dovrebbe un medico spiegare a un paziente una probabilità di 0.3 di malignità?
- I tumori provengono da un unico ospedale negli anni Novanta. Che cosa potrebbe cambiare se il classificatore viene usato su tumori di un altro ospedale oggi?
