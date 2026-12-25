---
title: Riepilogo
source: content/F4-formal-mathematics/10-large-projects/summary.md
source_hash: "f9544f48"
translator: agent
reviewed_by: ""
---

- Le grandi dimostrazioni formali iniziarono con Automath e i *Grundlagen* di Landau (1977). Poi arrivarono il teorema dei quattro colori (2005) e il teorema sull'ordine dispari (2012) in Coq, e la congettura di Keplero in HOL Light e Isabelle (2014). Hanno insegnato che una dimostrazione grande richiede una libreria grande, molte persone e un piano.
- Un blueprint (la @def:blue-blueprint) suddivide una dimostrazione in nodi con etichette, nomi in Lean e i nodi che ciascuno utilizza. Il relativo grafo delle dipendenze (la @def:blue-dependency-graph) non deve avere cicli e un ordine topologico elenca ogni nodo dopo i nodi che esso utilizza.
- Un nodo è dimostrato, enunciato, pronto o in attesa. In un grafo finito senza cicli, i nodi pronti non si utilizzano mai a vicenda e qualche nodo è pronto finché resta lavoro da fare (la @prop:blue-ready-nodes). Quindi un blueprint corretto non si blocca mai.
- Lo strumento `leanblueprint` costruisce il blueprint da LaTeX con `\lean`, `\leanok` e `\uses`. Considera un nodo pronto quando i nodi che esso utilizza sono enunciati, poiché Lean può usare un lemma la cui dimostrazione è `sorry`.
- La pianificazione dell'@alg:blue-frontier assegna a ogni lavoratore un nodo pronto ogni giorno, prima la catena più lunga. Nessun piano fa meglio del cammino più lungo o $\lceil n/k \rceil$ giorni.
- Il Liquid Tensor Experiment (dal 2020 al 2022) ha verificato un nuovo teorema di Scholze e ha mostrato il valore degli enunciati formali come confini di astrazione. Il progetto PFR (2023) ha verificato una nuova dimostrazione in tre settimane, con più di 20 persone. Il progetto FLT (dal 2024) riduce l'Ultimo Teorema di Fermat a risultati degli anni 1980 e porta la teoria dei numeri moderna in Mathlib.
- Per partecipare a un progetto: leggi il blueprint, prenota un nodo pronto, dimostralo su un ramo, verificalo con `lake build` e `#print axioms`, e presenta una piccola pull request per la revisione.
