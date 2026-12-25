---
title: Riepilogo
source: content/F4-formal-mathematics/08-sets-functions-quotients/summary.md
source_hash: "530c60fd"
translator: agent
reviewed_by: ""
---

- Un insieme `s : Set α` è un predicato sul tipo `α` (la @def:sfq-set-as-predicate), e `x ∈ s` è quel predicato in `x`. Dimostra identità di insiemi con `ext`, poi con `rintro` e costruttori anonimi, oppure con `simp` e `tauto`.
- L'immagine `f '' s` e la controimmagine `f ⁻¹' t` sono insiemi definiti con `∃` e con l'appartenenza di `f x`. Il pattern `⟨x, hx, rfl⟩` scompone e costruisce appartenenze a un'immagine (il @thm:sfq-image-preimage).
- `Function.Injective`, `Function.Surjective` e `Function.Bijective` sono proposizioni. Un `Equiv` (la @def:sfq-equiv) è un dato: un'applicazione, la sua inversa e due dimostrazioni. Un'applicazione biiettiva dà un `Equiv` solo con `Classical.choice` (il @thm:sfq-bijective-equiv), e il risultato è `noncomputable`.
- Un `Finset` (la @def:sfq-finset) è un multinsieme senza ripetizioni, e un multinsieme è un quoziente di liste. I finset si calcolano e danno somme, cardinalità e il principio dei cassetti (la @prop:sfq-pigeonhole). Un `Fintype` è un tipo con un finset di tutti i suoi termini, e `Set.Finite` è una proposizione.
- Un insieme diventa un tipo tramite la coercione `↥s`, i cui termini sono coppie di un valore e una dimostrazione di appartenenza. Enuncia le proprietà su un insieme con `Set.InjOn` e `Set.MapsTo`, e usa il sottotipo dove serve un tipo.
- Un setoide (la @def:sfq-setoid) dà un tipo quoziente (la @def:sfq-quotient-type) con `Quotient.mk` e `Quotient.sound`. Una funzione su un quoziente è un sollevamento (la @def:sfq-quotient-lift), e Lean chiede la dimostrazione che sia ben definita. Il sollevamento è l'unica applicazione con quei valori sulle classi (il @thm:sfq-lift).
- L'estensionalità delle funzioni (la @def:sfq-funext) è un teorema di Lean, dimostrato da `Quot.sound` (la @prop:sfq-funext-from-quot). L'estensionalità delle proposizioni (la @def:sfq-propext) è l'assioma `propext`. `Set.ext` usa entrambi.
