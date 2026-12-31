---
title: Note
source: content/P2-statistics/12-normal-linear-model/notes.md
source_hash: "e5ff7b42"
translator: agent
reviewed_by: ""
---

## Storia

Gauss diede due motivazioni ai minimi quadrati. Nel 1809 suppose errori normali e trovò i valori più probabili [@gauss1809]. Nella sua memoria del 1821 e del 1823 suppose solo errori non correlati di varianza uguale e dimostrò che i minimi quadrati danno gli stimatori lineari non distorti con varianza minima [@gauss1995]. Jerzy Neyman chiamò il risultato teorema di Markoff nel 1934 [@neyman1934]. Robin Plackett mise a confronto i due autori nel 1949 e scoprì che Markov non era andato oltre Gauss [@plackett1949]. Il nome Gauss-Markov, un compromesso, divenne quello comune più tardi [@miller2026g].

Alexander Aitken estese il teorema alle osservazioni correlate nel 1936 e lo scrisse in forma matriciale [@aitken1936]. Plackett dimostrò i teoremi principali dei minimi quadrati in forma matriciale nel 1950, con le formule per aggiornare lo stimatore quando si aggiungono osservazioni [@plackett1950].

Fisher scompose le somme dei quadrati nell'analisi della varianza nel suo libro del 1925 [@fisher1925]. William Cochran diede il motivo generale nel 1934, come teorema sulle forme quadratiche in variabili normali, con applicazioni all'analisi della covarianza [@cochran1934]. Holbrook Working e Harold Hotelling diedero la fascia di confidenza per un'intera retta di regressione nel 1929 [@working1929]. Henry Scheffé diede intervalli simultanei per tutti i contrasti nel 1953 [@scheffe1953]. Halbert White dimostrò nel 1980 che lo stimatore sandwich è consistente quando le varianze degli errori sono diverse [@white1980].

## Dove porta questo capitolo

Il Capitolo 11 ha usato il test $F$, la cui forma generale è dimostrata in questo capitolo, per gli esperimenti con uno o più fattori, e ha confrontato le medie dei gruppi con i contrasti. P7, *Statistica matematica*, dimostra la teoria asintotica della @prop:nlm-large-sample, e lo stimatore sandwich ritorna per i modelli lineari generalizzati e per le equazioni di stima. P15, *Statistica in alta dimensione*, tratta la regressione quando $p$ è vicino a $n$ o maggiore, dove i teoremi di questo capitolo non valgono.

## Letture consigliate

Seber e Lee (2003) trattano in modo completo il modello lineare, con forme quadratiche, test di ipotesi lineari e intervalli simultanei [@seber2003]. Rao (1973) tratta le funzioni stimabili e il teorema di Gauss-Markov nel Capitolo 4, in un quadro generale che permette anche un disegno di rango non pieno [@rao1973]. Lehmann e Casella (1998) inseriscono i minimi quadrati nella teoria della stima non distorta [@lehmann1998]. La traduzione di Stewart della memoria di Gauss (1995) permette di leggere la dimostrazione originale del teorema [@gauss1995].

## Lean

Un modulo Lean `Math3/P2/Ch12NormalLinearModel.lean` enuncierebbe il modello con la legge gaussiana reale di Mathlib `ProbabilityTheory.gaussianReal` per ogni coordinata. L'ordine sulle matrici di covarianza nel @thm:nlm-gauss-markov è `Matrix.PosSemidef` della differenza, e la condizione su $V$ nel @thm:nlm-aitken è `Matrix.PosDef`. Le condizioni $A^2 = A$ del @thm:nlm-idempotent-chi-squared e del @thm:nlm-cochran sono il predicato `IsIdempotentElem`, e il passaggio sul rango usa `Matrix.trace_mul_comm`. I cinque teoremi del capitolo, e le leggi non centrali della @def:nlm-noncentral-chi-squared, sarebbero nuovi in un modulo così.
