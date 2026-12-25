---
title: Note
source: content/F3-set-theory/10-cumulative-hierarchy/notes.md
source_hash: "d50905db"
translator: agent
reviewed_by: ""
---

## Storia

Ernst Zermelo pubblicò la gerarchia cumulativa nel 1930, in un articolo sui modelli dei suoi assiomi [@zermelo1930]. L'articolo tratta sia il rimpiazzamento sia la fondazione, e studia i cardinali inaccessibili come altezze di quei modelli. Wacław Sierpiński e Alfred Tarski introdussero gli stessi cardinali nello stesso anno. Il nome «gerarchia di von Neumann» è comune, ma l'articolo di Zermelo è la prima pubblicazione della gerarchia. Von Neumann dimostrò nel 1928 che le definizioni per ricorsione transfinita funzionano nella teoria degli insiemi: è lo strumento che serve agli stadi.

Azriel Lévy studiò i principi di riflessione nel 1960, in un articolo sugli schemi di assiomi di infinità forte [@levy1960]. Richard Montague studiò la riflessione nel 1961, in un articolo sull'assioma di rimpiazzamento di Fraenkel [@montague1961]. Perciò il teorema della Sezione 10.6 è spesso chiamato principio di riflessione di Lévy-Montague.

## Dove porta questo capitolo

Gli stadi rendono possibile parlare di modelli di ZFC dentro ZFC. F9 costruisce nuovi modelli di ZFC tramite forcing, e parte da modelli che sono insiemi, come gli stadi $V_\kappa$ della Sezione 10.5. I cardinali inaccessibili sono i primi tra i grandi cardinali, che danno una scala di assiomi di infinità forte. I cardinali misurabili del Capitolo 9 sono ben al di sopra di essi. Il principio di riflessione è alla base di molti di questi assiomi. In Lean, gli universi hanno il ruolo dei cardinali inaccessibili, come mostrano la Sezione 10.7 e il Capitolo 11.

## Altri libri

Jech [@jech2003] e Kunen [@kunen2011] trattano la gerarchia cumulativa, il rango, i cardinali inaccessibili e il principio di riflessione.
