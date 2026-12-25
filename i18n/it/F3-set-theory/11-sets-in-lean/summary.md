---
title: Riepilogo
source: content/F3-set-theory/11-sets-in-lean/summary.md
source_hash: "28ec6db9"
translator: agent
reviewed_by: ""
---

- Lean è costruito sui tipi, non sugli insiemi. Un tipo è una specie di oggetti, e `Set α` è il tipo dei predicati su `α`; le operazioni sugli insiemi sono le operazioni sugli enunciati.
- Ogni tipo vive in un universo `Type u`, e `Type u : Type (u + 1)` (@def:stl-universe-level). Gli universi hanno il ruolo delle classi proprie di ZFC.
- `Cardinal.{u}` è il quoziente di `Type u` per equivalenza (@prop:stl-cardinal-quotient), e `Ordinal.{u}` il quoziente dei buoni ordinamenti per isomorfismo (@prop:stl-ordinal-quotient). Entrambi vivono in `Type (u + 1)`.
- Il paradosso di Burali-Forti diventa `not_small_ordinal`: `Ordinal.{u}` non è equivalente a un tipo di `Type u` (@prop:stl-not-small).
- La scelta è un assioma di Lean. Con `propext` e `Quot.sound`, è uno dei tre assiomi che `#print axioms` mostra per la maggior parte di Mathlib, e dà il terzo escluso.
- Un pre-insieme è un albero i cui figli sono indicizzati da un tipo (@def:stl-pre-set). Il suo quoziente per l'uguaglianza per estensione, `ZFSet`, è un modello di ZFC, e Mathlib dimostra ciascun assioma (@thm:stl-zfset-axioms).
- Mathlib dimostra $\kappa \cdot \kappa = \kappa$, il teorema di König e $2^{\aleph_0} \ne \aleph_\omega$ (@thm:stl-milestone); l'ultima dimostrazione occupa quattro righe.
