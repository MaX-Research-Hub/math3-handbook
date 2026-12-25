---
title: Riepilogo
source: content/F3-set-theory/07-axiom-of-choice/summary.md
source_hash: "1aacd616"
translator: agent
reviewed_by: ""
---

- Una funzione di scelta per un insieme $\mathcal{F}$ di insiemi non vuoti sceglie $f(X) \in X$ per ogni $X \in \mathcal{F}$ (@def:cho-choice-function). In ZF, l'assioma della scelta è equivalente al fatto che un prodotto di insiemi non vuoti è non vuoto, all'esistenza di un'inversa destra per ogni suriezione e all'esistenza di una trasversale per ogni famiglia disgiunta (@prop:cho-forms).
- Con la scelta, ogni insieme ammette un buon ordinamento (@thm:cho-well-ordering). La dimostrazione elenca l'insieme mediante una ricorsione transfinita che applica una funzione di scelta a ciò che resta, e il teorema di Hartogs la fa terminare. Quindi ogni insieme ha un cardinale (@cor:cho-cardinal).
- Una catena è un sottoinsieme su cui l'ordine è totale (@def:cho-chain). Lemma di Zorn: se ogni catena di un ordine parziale ha un maggiorante, esiste un elemento massimale (@thm:cho-zorn). La dimostrazione sale per maggioranti stretti e si ferma grazie al teorema di Hartogs. Per gli insiemi parzialmente ordinati finiti, l'@alg:cho-maximal-chain trova una catena massimale senza usare la scelta.
- La confrontabilità di due insiemi qualsiasi dà i buoni ordinamenti (@prop:cho-comparability). La scelta, il teorema del buon ordinamento, il lemma di Zorn e la confrontabilità sono equivalenti in ZF (@thm:cho-equivalence).
- Ogni ordine parziale ammette un'estensione lineare (@thm:cho-szpilrajn); l'@alg:cho-linear-extension ne costruisce una per un insieme parzialmente ordinato finito. Una famiglia ha carattere finito quando un insieme vi appartiene esattamente quando vi appartengono tutti i suoi sottoinsiemi finiti (@def:cho-finite-character). Il lemma di Tukey e il principio di massimalità di Hausdorff seguono dal lemma di Zorn (@prop:cho-tukey, @prop:cho-hausdorff) e danno luogo a insieme indipendenti massimali e basi di spazi vettoriali.
- La scelta numerabile e la scelta dipendente sono assiomi più deboli (@def:cho-countable-choice, @def:cho-dependent-choice). La scelta numerabile dimostra che un'unione numerabile di insiemi numerabili è numerabile (@prop:cho-countable-union). La scelta dipendente dimostra che una relazione priva di successioni infinite decrescenti è ben fondata (@prop:cho-descending).
- ZF non dimostra né confuta la scelta, purché ZF sia coerente (Gödel, Cohen). Con la scelta, una palla si può tagliare in un numero finito di pezzi che formano due palle (Banach e Tarski).
- In Mathlib, la scelta è l'assioma `Classical.choice` della logica, e `zorn_le`, `zorn_subset`, `WellOrderingRel`, `Function.Embedding.total` e `extend_partialOrder` enunciano i risultati di questo capitolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathsf{CC}$ | l'assioma della scelta numerabile | @sec:cho-weak-forms |
| $\mathsf{DC}$ | l'assioma della scelta dipendente | @sec:cho-weak-forms |
