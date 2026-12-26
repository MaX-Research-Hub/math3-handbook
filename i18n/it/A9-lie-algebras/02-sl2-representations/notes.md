---
title: Note
source: content/A9-lie-algebras/02-sl2-representations/notes.md
source_hash: "f8eb053a"
translator: agent
reviewed_by: ""
---

## Storia

I moduli $V(m)$ sono anteriori alle algebre di Lie. Nel XIX secolo la teoria degli invarianti studiava le forme binarie, i polinomi omogenei di grado $m$ in $x$ e $y$, mediante cambi lineari delle variabili. Sylvester dimostrò il teorema della Sezione 2.9 in questo linguaggio nel 1878 [@sylvester1878b]. La dimostrazione con un'azione di $\mathfrak{sl}_2$ sulle partizioni proviene da Stanley [@stanley1980], e Proctor scrisse una versione con la sola algebra lineare [@proctor1982].

Nella meccanica quantistica gli stessi moduli descrivono lo spin e il momento angolare. Lì $e$ e $f$ sono gli operatori di innalzamento e abbassamento, $\tfrac12 c$ è il quadrato del momento angolare totale, e il @thm:sltw-clebsch-gordan è la regola per sommare due momenti angolari [@hall2015]. L'@exr:sltw-spin rende esplicita la traduzione.

## Dove porta questo capitolo

Il Capitolo 5 definisce l'operatore $c$ per ogni algebra di Lie semisemplice e dimostra che i suoi moduli di dimensione finita sono semisemplici. Il Capitolo 6 trova una terna sl2 per ogni radice. Gli interi della Sezione 2.4 diventano allora gli elementi della matrice di Cartan. Il Capitolo 11 classifica i moduli irriducibili di ogni algebra di Lie semisemplice mediante i pesi massimi, con $V(m)$ come primo caso.

In Mathlib [@mathlib2026] una terna $\mathfrak{sl}_2$ è `IsSl2Triple`, e un vettore primitivo è `IsSl2Triple.HasPrimitiveVectorWith`. La @prop:sltw-primitive-exists è `IsSl2Triple.exists_hasPrimitiveVectorWith`. Il peso intero nel @thm:sltw-classification è `IsSl2Triple.HasPrimitiveVectorWith.exists_nat`. L'elenco dei moduli irriducibili, il @thm:sltw-clebsch-gordan e la @prop:sltw-c-scalar non sono ancora in Mathlib.

## Altri libri

[@fultonharris1991] tratta $\mathfrak{sl}_2(\mathbb{C})$ nella Lezione 11, con molte decomposizioni di potenze tensoriali e simmetriche, e la usa come modello per $\mathfrak{sl}_3$. [@humphreys1972, Sezione 7] dà la classificazione dopo il teorema generale sui moduli semisemplici. [@erdmannwildon2006] costruisce i moduli a partire dai polinomi, come fa questo capitolo. [@hall2015] tratta la stessa teoria con i gruppi $SU(2)$ e $SO(3)$.
