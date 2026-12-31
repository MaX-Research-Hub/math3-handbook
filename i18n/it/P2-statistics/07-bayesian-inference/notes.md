---
title: Note
source: content/P2-statistics/07-bayesian-inference/notes.md
source_hash: "c2e1c85f"
translator: agent
reviewed_by: ""
---

## Storia

Thomas Bayes morì nel 1761. Il suo amico Richard Price trovò un saggio tra le sue carte e lo inviò alla Royal Society, che lo pubblicò nel volume del 1763 [@bayes1763]. Nel saggio si lancia una palla su un tavolo piano, in modo che la sua posizione sia uniforme, e i lanci successivi cadono alla sua sinistra o alla sua destra. Bayes trovò la probabilità che la posizione ignota stia tra due limiti, la prima probabilità a posteriori di un parametro. L'impostazione fisica faceva della sua legge a priori uniforme una parte dell'esperimento.

Pierre-Simon Laplace scrisse la sua memoria sulla probabilità delle cause nel 1773 e la pubblicò nel 1774 [@laplace1774]. Enunciò il principio secondo cui le probabilità delle cause sono proporzionali alle probabilità dell'evento dato ogni causa, che è la regola di Bayes con leggi a priori uniformi. Nella stessa memoria trovò, per biglietti estratti da un'urna, il risultato ora chiamato regola della successione. Stephen Stigler tradusse la memoria e la descrive nella sua storia, dove osserva che Laplace non conosceva il lavoro di Bayes quando la scrisse [@stigler1986, Capitolo 3].

Ladislaus von Bortkiewicz pubblicò i conteggi sui calci di cavallo nel 1898, in uno studio sugli eventi rari [@bortkiewicz1898]. Harold Jeffreys propose la legge a priori invariante nel 1946, per un parametro e per più parametri [@jeffreys1946]. Dennis Lindley descrisse il conflitto tra test di significatività e probabilità a posteriori in campioni grandi nel 1957 [@lindley1957].

## Dove porta questo capitolo

Le leggi a priori coniugate danno risposte esatte per pochi modelli. Per altri modelli la legge a posteriori non ha forma chiusa, e i volumi successivi la calcolano con Monte Carlo a catena di Markov, con i risultati di convergenza del volume sulle catene di Markov. P7 sviluppa la teoria delle decisioni, l'ammissibilità e gli stimatori minimax dal rischio di Bayes della @sec:conj-decision, e dimostra il teorema di Bernstein-von Mises. P17 mette leggi a priori su insiemi a dimensione infinita, come il processo di Dirichlet su leggi. L'apprendimento automatico usa le stesse idee: le stime regolarizzate sono mode della legge a posteriori, la regressione ridge è la media della legge a posteriori sotto una legge a priori normale, e la legge predittiva a posteriori è la base della previsione bayesiana.

## Letture consigliate

Gelman e coautori (2013) trattano modelli coniugati, modelli gerarchici e verifica del modello con dati reali [@gelman2013]. Wasserman (2004) confronta l'inferenza bayesiana e frequentista in un capitolo [@wasserman2004]. Efron e Hastie (2016) discutono il posto dei metodi bayesiani nella statistica moderna, incluso il Bayes empirico [@efron2016].

## Lean

Mathlib definisce la legge a posteriori di una legge a priori e di un nucleo di Markov come `ProbabilityTheory.posterior` in `Mathlib/Probability/Kernel/Posterior.lean`, la forma della @def:conj-posterior per spazi generali. La regola di Bayes per eventi è `ProbabilityTheory.cond_eq_inv_mul_cond_mul`. Il rischio di Bayes della @def:conj-bayes-estimator è `ProbabilityTheory.bayesRisk`, il rischio mediato rispetto alla legge a priori è `ProbabilityTheory.avgRisk`, e uno stimatore di Bayes è il predicato `ProbabilityTheory.IsBayesEstimator`. Le leggi beta e gamma sono `ProbabilityTheory.betaPDFReal`, `ProbabilityTheory.betaMeasure`, `ProbabilityTheory.gammaPDFReal` e `ProbabilityTheory.gammaMeasure`. Un modulo Lean `Math3/P2/Ch07BayesianInference.lean` dimostrerebbe il @thm:conj-beta-binomial, il @thm:conj-normal-normal e il @thm:conj-posterior-mean-optimal, che non hanno corrispondenti in Mathlib.
