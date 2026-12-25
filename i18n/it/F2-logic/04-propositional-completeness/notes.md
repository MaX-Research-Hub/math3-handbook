---
title: Note
source: content/F2-logic/04-propositional-completeness/notes.md
source_hash: "21bac361"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di E. Post del 1921 usava le tavole di verità come metodo e dimostrava che le formule dimostrabili di un sistema di assiomi per la logica proposizionale sono esattamente le tautologie [@post1921]. Lo stesso articolo dimostrò il secondo senso di completezza dell'@exr:psc-post: nessuna formula non dimostrabile può essere aggiunta come nuova legge senza che il sistema collassi.

W. Craig dimostrò nel 1957 il teorema di interpolazione per la logica del primo ordine [@craig1957]. L'@exr:psc-interpolation è il suo caso proposizionale e l'@exr:psc-craig segue il suo uso per le definizioni.

N. G. de Bruijn e P. Erdős dimostrarono nel 1951 che un grafo infinito ammette una colorazione con $k$ colori quando ciascuno dei suoi sottografi finiti la ammette [@debruijn1951]. L'@exr:psc-three-colors e l'@exr:psc-de-bruijn-erdos la derivano dalla compattezza. La colorazione di carte infinite nella @sec:psc-konig è un caso di ciò.

## Dove porta questo capitolo

Il Capitolo 5 estende il linguaggio con i quantificatori e il Capitolo 6 estende la deduzione naturale e ne dimostra la correttezza come nella @sec:psc-soundness. Il Capitolo 7 dimostra la completezza della logica del primo ordine con il piano di questo capitolo: insiemi coerenti, insiemi coerenti massimali, un lemma di verità e un modello letto dall'insieme. Il passo nuovo consiste nell'aggiungere testimoni per gli enunciati esistenziali. Il Capitolo 8 dimostra la compattezza per la logica del primo ordine nello stesso modo del @thm:psc-compactness e la usa per costruire modelli di molte cardinalità. F5 mostra che la derivabilità nella logica del primo ordine non è decidibile, quindi il @cor:psc-decidable non ha una forma del primo ordine. F13 dimostra la completezza per altri calcoli dimostrativi.

## Altri libri

D. van Dalen, *Logic and Structure* [@vandalen2013], dimostra la completezza per la deduzione naturale con insiemi coerenti massimali, come in questo capitolo, e tratta i modelli di Kripke per la logica intuizionistica. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], dimostra prima la compattezza per la logica proposizionale, mediante una costruzione diretta senza sistema dimostrativo, e dimostra poi la completezza per la logica del primo ordine con un sistema di Hilbert.
