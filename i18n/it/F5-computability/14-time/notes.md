---
title: Note
source: content/F5-computability/14-time/notes.md
source_hash: "c78bdcb1"
translator: agent
reviewed_by: ""
---

## Storia

Hartmanis e Stearns dimostrarono il teorema della gerarchia del tempo nel 1965 [@hartmanis1965]. Nello stesso anno Cobham propose la classe del tempo polinomiale [@cobham1965] ed Edmonds definì buoni gli algoritmi polinomiali [@edmonds1965]. Cook dimostrò nel 1971 che la soddisfacibilità è completa [@cook1971], Karp la ridusse a molti problemi combinatori nel 1972 [@karp1972] e Levin trovò il teorema in modo indipendente [@levin1973]. Fischer e Rabin dimostrarono il loro limite per l'aritmetica di Presburger nel 1974 [@fischer1974] e Baker, Gill e Solovay trovarono gli oracoli del @thm:pnp-baker-gill-solovay nel 1975 [@baker1975].

## Dove porta questo capitolo

D14 dimostra il teorema della gerarchia del tempo e tratta lo spazio, la casualità e la gerarchia polinomiale, la versione limitata della gerarchia aritmetica del Capitolo 10.

## Altri libri

[@sipser2013, Capitoli 7 e 9] dimostra il teorema di Cook-Levin con una tavola. [@arora2009, Capitoli da 1 a 3] tratta simulazioni, gerarchie e relativizzazione a un livello più elevato. [@mathlib2026] contiene macchine con più pile, `Turing.FinTM2`, e tempo polinomiale, `Turing.TM2ComputableInPolyTime` (@exr:pnp-lean).
