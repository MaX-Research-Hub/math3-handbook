---
title: "Il modello lineare normale: Gauss-Markov e Cochran"
source: content/P2-statistics/12-normal-linear-model/index.md
source_hash: "abb70e25"
translator: agent
reviewed_by: ""
---

Il Capitolo 10 ha sottoposto a test un coefficiente alla volta con una statistica $t$. Molte domande nelle scienze riguardano più coefficienti insieme. Serve una curva, oppure basta una retta? Quattro fertilizzanti danno la stessa resa media? Un modello con dieci regressori spiega più di un modello con tre? Ogni domanda confronta un modello piccolo con uno più grande che lo contiene. La @fig:nlm-opening mostra il confronto in $\mathbb{R}^3$. Il vettore dei dati $\mathbf{y}$ viene proiettato sul piano del modello più grande e sulla retta del modello più piccolo. I due residui e la differenza tra le due stime formano un triangolo rettangolo.

::: figure fig:nlm-opening {fig=p2-nlm-opening width=1}
I dati $\mathbf{y} = (1, 3, 2)$ in $\mathbb{R}^3$, il piano $L$ generato da $\mathbf{1}$ e $\mathbf{x} = (1, 2, 3)$, e la retta $L_0$ di $\mathbf{1}$. La stima nel piano è $\hat{\mathbf{y}} = (1.5, 2, 2.5)$ e la stima sulla retta è $\hat{\mathbf{y}}_0 = (2, 2, 2)$. I residui hanno quadrati delle lunghezze $\operatorname{RSS} = 1.5$ e $\operatorname{RSS}_0 = 2$, e il cateto $\hat{\mathbf{y}} - \hat{\mathbf{y}}_0$ ha quadrato della lunghezza $0.5 = 2 - 1.5$.
:::

La statistica $F$ confronta i due quadrati delle lunghezze, ognuno diviso per il numero di direzioni libere. Quando gli errori sono normali e il modello più piccolo è vero, la legge di questo rapporto è esatta, per ogni dimensione del campione. La dimostrazione si basa su due teoremi. Il teorema di Gauss-Markov dice che i minimi quadrati danno i migliori stimatori lineari non distorti, senza nessuna ipotesi di normalità. Il teorema di Cochran scompone una somma dei quadrati di variabili normali in parti chi-quadrato indipendenti, e la legge $F$ segue subito.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere il modello lineare normale, trovare i suoi stimatori di massima verosimiglianza e spiegare perché lo stimatore $\frac{\operatorname{RSS}}{n}$ di $\sigma^2$ è distorto;
- decidere se una funzione lineare dei coefficienti è stimabile e trovare tutti i suoi stimatori lineari non distorti;
- dimostrare il teorema di Gauss-Markov nella forma scalare e nella forma matriciale, e spiegare perché la regressione ridge non lo contraddice;
- adattare un modello con errori correlati o di varianze diverse con i minimi quadrati generalizzati o pesati, e dimostrare il teorema di Aitken con la sbiancamento;
- trovare la legge di una forma quadratica in un vettore normale, dimostrare il teorema di Cochran e usare la legge chi-quadrato non centrale;
- ricavare il test $F$ esatto per un'ipotesi lineare, calcolare la sua potenza e mostrare che coincide con il test del rapporto di verosimiglianza;
- disegnare un'ellisse di confidenza per due coefficienti e usare gli intervalli di Scheffé e la fascia di Working-Hotelling;
- indicare quali risultati richiedono la normalità e usare errori standard sandwich quando le varianze sono disuguali;
- calcolare test $F$, adattamenti dei minimi quadrati generalizzati ed ellissi di confidenza in Go.

## Prerequisiti

Da A1 servono le matrici di proiezione (@def:orthogonal-projection, @prop:orth-projection-matrix), il rango e la traccia (@def:rank, @def:trace) e le forme quadratiche (@def:quadratic-form). Servono anche il teorema spettrale (@thm:spectral-real), le matrici definite positive e semidefinite (@def:positive-definite, @def:positive-semidefinite), la fattorizzazione di Cholesky (@thm:cholesky) e la disuguaglianza di Cauchy e Schwarz (@thm:cauchy-schwarz). Da A2 servono le somme dirette (@thm:inv-direct-sum-many) e la radice quadrata di un operatore positivo (@thm:spec-square-root). Da P1 servono le funzioni generatrici dei momenti (@thm:mgf-uniqueness). Dal Capitolo 2 servono i vettori normali e le loro proiezioni (@thm:sdist-mvn-affine, @thm:sdist-mvn-independence, @prop:sdist-orthogonal-invariance, @cor:sdist-independent-projections, @thm:sdist-projection-chi-squared) e la legge $F$ (@def:sdist-f). Dai Capitoli 4 e 6 servono la massima verosimiglianza (@def:mle-mle) e il test del rapporto di verosimiglianza (@def:hyt-lrt). Dal Capitolo 10 serve il modello lineare, lo stimatore dei minimi quadrati e i suoi momenti (@def:ols-linear-model, @thm:ols-estimator-formula, @thm:ols-moments, @thm:ols-normal-inference).
