---
title: "Il teorema di Bayes e il test medico"
source: content/S21-counting-and-probability/10-bayes-rule/index.md
source_hash: "16ceca97"
translator: agent
reviewed_by: ""
---

Una malattia colpisce 1 persona su 100. Un test per rilevarla individua il 90% delle persone malate e dà un allarme errato nel 5% delle persone sane. Il tuo test è positivo. Qual è la probabilità che tu abbia la malattia? La risposta 90% sembra naturale. La risposta vera è circa il 15%.

::: figure fig:bay-opening {fig=s21-bay-opening width=0.9}
I 585 risultati positivi tra 10 000 persone sottoposte a test. Solo 90 provengono da persone malate. Gli altri 495 provengono da persone sane.
:::

La @fig:bay-opening mostra perché. In un gruppo di 10 000 persone, 100 hanno la malattia e il test ne individua 90. Ma 9900 persone sono sane, e il 5% di queste sono 495 persone. Quindi i risultati positivi dei sani sono più di cinque volte quelli dei malati. Questo capitolo rende preciso il conteggio, lo trasforma in una formula, il teorema di Bayes, e usa il teorema per imparare dai risultati.

::: note {for=teachers}
La @sec:bay-test svolge l'intero calcolo con una tabella di 10 000 persone e numeri interi, prima di qualsiasi formula. Per gli studenti è più facile seguire un conteggio di persone che un rapporto di probabilità condizionate, e il conteggio mostra il ruolo della prevalenza. La @sec:bay-rule scrive il conteggio come teorema di Bayes e mostra come la risposta dipenda dalla prevalenza. La @sec:bay-causes tratta diverse cause, con il problema delle tre porte. La @sec:bay-update ripete il teorema per un secondo test e introduce la quota (odds). L'errore tipico è confondere $P(\text{positivo} \mid \text{malato})$ con $P(\text{malato} \mid \text{positivo})$, come nel @pit:cnd-prosecutor.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. descrivere un test mediante la sua sensibilità e la sua specificità, e un gruppo mediante la sua prevalenza;
2. compilare una tabella di 10 000 persone per un test, e ricavarne la probabilità della malattia dato il risultato;
3. enunciare e dimostrare il teorema di Bayes, e usarlo con due o più cause;
4. spiegare perché un risultato positivo per una malattia rara è spesso un falso positivo;
5. aggiornare una probabilità dopo ogni nuovo risultato, e fare lo stesso con la quota.

## Che cosa ti serve

Dal Capitolo 8 ti servono la probabilità [[conditional-probability-school|condizionata]], la [[multiplication-rule-probability|regola del prodotto]], la [[total-probability-school|formula della probabilità totale]] (@thm:cnd-total) e l'inversione del @thm:cnd-swap. Dal Capitolo 9 ti servono gli eventi [[independent-events-school|indipendenti]].
