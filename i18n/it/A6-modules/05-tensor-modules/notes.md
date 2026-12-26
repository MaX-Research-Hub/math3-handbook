---
title: Note
source: content/A6-modules/05-tensor-modules/notes.md
source_hash: "71cb023d"
translator: agent
reviewed_by: ""
---

## Storia

Grassmann costruì nel 1844 un calcolo delle quantità di molte dimensioni, con prodotti additivi in ogni fattore [@grassmann1844]. Il suo prodotto esterno è il prodotto esterno di A2, e i suoi prodotti sono una forma primitiva dell'algebra multilineare. Il prodotto tensoriale di moduli arrivò molto più tardi. Whitney definì il prodotto tensoriale di due gruppi abeliani nel 1938, come quoziente del gruppo abeliano libero sulle coppie rispetto alle relazioni di additività [@whitney1938]. Questa è la costruzione della @def:tnsm-tensor-product su $\mathbb{Z}$, e Whitney studiò questi prodotti nel contesto della @sec:tnsm-over-z. Autori successivi estesero la costruzione ai moduli su un anello qualsiasi, usando come strumento principale la proprietà universale, ed è questa la forma in cui la presentano libri di testo come [@lang2002] e [@dummitfoote2004].

## Dove porta questo capitolo

Il Capitolo 6 dimostra che il prodotto tensoriale è l'aggiunto sinistro di Hom, e ne ricava una seconda dimostrazione del @thm:tnsm-right-exact e della @prop:tnsm-direct-sums. Il Capitolo 7 studia i moduli piatti, cioè i moduli $N$ per i quali $- \otimes_R N$ conserva le applicazioni iniettive. Studia inoltre i moduli iniettivi, che su $\mathbb{Z}$ sono i gruppi divisibili della @sec:tnsm-over-z. L'ultima sezione di questo capitolo collega l'algebra $K \otimes_k K$ alle estensioni separabili e di Galois di A5. A7 usa il cambiamento di base lungo $R \to S^{-1}R$ per la localizzazione, e lungo $R \to R/\mathfrak{m}$ per ridurre questioni su un modulo all'algebra lineare.

In Mathlib [@mathlib2026], `TensorProduct R M N`, scritto `M ⊗[R] N`, è il prodotto tensoriale della @def:tnsm-tensor-product, con tensori puri `m ⊗ₜ n`. Richiede un anello commutativo $R$, quindi le applicazioni bilanciate su un anello non commutativo lì non hanno un corrispondente. `TensorProduct.lift` è l'applicazione del @thm:tnsm-universal, `TensorProduct.lid` è la @prop:tnsm-unit, `TensorProduct.quotTensorEquivQuotSMul` è il @thm:tnsm-quotient, `rTensor_exact` e `lTensor_exact` sono il @thm:tnsm-right-exact, e `TensorProduct.directSum` è la @prop:tnsm-direct-sums. `LinearMap.baseChange` è il cambiamento di base di un'applicazione nella @def:tnsm-extension-of-scalars, e `Algebra.TensorProduct` contiene il prodotto del @thm:tnsm-algebra, con `Algebra.TensorProduct.includeLeft` per l'applicazione $a \mapsto a \otimes 1$. Il @thm:tnsm-fields non si trova in Mathlib in questa forma.

## Altri libri

[@dummitfoote2004, Sezione 10.4] costruisce il prodotto tensoriale di moduli su un anello qualsiasi, con applicazioni bilanciate, bimoduli e molti esempi su $\mathbb{Z}$, e [@dummitfoote2004, Sezione 11.5] tratta le algebre tensoriali. [@lang2002, Capitolo XVI] tratta i prodotti tensoriali su un anello commutativo, i moduli piatti e il prodotto tensoriale di algebre. [@lam1999, Sezione 4] studia i moduli piatti, argomento dell'@exr:tnsm-lam1999, con molti esempi.
