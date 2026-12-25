---
title: Riepilogo
source: content/F4-formal-mathematics/09-formalizing-linear-maps/summary.md
source_hash: "924fb457"
translator: agent
reviewed_by: ""
---

- Una formalizzazione (la @def:fla-formalization) contiene definizioni, enunciati formali e dimostrazioni che il verificatore accetta. Il verificatore individua le dimostrazioni errate, ma solo un lettore umano trova una definizione o un enunciato errato, per cui ogni enunciato formale sta accanto all'enunciato di A1 che formalizza.
- Pianifica prima: elenca gli enunciati, disegna il grafo di quale dimostrazione usa quale enunciato e scegli che cosa costruire e che cosa prendere da Mathlib. Un'ipotesi mancante come `[FiniteDimensional K V]` rende falso un enunciato, e un `sorry` ti permette di verificare un enunciato prima della sua dimostrazione.
- La nostra struttura `LinMap` (la @def:fla-linmap) contiene una funzione e le due leggi. È equivalente a `V →ₗ[K] W` di Mathlib tramite un `Equiv` le cui dimostrazioni sono `rfl`.
- Il nucleo e l'immagine (la @def:fla-kernel, la @def:fla-image) sono sottospazi (il @thm:fla-kernel-image-subspaces) e coincidono con `LinearMap.ker` e `LinearMap.range`. Un'applicazione è iniettiva esattamente quando il suo nucleo è nullo (il @thm:fla-kernel-injective).
- Una `Matrix` è una funzione di due indici e `#eval` calcola con matrici piccole. Ogni applicazione lineare da `Fin n → K` a `Fin m → K` è una matrice per un vettore (il @thm:fla-matrix-of-map) e la matrice di una composizione è il prodotto.
- La teoria della dimensione del Capitolo 5 di A1 proviene da Mathlib: `Module.finrank`, basi e complementari di sottospazi. `finrank` vale `0` per uno spazio di dimensione infinita.
- Il teorema rango-nullità (il @thm:fla-rank-nullity) ha una dimostrazione che segue A1, con un complementare del nucleo, e una dimostrazione di cinque righe con un quoziente. Usa solo gli assiomi `propext`, `Classical.choice` e `Quot.sound`.
- I corollari seguono in poche righe: un operatore di uno spazio di dimensione finita è iniettivo esattamente quando è suriettivo (il @cor:fla-injective-iff-surjective) e due spazi sono isomorfi esattamente quando hanno la stessa dimensione (il @thm:fla-isomorphic-iff-dimension).
