---
title: Note
source: content/P2-statistics/09-bootstrap/notes.md
source_hash: "e51523db"
translator: agent
reviewed_by: ""
---

## Storia

Bradley Efron introdusse il bootstrap nel 1979, in un articolo intitolato «Bootstrap methods: another look at the jackknife» [@efron1979]. L'articolo si apre con il jackknife di Quenouille e Tukey e presenta il bootstrap come un modo per capirlo: il jackknife risulta un'approssimazione lineare del bootstrap [@efron1979, p. 1]. Il suo primo esempio è la mediana. La Sezione 3 calcola esattamente la legge bootstrap della mediana campionaria, con la formula binomiale dell'@exr:boot-efron-median, per un campione di 13, e mostra che la stima jackknife della sua varianza non è consistente [@efron1979, Sezione 3]. Il nome richiama il barone di Münchhausen, che usciva dalla palude tirandosi per gli stivali (in inglese *bootstraps*) [@efron2016, Sezione 10.6].

Il jackknife è più antico. Quenouille introdusse la stima leave-one-out della distorsione e nel 1956 la estese per eliminare anche la distorsione di ordine $\frac{1}{n^2}$ [@quenouille1956]. Tukey nel 1958 vide che gli stessi calcoli stimano un errore standard e chiamò il metodo jackknife, uno strumento rozzo ma pronto per molti lavori [@efron2016, Sezione 10.6].

La teoria arrivò presto. Nel 1981 Bickel e Freedman dimostrarono che il bootstrap è asintoticamente valido per molte statistiche, tra cui le statistiche t, i processi empirici e di quantili e i funzionali di von Mises, e diedero controesempi [@bickel1981]. Il @thm:boot-mean-consistent è il più semplice dei loro risultati e il @thm:boot-max-fails è un controesempio dello stesso tipo.

## Dove porta questo capitolo

Il Capitolo 10 ricampiona in regressione, sia le coppie $(x_i, y_i)$ sia i residui. Per una serie storica si ricampionano blocchi interi, poiché le estrazioni singole distruggono la dipendenza. P7 tratta il bootstrap nel linguaggio dei funzionali statistici, con gli sviluppi di Edgeworth che spiegano perché l'intervallo bootstrap-t ha un errore di copertura minore dell'intervallo percentile. P15, P16, P17 e P18 ricampionano dove le formule sono fuori portata. Nell'apprendimento automatico, il bagging fa la media delle previsioni di modelli adattati a molti ricampionamenti e la validazione incrociata esclude parti dei dati, come fa il jackknife.

## Letture consigliate

Efron e Hastie (2016) trattano il bootstrap e il jackknife nel Capitolo 10 e gli intervalli bootstrap nel Capitolo 11, con la storia e molti esempi [@efron2016]. Wasserman (2004) tratta i funzionali statistici e il bootstrap in due brevi capitoli [@wasserman2004].

## Lean

Il @thm:boot-distinct-resamples è il lemma stelle e barre `Sym.card_sym_eq_choose`, per il tipo `Sym (Fin n) n` dei multinsiemi di dimensione $n$. Il limite nel @thm:boot-max-fails segue da `Real.tendsto_one_add_div_pow_exp`, che dà $(1 + \frac tn)^n \to e^t$, con $t = -1$. La legge forte, usata nella dimostrazione del @thm:boot-mean-consistent, è `ProbabilityTheory.strong_law_ae`. Mathlib non ha una maggiorazione di Berry-Esseen. Il modulo `Math3/P2/Ch09Bootstrap.lean` definirà la legge bootstrap di una statistica per un campione finito e dimostrerà il @thm:boot-max-fails e il @thm:boot-jackknife-bias; il @thm:boot-mean-consistent attende una maggiorazione di Berry-Esseen.
