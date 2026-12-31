---
title: "Test di ipotesi e valori p"
source: content/P2-statistics/06-hypothesis-tests/index.md
source_hash: "1101d248"
translator: agent
reviewed_by: ""
---

Nello studio del sonno di Student, i dieci pazienti hanno dormito in media 1.58 ore in più con il secondo farmaco rispetto al primo (@ex:desc-sleep-data). Il Capitolo 5 ha trasformato questa media nell'intervallo $[0.70, 2.46]$ ore. Un medico può porre una domanda più ristretta: c'è davvero un effetto, oppure il caso può produrre un guadagno medio di 1.58 ore quando i due farmaci agiscono allo stesso modo? Un test di ipotesi risponde a questa domanda con una regola fissata prima di vedere i dati.

::: figure fig:hyt-opening {fig=p2-hyt-opening width=1}
La legge di una statistica del test $Z$ sotto l'ipotesi nulla, $\mathcal N(0, 1)$, e sotto un'alternativa, $\mathcal N(2.5, 1)$. Il test rifiuta l'ipotesi nulla quando $Z > 1.645$. L'area scura 0.05 è la probabilità di rifiutare un'ipotesi nulla vera; l'area chiara 0.196 è la probabilità di non rilevare l'alternativa.
:::

Un test rifiuta l'ipotesi nulla quando i dati cadono in una regione poco probabile sotto di essa. Può sbagliare in due modi, e la @fig:hyt-opening mostra tutti e due come aree. Questo capitolo tiene piccola un'area e rende l'altra la più piccola possibile.

S22 ha usato i test come metodo scolastico. Questo capitolo dimostra i fatti su cui il metodo si fonda. Perché il valore p è uniforme quando l'ipotesi nulla è vera? Perché il test $t$ è il test giusto per una media normale? Da dove viene il numero di gradi di libertà di un test chi-quadrato?

Il capitolo inizia con le parti di un test e i suoi due errori (@sec:hyt-logic) e con i valori p (@sec:hyt-p-values). Il lemma di Neyman-Pearson trova il miglior test di una legge contro un'altra (@sec:hyt-neyman-pearson), e il rapporto di verosimiglianza monotono lo estende alle ipotesi unilaterali (@sec:hyt-ump). Seguono i test per dati normali (@sec:hyt-t-tests). Per altri modelli il rapporto di verosimiglianza dà un test, con una legge limite chi-quadrato (@sec:hyt-likelihood-ratio); i test di Pearson per conteggi ne sono un caso particolare (@sec:hyt-chi-squared). L'ultima sezione collega i test agli intervalli del Capitolo 5 e tratta molti test insieme (@sec:hyt-duality).

## Obiettivi

Dopo questo capitolo potrai:

- enunciare l'ipotesi nulla e l'alternativa di un problema, e determinare l'ampiezza e la funzione di potenza di un test;
- calcolare un valore p, e dire cosa misura e cosa non misura;
- dimostrare il lemma di Neyman-Pearson, e usare un rapporto di verosimiglianza monotono per trovare il test UMP di un'ipotesi unilaterale;
- eseguire i test $t$ per un campione, per dati accoppiati e per due campioni, il test di Welch e il test $F$, e calcolare la potenza del test $t$ in Go;
- costruire un test con il rapporto di verosimiglianza, e usare il teorema di Wilks per determinarne il livello approssimato;
- verificare l'adattamento di un modello e l'indipendenza di due fattori con la statistica di Pearson;
- trasformare un test in un insieme di confidenza e viceversa, e controllare la probabilità di una rifiuto falso tra molti test con la procedura di Holm.

## Prerequisiti

Ti servono le leggi binomiale, di Poisson e normale (@def:binomial, @def:poisson, @def:normal-law) e la funzione di ripartizione e la trasformazione dei quantili (@def:distribution-function, @thm:quantile-transform). Ti servono anche la maggiorazione dell'unione (@thm:union-bound), il teorema del limite centrale (@thm:clt) e la statistica chi-quadrato di una tabella di conteggi (@def:sim-chi-squared). Tutto questo proviene da P1. Dal Capitolo 1 ti servono i dati sul sonno (@ex:desc-sleep-pairs). Dal Capitolo 2 ti servono le leggi di un campione normale (@thm:sdist-normal-sample, @cor:sdist-t-normal-sample), le leggi $t$ e $F$ (@def:sdist-t, @def:sdist-f) e il teorema di Slutsky (@thm:sdist-slutsky). Dal Capitolo 3 ti servono le famiglie esponenziali (@def:pest-exponential-family). Dal Capitolo 4 ti servono la verosimiglianza e la legge asintotica dello stimatore di massima verosimiglianza (@def:mle-likelihood, @thm:mle-asymptotic-normal). Dal Capitolo 5 ti servono i pivot e gli intervalli a due campioni (@thm:cint-pivot-interval, @thm:cint-two-sample-t, @prop:cint-welch) e l'intervallo di verosimiglianza (@prop:cint-likelihood-asymptotic). I punti $z_\alpha$, $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ e $F_{m,n,\alpha}$ si trovano nelle tavole in fondo al volume (@sec:p2-tables).
