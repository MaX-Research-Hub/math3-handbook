---
title: Note
source: content/P2-statistics/04-maximum-likelihood/notes.md
source_hash: "eae2f72e"
translator: agent
reviewed_by: ""
---

## Storia

L'idea di scegliere il parametro che rende i dati più probabili è più antica del suo nome. Stephen Stigler la rintraccia nel lavoro di Lagrange, Daniel Bernoulli, Eulero, Laplace e Gauss, che la esplorarono «non sempre nei modi che oggi approveremmo» [@stigler2007]. R. A. Fisher presentò per la prima volta la procedura numerica nel 1912 e introdusse il metodo di massima verosimiglianza nel 1922 [@fisher1922; @aldrich1997]. John Aldrich racconta come cambiarono in quel decennio le ragioni di Fisher per il metodo, i concetti che costruì attorno ad esso, tra cui verosimiglianza, sufficienza, efficienza e informazione, e gli approcci che abbandonò, tra cui la probabilità inversa [@aldrich1997].

Fisher diede anche una propria forma del limite della @sec:mle-cramer-rao. Stigler mostra che la derivazione di Fisher della disuguaglianza sull'informazione nacque dal suo lavoro sull'analisi della varianza. Presenta inoltre una caratterizzazione inedita del 1930, in cui Fisher stabilì condizioni di consistenza ed efficienza [@stigler2007]. Il limite nella forma del @thm:mle-cramer-rao, dimostrata con la disuguaglianza di Cauchy-Schwarz, è dovuto a C. R. Rao nel 1945. Harald Cramér lo trovò indipendentemente nel suo libro del 1946, e Georges Darmois e Maurice Fréchet ebbero risultati analoghi [@rao1945; @cramer1946; @kannan2021].

Abraham Wald dimostrò la consistenza dell'MLE in condizioni generali nel 1949 [@wald1949]. Solomon Kullback e Richard Leibler studiarono la divergenza della @sec:mle-consistency nel 1951, in un articolo intitolato «On information and sufficiency» [@kullback1951]. James Reeds mostrò nel 1985 che, per il modello di Cauchy con parametro di posizione, il numero di massimi locali della verosimiglianza che non sono globali ha al limite la legge di Poisson con media $\frac1\pi$ [@reeds1985]. Arthur Dempster, Nan Laird e Donald Rubin diedero all'algoritmo EM la sua forma generale e il suo nome nel 1977, e dimostrarono che i suoi passi non diminuiscono mai la verosimiglianza [@dempster1977].

## Dove porta questo capitolo

Il Capitolo 5 trasforma gli errori standard della @sec:mle-standard-errors in intervalli di confidenza, e il Capitolo 6 usa il rapporto di verosimiglianza per costruire test e spiega il numero 1.92 dell'intervallo di profilo. Il Capitolo 7 aggiunge una legge a priori alla verosimiglianza e ottiene stimatori bayesiani, la strada che Fisher non percorse. Il Capitolo 10 adatta rette di regressione con i minimi quadrati, che coincide con la massima verosimiglianza quando gli errori sono normali. P7 tratta la teoria asintotica di questo capitolo in generale, con la normalità asintotica locale. P5 studia la divergenza di Kullback-Leibler come parte della teoria dell'informazione.

## Letture consigliate

Lehmann e Casella (1998) presentano la teoria di questo capitolo con condizioni di regolarità complete, compresi i limiti per più parametri [@lehmann1998]. Wasserman (2004) la tratta in due brevi capitoli [@wasserman2004]. Van der Vaart (1998) dimostra la consistenza e la normalità asintotica in generale, con gli stimatori M [@vandervaart1998]. Efron e Hastie (2016) collocano la massima verosimiglianza nel contesto del calcolo moderno [@efron2016]. L'articolo di Stigler sulla storia del metodo è una buona lettura di per sé [@stigler2007].

## Lean

Mathlib definisce la divergenza della @def:mle-kl come `InformationTheory.klDiv`, per misure, con valori in $[0, \infty]$. Per misure finite aggiunge la correzione $\nu(\text{univ}) - \mu(\text{univ})$, che è 0 per le misure di probabilità. La non negatività del @thm:mle-gibbs è il lemma `InformationTheory.integral_llr_add_sub_measure_univ_nonneg`, e il caso di uguaglianza è `InformationTheory.klDiv_eq_zero_iff`. Il passo di Cauchy-Schwarz nella dimostrazione del @thm:mle-cramer-rao segue da `integral_mul_le_Lp_mul_Lq_of_nonneg` con $p = q = 2$. Mathlib non ha ancora verosimiglianza, punteggio o informazione di Fisher. Un modulo Lean definirebbe la verosimiglianza della @def:mle-likelihood per una famiglia parametrica di misure con densità, e dimostrerebbe il @thm:mle-information-identity, il @thm:mle-cramer-rao, il @thm:mle-consistency e il @thm:mle-asymptotic-normal sotto condizioni di regolarità esplicite.
