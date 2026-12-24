---
title: "Eventi indipendenti"
source: content/S21-counting-and-probability/09-independent-events/index.md
source_hash: "8fd5964e"
translator: agent
reviewed_by: ""
---

In una lettera del luglio 1654, Blaise Pascal raccontò a Pierre de Fermat di due scommesse di un giocatore, lo Chevalier de Méré [@fermat1679, p. 181]. La prima scommessa riguarda almeno un sei in 4 lanci di un dado. La seconda riguarda almeno un doppio sei in 24 lanci di due dadi. De Méré ragionava che le due scommesse dovevano essere ugualmente convenienti: un dado ha 6 facce e due dadi ne hanno 36, e $4 : 6 = 24 : 36$. Ma sapeva che con la prima scommessa si vince più spesso di quanto si perde, e con la seconda si perde più spesso di quanto si vince. Chi ha ragione, la proporzione o i dadi?

::: figure fig:idp-opening {fig=s21-idp-opening width=0.9}
La probabilità di almeno un sei in $n$ lanci di un dado, e di almeno un doppio sei in $n$ lanci di due dadi, da $n = 1$ a 30. La prima supera $\frac{1}{2}$ a $n = 4$, con circa 0.518. La seconda è ancora sotto $\frac{1}{2}$ a $n = 24$, con circa 0.491, e lo supera a $n = 25$.
:::

La @fig:idp-opening dà la risposta: i dadi. In quattro lanci, la probabilità di almeno un sei è circa 0.518. In 24 lanci di due dadi, la probabilità di un doppio sei è solo circa 0.491. Per trovare questi numeri moltiplichiamo: la probabilità di nessun sei in quattro lanci è $\left(\frac{5}{6}\right)^4$. Questo prodotto è corretto perché un lancio non influisce sugli altri. Questo capitolo rende precisa questa idea. Si chiama indipendenza.

::: note {for=teachers}
La @sec:idp-definition definisce l'indipendenza tramite la regola del prodotto $P(A \cap B) = P(A) \cdot P(B)$, mostra che significa $P(A \mid B) = P(A)$, e la verifica su dadi, carte e tabelle. La @sec:idp-disjoint dimostra che due eventi incompatibili con probabilità positive non sono mai indipendenti. Gli studenti confondono queste due parole più di ogni altra coppia nel volume, quindi la sezione dà esempi dei due tipi. La @sec:idp-repeat definisce prove indipendenti e risolve il problema di de Méré. La @sec:idp-systems applica la regola del prodotto a macchine in serie e in parallelo. Gli errori tipici sono moltiplicare probabilità di eventi che non sono indipendenti, e credere che una moneta «ricordi» la sua serie.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. verificare l'indipendenza di due eventi con $P(A \cap B) = P(A) \cdot P(B)$, a partire da conteggi, da probabilità o da una tabella;
2. spiegare perché l'indipendenza significa che la notizia di un evento non cambia la probabilità dell'altro;
3. dimostrare che eventi incompatibili con probabilità positive non sono indipendenti, e dare esempi dei due tipi;
4. calcolare probabilità relative a prove indipendenti, come «almeno un successo in $n$ prove»;
5. calcolare la probabilità che un sistema di componenti indipendenti in serie o in parallelo funzioni.

## Che cosa ti serve

Dal Capitolo 7 ti servono gli [[event-school|eventi]], gli eventi [[mutually-exclusive-events|incompatibili]] e la regola del complementare. Dal Capitolo 8 ti servono la [[conditional-probability-school|probabilità condizionata]] $P(A \mid B)$ e la [[multiplication-rule-probability|regola del prodotto]]. Da S13 ti serve l'idea di una [[trial|prova]] e di una [[streak|serie]] di risultati uguali.
