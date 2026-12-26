---
title: Note
source: content/A7-commutative-algebra/05-integral-extensions/notes.md
source_hash: "cb364c55"
translator: agent
reviewed_by: ""
---

## Storia

Il Supplemento X di Dedekind alle lezioni di Dirichlet, nell'edizione del 1871, definì gli interi di un campo di numeri algebrici come le radici di polinomi monici a coefficienti interi [@dedekind1871]. Mostrò che formano un anello e sostituì i numeri con gli ideali per recuperare la fattorizzazione unica in anelli come $\mathbb{Z}[\sqrt{-5}]$. L'articolo di Noether del 1927 trasformò la sua teoria in assiomi [@noether1927]. Tra questi c'è la condizione che l'anello sia integralmente chiuso, e la dipendenza integrale su un anello divenne una nozione a sé. Krull dimostrò per primo il lying over, l'incomparabilità e il going up per i domini d'integrità, e il going down per i domini sopra una base integralmente chiusa [@swansonhuneke2006, Sezione 2.2]. Cohen e Seidenberg dimostrarono questi teoremi in maggiore generalità nel 1946: lying over e going up per ogni estensione intera, e going down quando la base è un dominio integralmente chiuso [@cohenseidenberg1946].

## Dove porta questo capitolo

Il Capitolo 6 dimostra il lemma di Zariski tramite l'integralità, e la normalizzazione di Noether rende ogni algebra affine intera e finita su un anello di polinomi. Il Capitolo 7 confronta le dimensioni con il @cor:intx-dimension e il @thm:intx-going-down. Il Capitolo 10 studia i domini di Dedekind, i domini noetheriani integralmente chiusi di dimensione $1$. Per il @thm:intx-finite-closure, l'anello degli interi di un campo numerico ne è uno.

In Mathlib [@mathlib2026] un elemento intero è `IsIntegral` e un'estensione intera è `Algebra.IsIntegral`. Un'algebra finita è `Module.Finite` e il @thm:intx-integral-criteria passa per `IsIntegral.of_finite`. Le torri di estensioni intere sono `isIntegral_trans` e `Algebra.IsIntegral.trans`. La chiusura integrale è `integralClosure`, con il predicato `IsIntegralClosure`. Un dominio integralmente chiuso è `IsIntegrallyClosed`, con `IsIntegrallyClosed.isIntegral_iff`, e la @prop:intx-ufd-normal è l'istanza `UniqueFactorizationMonoid.instIsIntegrallyClosed`. La @prop:intx-field è `Algebra.IsIntegral.isField_iff_isField`, con `isField_of_isIntegral_of_isField` per una delle due implicazioni. Il @thm:intx-lying-over è `Ideal.exists_ideal_over_prime_of_isIntegral`, con `Ideal.exists_ideal_over_maximal_of_isIntegral` e `Ideal.isMaximal_comap_of_isIntegral_of_isMaximal` per gli ideali massimali. La @prop:intx-incomparability è `Ideal.under_lt_under_of_integral_mem_sdiff`. Un primo che sta sopra un altro è `Ideal.LiesOver`. Il @thm:intx-going-up è l'istanza `Algebra.HasGoingUp.of_isIntegral` della classe `Algebra.HasGoingUp`. Viene usato tramite `Ideal.exists_ideal_ge_liesOver_of_le` e, per un passo stretto, `Ideal.exists_ideal_gt_liesOver_of_lt`. Il @thm:intx-going-down è un'istanza della classe `Algebra.HasGoingDown` senza un nome suo, nel file `Mathlib/RingTheory/IntegralClosure/GoingDown.lean`. Come nel capitolo, serve un dominio in alto, come `IsDomain` e `FaithfulSMul`. Viene usato tramite `Ideal.exists_ideal_le_liesOver_of_le` e, per un passo stretto, `Ideal.exists_ideal_lt_liesOver_of_lt`. Il @thm:intx-finite-closure è `IsIntegralClosure.finite` e la sua ultima frase è `IsIntegralClosure.isNoetherianRing`. La forma traccia è `Algebra.traceForm` e il @lem:intx-trace-form è `traceForm_nondegenerate`. Il @lem:intx-trace-integral è `Algebra.isIntegral_trace` e il discriminante dell'@eq:intx-discriminant è `Algebra.discr`. Il @cor:intx-dimension è recente nella libreria.

## Altri libri

[@atiyahmacdonald1969, Capitolo 5] dimostra i teoremi di questo capitolo e poi passa agli anelli di valutazione. Il capitolo «Integral Dependence and the Nullstellensatz» di [@eisenbud1995] collega l'integralità al Nullstellensatz. [@matsumura1986] tratta le estensioni intere con going up e going down in una breve sezione.
