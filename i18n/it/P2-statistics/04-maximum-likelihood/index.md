---
title: "Massima verosimiglianza"
source: content/P2-statistics/04-maximum-likelihood/index.md
source_hash: "d953c9fa"
translator: agent
reviewed_by: ""
---

Minh pianta 20 semi di un nuovo tipo di riso e 7 germogliano. Qual è il tasso di germinazione $p$? Prima dell'esperimento, il numero $X$ di semi che germogliano ha legge binomiale, con probabilità $\binom{20}{7} p^7 (1-p)^{13}$ per il valore 7. Dopo l'esperimento, il 7 è fisso e $p$ è ignoto. Leggi la stessa formula come funzione di $p$. La @fig:mle-opening la rappresenta. Vale 0 in $p = 0$ e in $p = 1$, dove i dati sono impossibili, e raggiunge il suo massimo in $p = 0.35$. Il valore $0.35$ è il tasso che rende il risultato osservato più probabile.

::: figure fig:mle-opening {fig=p2-mle-opening width=1}
La probabilità $L(p) = \binom{20}{7} p^7 (1 - p)^{13}$ di 7 germinazioni su 20 prove, letta come funzione del tasso ignoto $p$. Raggiunge il suo massimo in $\hat p = \frac{7}{20} = 0.35$, con valore $0.1844$.
:::

Questo capitolo trasforma quell'idea in un metodo generale. La verosimiglianza è la probabilità o la densità dei dati osservati, letta come funzione del parametro. Lo stimatore di massima verosimiglianza è il punto in cui la verosimiglianza è massima. Il metodo non richiede nessuna trovata: si applica a ogni modello che ammette una densità e, nei modelli semplici, dà la stessa risposta del buon senso.

La seconda metà del capitolo spiega perché il metodo funziona. Il punteggio e l'informazione di Fisher misurano quanto rapidamente la verosimiglianza varia con il parametro. La disuguaglianza di Cramér e Rao dice che nessuno stimatore non distorto ha varianza inferiore all'inverso dell'informazione. Con l'aumentare del campione, lo stimatore di massima verosimiglianza converge al valore vero, la sua legge è approssimativamente normale e la sua varianza si avvicina a tale limite. Le ultime due sezioni calcolano lo stimatore con il metodo di Newton quando non esiste una formula chiusa, e ne calcolano l'errore standard.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere la verosimiglianza e la log-verosimiglianza di un modello, e trovare lo stimatore di massima verosimiglianza con il calcolo differenziale o su un bordo;
- usare l'invarianza dello stimatore per stimare una funzione del parametro;
- calcolare il punteggio e l'informazione di Fisher, e dimostrare l'identità tra le due forme dell'informazione;
- dimostrare la disuguaglianza di Cramér e Rao, e stabilire se uno stimatore non distorto la raggiunge;
- spiegare la consistenza con la divergenza di Kullback-Leibler, e dimostrare la disuguaglianza di Gibbs;
- enunciare e dimostrare la normalità asintotica dello stimatore, e usarla per calcolare un errore standard;
- calcolare lo stimatore con il metodo di Newton e con lo scoring di Fisher, in Go, e riconoscere un massimo locale che non è globale;
- costruire la verosimiglianza di profilo di un parametro quando il modello ne contiene altri.

## Prerequisiti

Da P1 servono le leggi classiche (@def:bernoulli, @def:binomial, @def:poisson, @def:normal-law, @def:exponential-law, @def:uniform-law, @def:gamma-law, @def:cauchy-law). Servono inoltre la disuguaglianza di Jensen (@thm:jensen), la disuguaglianza di Cauchy-Schwarz per i valori attesi (@thm:cauchy-schwarz-expectation), le leggi dei grandi numeri (@thm:weak-law, @thm:strong-law), il teorema del limite centrale (@thm:clt) e i modi di convergenza (@def:convergence-in-probability, @def:convergence-in-distribution). Da N1 servono il teorema di Taylor (@thm:taylor-lagrange), il metodo di Newton (@def:newton-iteration, @thm:newton-quadratic), la funzione gamma (@def:gamma-function) e la derivazione sotto il segno di integrale (@lem:tech-differentiate-under). Da N2 servono l'hessiana e il criterio della derivata seconda (@def:hessian, @thm:second-derivative-test-rn). Dal Capitolo 3 servono i modelli statistici, gli stimatori, la consistenza, la sufficienza e le famiglie esponenziali (@def:pest-model, @def:pest-estimator, @def:pest-consistent, @thm:pest-factorization, @def:pest-exponential-family, @prop:pest-expfam-moments). Dal Capitolo 2 servono il teorema di Slutsky (@thm:sdist-slutsky) e il metodo delta (@prop:sdist-delta-method).
