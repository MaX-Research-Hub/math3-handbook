---
title: Riepilogo
source: content/C5-data-analysis/05-classification/summary.md
source_hash: "b42cd1b4"
translator: agent
reviewed_by: ""
---

- Un classificatore assegna una classe a partire dalle misurazioni. I suoi errori su un insieme di prova, ordinati in una matrice di confusione, lo misurano (@sec:clf-opening).
- Il classificatore di Bayes sceglie la classe con la legge a posteriori più grande e ha il tasso di errore più basso, l'errore di Bayes (@thm:clf-bayes-optimal). Costi non uniformi spostano la soglia a $c_0 / (c_0 + c_1)$ (@prop:clf-cost-threshold).
- Classi gaussiane con covarianza comune danno confini lineari (@thm:clf-lda-linear). LDA e QDA inseriscono le stime nella formula di Bayes (@def:clf-lda, @alg:clf-lda).
- Le direzioni di Fisher risolvono $B w = \lambda S_W w$, con al più $K - 1$ autovalori positivi (@thm:clf-fisher). Per due classi danno la normale dell'LDA (@prop:clf-fisher-lda).
- Il modello di regressione logistica rende lineare il logaritmo della quota (@def:clf-logistic-model). La sua log-verosimiglianza è concava con hessiana $-X^T W X$ (@prop:clf-concave) e il suo punto di massimo esiste esattamente quando le classi non sono separate (@thm:clf-logistic-existence).
- Il metodo di Newton per il modello logistico è l'IRLS e converge in modo quadratico (@thm:clf-irls-newton, @alg:clf-irls). Il suo primo passo da $\beta = 0$ ha già la direzione dell'LDA (@prop:clf-first-step). Una penalizzazione ridge dà una stima unica per classi separate. Il modello multinomiale usa la funzione softmax e la sua hessiana (@def:clf-softmax, @prop:clf-softmax-hessian, @alg:clf-softmax-newton).
- Il classificatore k-NN vota tra i punti di addestramento più vicini (@def:clf-knn, @alg:clf-knn). Nel limite, l'errore del 1-NN è al più il doppio dell'errore di Bayes (@prop:clf-cover-hart). La scala delle variabili cambia le distanze.
- La curva ROC mostra la sensibilità rispetto al tasso di falsi positivi per tutte le soglie e la sua area è la probabilità che un positivo ottenga un punteggio superiore a un negativo (@def:clf-roc, @thm:clf-auc).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\pi_k$ | la probabilità a priori della classe $k$ | @sec:clf-bayes |
| $p_k(x)$ | la probabilità a posteriori della classe $k$ in $x$ | @sec:clf-bayes |
| $R^*$ | l'errore di Bayes, il tasso di errore del classificatore di Bayes | @sec:clf-bayes |
| $\sigma(t)$ | la funzione logistica $1 / (1 + e^{-t})$ | @sec:clf-logistic |
| $\operatorname{softmax}(\eta)$ | la funzione softmax di un vettore, con le componenti $e^{\eta_k}$ divise per la loro somma | @sec:clf-irls |
