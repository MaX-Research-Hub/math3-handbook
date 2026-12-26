---
title: Note
source: content/A6-modules/12-jacobson-radical/notes.md
source_hash: "bf9d1585"
translator: agent
reviewed_by: ""
---

## Storia

Jacobson definì il radicale nel 1945 per un anello arbitrario, con o senza $1$, con gli elementi quasi-regolari [@jacobson1945], come nell'@exr:jrad-jacobson1945. Per un anello con $1$ questo radicale è l'intersezione degli ideali destri massimali, e l'articolo dimostra che le forme sinistra e destra coincidono. Questa è l'ultima parte del @thm:jrad-characterizations. I radicali precedenti erano ideali nilpotenti di algebre o di anelli artiniani, come nell'@exr:artw-wedderburn1908.

Hopkins nel 1939 [@hopkins1939] e Levitzki nel 1940 [@levitzki1940] dimostrarono indipendentemente che la condizione della catena discendente sugli ideali unilaterali implica quella ascendente quando l'anello ha un $1$. Questo è il @thm:jrad-hopkins-levitzki. L'@exr:jrad-hopkins1939 mostra perché l'$1$ è necessario.

La nota di Nakayama del 1951 [@nakayama1951] enuncia il @thm:jrad-nakayama per anelli non necessariamente commutativi. La nota attribuisce forme precedenti a Krull e Azumaya. L'articolo di Azumaya dello stesso anno [@azumaya1951] usa il lemma in questa generalità. Alcuni libri chiamano il risultato il lemma di Krull, Azumaya e Nakayama.

## Dove porta questo capitolo

A7 usa di continuo il lemma di Nakayama sugli anelli locali commutativi. Limita il numero di generatori, dimostra che i moduli proiettivi finitamente generati su un anello locale sono liberi (@prop:jrad-local-free), e porta alla dimensione $\dim_k \mathfrak{m}/\mathfrak{m}^2$ di un anello locale. A8 studia le algebre di gruppo $k[G]$ con $\operatorname{char} k$ che divide $|G|$. Lì il radicale non è $0$, e i moduli principali indecomponibili della @def:jrad-principal-indecomposable sono i moduli proiettivi della teoria delle rappresentazioni modulari.

In Mathlib [@mathlib2026], `Ring.jacobson R` è la @def:jrad-jacobson-radical, definita come `Module.jacobson R R`, l'intersezione degli ideali sinistri massimali. `Ideal.jacobson I` è l'intersezione degli ideali sinistri massimali che contengono $I$, per un anello qualsiasi. `Ideal.mem_jacobson_iff` dice che $x \in \operatorname{jacobson}(I)$ esattamente quando per ogni $y$ esiste un $z$ tale che $zyx + z - 1 \in I$, una forma della condizione 3 del @thm:jrad-characterizations. `IsNilpotent.isUnit_one_sub` è il punto 1 della @prop:jrad-unit-criterion, per un anello qualsiasi. Per un anello commutativo, `Ideal.isUnit_of_sub_one_mem_jacobson` dice che $r$ è un elemento invertibile se $r - 1 \in J(R)$, un caso del punto 2. `IsLocalRing.ringJacobson_eq_maximalIdeal` dice che `Ring.jacobson R` di un anello locale commutativo è il suo ideale massimale.

`Submodule.FG.eq_bot_of_le_jacobson_smul` è il punto 1 del @thm:jrad-nakayama, per un anello qualsiasi.

`IsArtinianRing.isNilpotent_jacobson` è il @thm:jrad-artinian-nilpotent. La classe `IsSemiprimaryRing` richiede che $R/J(R)$ sia semisemplice e $J(R)$ sia nilpotente. `IsSemiprimaryRing.isNoetherian_iff_isArtinian` dice che un modulo su un anello di questo tipo è noetheriano esattamente quando è artiniano. `IsArtinianRing.tfae` aggiunge che, su un anello artiniano a sinistra, questo vale esattamente quando il modulo è finitamente generato, oppure di lunghezza finita. Questo è il @thm:jrad-hopkins-levitzki, e un'istanza ricava l'ultima parte, che $R$ è noetheriano a sinistra. `IsArtinianRing.isSemisimpleRing_iff_jacobson` dice che un anello artiniano a sinistra è semisemplice esattamente quando $J(R) = 0$, e questo rientra nel @thm:jrad-semisimple-quotient.

Per un omomorfismo di anelli $f$ il cui nucleo è formato da elementi nilpotenti, `exists_isIdempotentElem_eq_of_ker_isNilpotent` solleva un idempotente dell'immagine, come nel @thm:jrad-lifting-idempotents. `CompleteOrthogonalIdempotents.lift_of_isNilpotent_ker` è la @prop:jrad-lift-orthogonal, e `existsUnique_isIdempotentElem_eq_of_ker_isNilpotent` è il punto 1 dell'@exr:jrad-lift-conjugate. Non sono in Mathlib la @prop:jrad-minimal-generators su anelli non necessariamente commutativi, il criterio della traccia della @prop:jrad-finite-dimensional, il passo $a \mapsto 3a^2 - 2a^3$ come tale, e la @prop:jrad-pim-simple.

## Altri libri

[@lam2001] tratta il radicale nel Capitolo 2, con molti esempi, e il sollevamento degli idempotenti nel Capitolo 7. [@andersonfuller1992] tratta il radicale di anelli e di moduli, e costruisce la teoria dei moduli principali indecomponibili su anelli dove gli idempotenti si sollevano.
