---
title: Riepilogo
source: content/P2-statistics/04-maximum-likelihood/summary.md
source_hash: "a80967ce"
translator: agent
reviewed_by: ""
---

- La verosimiglianza è la probabilità o la densità dei dati osservati in funzione del parametro, e la log-verosimiglianza è il suo logaritmo (@def:mle-likelihood). Solo i rapporti tra verosimiglianze hanno un significato, e la verosimiglianza non è una densità rispetto a $\theta$ (@pit:mle-not-probability).
- Lo stimatore di massima verosimiglianza massimizza la verosimiglianza (@def:mle-mle). Può trovarsi su un bordo (@ex:mle-uniform), può non esistere (@pit:mle-may-not-exist) e si trasforma insieme a qualsiasi funzione del parametro (@prop:mle-invariance). In una famiglia esponenziale si trova uguagliando la media della statistica sufficiente alla sua media campionaria (@prop:mle-expfam).
- Il punteggio è la derivata della log-verosimiglianza, con media 0 nel valore vero (@def:mle-score, @prop:mle-score-mean-zero). L'informazione di Fisher è la sua varianza, pari alla curvatura media (@def:mle-fisher-information, @thm:mle-information-identity), e si somma sulle osservazioni indipendenti (@prop:mle-information-additive).
- Il limite di Cramér-Rao $\frac{g'(\theta)^2}{nI(\theta)}$ limita la varianza di ogni stimatore non distorto in un modello regolare (@thm:mle-cramer-rao). Uno stimatore che lo raggiunge è efficiente, il che impone una famiglia esponenziale (@def:mle-efficient, @cor:mle-efficiency). Senza le condizioni di regolarità il limite può non valere (@pit:mle-cr-regularity).
- La divergenza di Kullback-Leibler è non negativa, e pari a 0 solo per leggi uguali (@def:mle-kl, @thm:mle-gibbs). La log-verosimiglianza media converge a una funzione con il suo massimo nel valore vero, quindi l'MLE è consistente: per uno spazio dei parametri finito (@prop:mle-consistency-finite) e per una log-verosimiglianza concava (@thm:mle-consistency).
- In un modello regolare, $\sqrt n(\hat\theta_n - \theta_0)$ tende a $\mathcal N(0, \frac{1}{I(\theta_0)})$ (@def:mle-asymptotic-normal, @thm:mle-asymptotic-normal). Il limite normale può essere approssimato male nelle code (@pit:mle-asymptotic-tails).
- Il metodo di Newton e lo scoring di Fisher calcolano l'MLE quando non esiste una formula chiusa (@alg:mle-newton); in una famiglia esponenziale coincidono (@prop:mle-fisher-scoring). Una radice del punteggio può essere un massimo locale che non è globale (@ex:mle-cauchy, @pit:mle-local-maximum).
- L'errore standard è $\frac{1}{\sqrt{I_n(\hat\theta)}}$ oppure $\frac{1}{\sqrt{J_n(\hat\theta)}}$, con l'informazione osservata $J_n$ (@def:mle-observed-information). La verosimiglianza di profilo tiene conto dei parametri di disturbo e dà intervalli che seguono l'asimmetria della verosimiglianza (@def:mle-profile).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L_n(\theta)$ | la verosimiglianza di un campione di dimensione $n$, la densità o funzione di massa congiunta dei dati in funzione del parametro | @sec:mle-likelihood |
| $\ell_n(\theta)$ | la log-verosimiglianza di un campione di dimensione $n$, il logaritmo della verosimiglianza | @sec:mle-likelihood |
| $S_n(\theta)$ | il punteggio di un campione di dimensione $n$, la derivata della log-verosimiglianza rispetto al parametro | @sec:mle-information |
| $I(\theta)$ | l'informazione di Fisher di una singola osservazione, la varianza del suo punteggio | @sec:mle-information |
| $I_n(\theta)$ | l'informazione di Fisher di un campione di dimensione $n$, $n$ volte l'informazione di una singola osservazione | @sec:mle-information |
| $D(f \,\|\, g)$ | la divergenza di Kullback-Leibler di una densità o funzione di massa $g$ da $f$ | @sec:mle-consistency |
| $J_n(\theta)$ | l'informazione osservata di un campione di dimensione $n$, meno la derivata seconda della log-verosimiglianza | @sec:mle-standard-errors |
| $\ell_p(\psi)$ | la log-verosimiglianza di profilo di un parametro, la log-verosimiglianza massima rispetto agli altri parametri | @sec:mle-standard-errors |
