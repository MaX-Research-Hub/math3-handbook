---
title: Riepilogo
source: content/C5-data-analysis/06-model-selection/summary.md
source_hash: "992db3e3"
translator: agent
reviewed_by: ""
---

- L'errore di addestramento di un adattamento è la sua perdita media sui dati stessi (@def:msel-training-error), mentre l'errore di prova è la sua perdita media su una nuova estrazione (@def:msel-test-error). Su 50 automobili di addestramento l'errore di addestramento dei polinomi scende da 25.4 a 17.2. L'errore di prova su 342 automobili è minimo al grado 2, 19.1, e poi cresce rapidamente. Un adattamento che segue il rumore è in sovradattamento.
- In un punto, l'errore di prova atteso è la somma del rumore, del quadrato della distorsione e della varianza (@thm:msel-bias-variance). Per un lisciatore lineare entrambi i termini hanno una forma chiusa (@eq:msel-smoother-bv), e per l'adattamento dei $k$ primi vicini la varianza è $\sigma^2/k$ (@prop:msel-knn-bias-variance).
- Per un disegno fisso, l'ottimismo atteso dell'errore di addestramento è $\frac2n \sum_i \operatorname{Cov}(\hat y_i, y_i)$ (@thm:msel-optimism), e $2\sigma^2 \operatorname{tr}(S)/n$ per un lisciatore lineare $\hat y = Sy$ (@prop:msel-smoother-optimism). Il $C_p$ di Mallows aggiunge questo all'errore di addestramento (@def:msel-cp) ed è non distorto per l'errore interno al campione (@thm:msel-cp-unbiased).
- L'AIC aggiunge $2p$ a $-2\ell(\hat\theta)$ e stima la perdita attesa di Kullback-Leibler (@def:msel-aic, @thm:msel-aic). Il BIC aggiunge $p \log n$ e approssima la log-verosimiglianza marginale (@def:msel-bic). In una famiglia annidata il BIC individua il modello vero con probabilità tendente a 1, mentre l'AIC no (@thm:msel-bic-consistent). Sulle automobili l'AIC sceglie il grado 7 e il BIC il grado 2.
- La validazione incrociata a $k$ blocchi esegue $k$ adattamenti, escludendo ogni volta un blocco (@def:msel-kfold, @alg:msel-kfold). Per i minimi quadrati con una penalizzazione quadratica, il residuo leave-one-out è $(y_i - \hat y_i)/(1 - S_{ii})$ (@thm:msel-smoother-loocv, @alg:msel-loocv-smoother), ma non per i primi vicini. La GCV sostituisce ogni $S_{ii}$ con la loro media (@def:msel-gcv, @alg:msel-gcv).
- La regola di un errore standard sceglie il modello più semplice entro un errore standard dal minimo degli errori di validazione incrociata. Per il lasso sui vini mantiene sette misurazioni, con errore di prova 0.434.
- Le scelte fatte su tutte le righe prima della validazione incrociata rendono disonesta la sua stima: su rumore puro con 1000 caratteristiche la stima scende a 0.010 mentre l'errore vero è 1/2. La validazione incrociata annidata stima l'errore di una procedura che include la scelta. L'ordine temporale e i gruppi richiedono blocchi che li rispettino.
- Un campione bootstrap contiene una data riga con probabilità $1 - (1 - 1/n)^n \to 0.632$ (@prop:msel-bootstrap-distinct), quindi la stima bootstrap semplice dell'errore di previsione è troppo piccola. Il bootstrap leave-one-out e lo stimatore .632 la correggono e, sui vini, coincidono con la validazione incrociata.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{\operatorname{err}}$ | l'errore di addestramento | @sec:msel-opening |
| $\operatorname{Err}_{\mathcal T}$, $\operatorname{Err}$ | l'errore di prova dati i dati di addestramento $\mathcal T$, e la sua media | @sec:msel-opening |
| $N_k(x_0)$ | i $k$ punti del disegno più vicini a $x_0$ | @sec:msel-bias-variance |
| $\operatorname{Err}_{\text{in}}$ | l'errore interno al campione | @sec:msel-optimism |
| $\omega$ | l'ottimismo atteso dell'errore di addestramento | @sec:msel-optimism |
| $S$ | la matrice del lisciatore, con $\hat y = Sy$ | @sec:msel-optimism |
| $C_p$ | il $C_p$ di Mallows | @sec:msel-optimism |
| $\operatorname{AIC}$, $\operatorname{BIC}$ | il criterio di informazione di Akaike e quello bayesiano | @sec:msel-criteria |
| $\kappa(i)$ | il blocco della riga $i$ | @sec:msel-cv |
| $\operatorname{CV}$, $\operatorname{GCV}$ | l'errore di validazione incrociata e quello di validazione incrociata generalizzata | @sec:msel-cv |
| $\widehat{\operatorname{Err}}^{(1)}$, $\widehat{\operatorname{Err}}^{(.632)}$ | la stima bootstrap leave-one-out e la stima .632 | @sec:msel-bootstrap |
