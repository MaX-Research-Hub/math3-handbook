---
title: Riepilogo
source: content/F6-category-theory/08-monads/summary.md
source_hash: "faf3c9a3"
translator: agent
reviewed_by: ""
---

- Le monadi delle liste, Maybe, delle parti e delle azioni su $\mathsf{Set}$ hanno ciascuna un'unità $\eta$ e una moltiplicazione $\mu$ che soddisfano una legge unitaria e una legge associativa (@sec:mnd-examples, @def:mnd-monad). Una comonade è il duale.
- Una monade su un insieme parzialmente ordinato è un operatore di chiusura, quindi la chiusura di Kuratowski di uno spazio è una monade (@prop:mnd-closure-operator). Ogni aggiunzione $F \dashv G$ dà la monade $G F$ e la comonade $F G$ (@thm:mnd-from-adjunction).
- Un'algebra per $T$ è un'applicazione $a \colon T(X) \to X$ con $a \circ \eta = 1$ e $a \circ \mu = a \circ T(a)$ (@def:mnd-algebra). Le algebre della monade delle liste sono i monoidi (@thm:mnd-list-monoids), e le algebre della monade delle parti sono i reticoli completi (@prop:mnd-power-set-algebras).
- La categoria di Kleisli ha come morfismi le applicazioni $X \to T(Y)$ (@def:mnd-kleisli). Per la monade Maybe è la categoria delle funzioni parziali (@prop:mnd-maybe-partial), e per la monade delle parti è la categoria delle relazioni.
- Ogni monade deriva dall'aggiunzione di Eilenberg-Moore e dall'aggiunzione di Kleisli (@thm:mnd-eilenberg-moore). Tra le aggiunzioni con monade $T$, quella di Kleisli è iniziale e quella di Eilenberg-Moore è terminale, per i funtori di confronto (@thm:mnd-initial-terminal).
- Un coequalizzatore scisso è conservato da ogni funtore (@def:mnd-split-coequalizer). Teorema di Beck: un aggiunto destro è monadico esattamente quando crea i coequalizzatori delle coppie che manda in coequalizzatori scissi (@thm:mnd-beck). I gruppi, gli anelli commutativi e i moduli sono monadici su $\mathsf{Set}$ (@prop:mnd-grp-monadic), e gli spazi topologici no (@prop:mnd-top-not-monadic).
- Gli ultrafiltri formano una monade $\beta$ su $\mathsf{Set}$, con $\beta X = X$ per $X$ finito. Le sue algebre sono gli spazi compatti di Hausdorff (@thm:mnd-manes).
- Un programma con effetti è un morfismo di Kleisli, e bind è la composizione di Kleisli (@sec:mnd-programs). La monade dello stato deriva dall'aggiunzione esponenziale.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{C}_T$ | la categoria di Kleisli di una monade $T$ su una categoria $\mathcal{C}$ | @sec:mnd-kleisli |
| $\mathcal{C}^T$ | la categoria di Eilenberg-Moore delle algebre di una monade $T$ su una categoria $\mathcal{C}$ | @sec:mnd-kleisli |
