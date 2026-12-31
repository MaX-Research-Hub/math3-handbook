---
title: Riepilogo
source: content/P1-probability/02-conditional-probability/summary.md
source_hash: "1738ca29"
translator: agent
reviewed_by: ""
---

- Per un evento $B$ con $\mathbb{P}(B) > 0$, la probabilità condizionata di $A$ dato $B$ è $\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$ (@def:conditional-probability). Come funzione di $A$, è una nuova misura di probabilità, che vive su $B$ (@thm:conditional-is-probability).
- La regola del prodotto esprime la probabilità di un'intersezione come prodotto di probabilità condizionate (@prop:cp-multiplication-rule). È la regola del diagramma ad albero.
- Per una partizione finita o numerabile $B_1, B_2, \dots$, la formula della probabilità totale dà $\mathbb{P}(A) = \sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$ (@thm:total-probability), e la formula di Bayes trasforma $\mathbb{P}(A \mid B_j)$ in $\mathbb{P}(B_j \mid A)$ (@thm:bayes).
- $\mathbb{P}(A \mid B)$ e $\mathbb{P}(B \mid A)$ rispondono a domande diverse. Un test con pochi errori può dare lo stesso soprattutto falsi allarmi quando la malattia è rara. I conteggi su 1000 persone lo rendono evidente.
- Gli eventi $A$ e $B$ sono indipendenti quando $\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$ (@def:independent-events-general). Una famiglia è mutuamente indipendente quando la regola del prodotto vale per ogni sottofamiglia finita (@def:mutually-independent). L'indipendenza a due a due è più debole (@prop:pairwise-not-mutual).
- I complementi di eventi mutuamente indipendenti sono mutuamente indipendenti (@prop:cp-independent-complements).
- Infiniti lanci indipendenti di una moneta hanno un modello (@thm:cp-coin-tossing). Nel modello la prima testa arriva dopo un numero finito di lanci con probabilità 1.
- Il limite superiore degli eventi, $\limsup A_n = \bigcap_m \bigcup_{n \ge m} A_n$, è l'evento «si verificano infiniti $A_n$» (@def:limsup-events).
- Primo lemma di Borel e Cantelli: se $\sum \mathbb{P}(A_n) < \infty$, allora $\mathbb{P}(\limsup A_n) = 0$ (@thm:borel-cantelli-first). Secondo lemma: se gli $A_n$ sono mutuamente indipendenti e $\sum \mathbb{P}(A_n) = \infty$, allora $\mathbb{P}(\limsup A_n) = 1$ (@thm:borel-cantelli-second).
- I problemi delle tre porte, dei due figli e del pubblico ministero hanno una risposta solo dopo che si è scritto il modello. Il modo in cui veniamo a sapere un fatto fa parte del modello.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{P}(A \mid B)$ | la probabilità condizionata di $A$ dato $B$ | @sec:cp-conditioning |
| $\limsup_{n \to \infty} A_n$ | il limite superiore degli eventi $A_n$, l'evento «se ne verificano infiniti» | @sec:cp-borel-cantelli |
