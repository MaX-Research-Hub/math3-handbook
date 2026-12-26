---
title: Note
source: content/A8-representations-of-finite-groups/11-modular-representations/notes.md
source_hash: "cca6e9eb"
translator: agent
reviewed_by: ""
---

## Storia

Richard Brauer costruì la teoria modulare delle rappresentazioni a partire dagli anni Trenta [@curtis1999]. Con Cecil Nesbitt scrisse l'articolo «On the modular characters of groups» [@brauernesbitt1941], che studia i caratteri di questo capitolo. Curtis racconta la storia di Frobenius, Burnside, Schur e Brauer, con la teoria modulare di Brauer [@curtis1999].

## Dove porta questo capitolo

A15 Teoria dei gruppi finiti riprende i blocchi, i gruppi di difetto e i teoremi principali di Brauer.

In Mathlib [@mathlib2026], il teorema di Maschke è `MonoidAlgebra.Submodule.exists_isCompl`, con l'ipotesi `NeZero (Nat.card G : k)`, che è esattamente ciò che non vale qui. L'identità $(x + y)^p = x^p + y^p$ è `add_pow_char`, e $p = 0$ in $\mathbb{Z}/p$ è `ZMod.natCast_self`. La @prop:modr-cyclic-p, il @thm:modr-number-simples, il @thm:modr-cdc e il @thm:modr-defect-zero non sono ancora in Mathlib.

## Altri libri

[@serre1977, Parte III] dimostra il @thm:modr-brauer-nesbitt, il @thm:modr-cdc e l'esistenza dei reticoli, con anelli di valutazione discreta completi. [@webb2016] tratta i moduli proiettivi, i caratteri di Brauer, le matrici $D$ e $C$ e i blocchi, con molti piccoli esempi. [@alperin1986] parte dal radicale e arriva ai vertici, alle sorgenti, alla corrispondenza di Green e ai gruppi di difetto.
