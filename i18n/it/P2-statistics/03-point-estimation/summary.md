---
title: Riepilogo
source: content/P2-statistics/03-point-estimation/summary.md
source_hash: "6ab29d24"
translator: agent
reviewed_by: ""
---

- Un modello statistico è una famiglia $\{P_\theta : \theta \in \Theta\}$ di leggi per i dati (@def:pest-model). È identificabile quando parametri diversi danno leggi diverse (@def:pest-identifiable). Ogni risultato su uno stimatore vale solo nell'ambito del modello (@pit:pest-model-assumption).
- Uno stimatore è una statistica $T = t(X)$ che stima $g(\theta)$ (@def:pest-estimator). La sua distorsione è $E_\theta T - g(\theta)$, ed è non distorto quando la distorsione è 0 per ogni $\theta$ (@def:pest-bias).
- L'errore quadratico medio è la varianza più la distorsione al quadrato (@def:pest-mse, @thm:pest-bias-variance). Per un campione normale lo stimatore distorto $\hat\sigma_n^2$ batte il non distorto $S_n^2$ (@prop:pest-s2-mse). Per i numeri di serie il massimo batte la media (@prop:pest-uniform-max). La simulazione misura tutti e due gli errori quando non esiste una formula (@alg:pest-mse).
- Uno stimatore è consistente quando converge in probabilità a $g(\theta)$ per ogni $P_\theta$ (@def:pest-consistent). Basta che l'errore quadratico medio tenda a 0 (@prop:pest-mse-consistent), e le funzioni continue conservano la consistenza (@lem:pest-continuous-map).
- Il metodo dei momenti uguaglia i momenti del modello con i momenti campionari (@def:pest-method-of-moments). È fortemente consistente quando l'applicazione dei momenti ha un'inversa continua (@thm:pest-moments-consistent).
- Una statistica è sufficiente quando la legge condizionata dei dati, data la statistica, non dipende da $\theta$ (@def:pest-sufficient). Il teorema di fattorizzazione individua le statistiche sufficienti (@thm:pest-factorization), e le famiglie esponenziali hanno somme come statistiche sufficienti (@def:pest-exponential-family, @prop:pest-expfam-sufficient).
- Condizionare rispetto a una statistica sufficiente mantiene la distorsione e non aumenta l'errore (@thm:pest-rao-blackwell). Una funzione non distorta di una statistica sufficiente completa è lo stimatore non distorto a varianza minima (@def:pest-complete, @thm:pest-lehmann-scheffe).
- Le curve d'errore si incontrano, quindi nessuno stimatore è il migliore per ogni $\theta$. L'efficienza relativa confronta due stimatori con i loro errori, e la mediana batte la media per code pesanti (@prop:pest-median-efficiency).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{\theta}$ | uno stimatore del parametro $\theta$ | @sec:pest-estimators |
| $b_T(\theta)$ | la distorsione $E_\theta T - g(\theta)$ dello stimatore $T$ | @sec:pest-estimators |
| $\operatorname{MSE}_T(\theta)$ | l'errore quadratico medio $E_\theta (T - g(\theta))^2$ dello stimatore $T$ | @sec:pest-estimators |
