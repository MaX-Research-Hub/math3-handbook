---
title: Note
source: content/G1-topology/01-spaces-and-bases/notes.md
source_hash: "5fc4089c"
translator: agent
reviewed_by: ""
---

## Storia

Maurice Fréchet, nella sua tesi del 1906, studiò i limiti in insiemi astratti: insiemi di funzioni, di curve o di punti, con una distanza o con una regola per i limiti di successioni [@frechet1906]. Felix Hausdorff nel 1914 fece il passo successivo, uno spazio dato dai suoi intorni [@hausdorff1914]. I suoi assiomi (A), (B) e (C) sono quelli dell'@exr:tsp-hausdorff-axioms, e il suo assioma (D) separa due punti con intorni disgiunti. Il Capitolo 6 studia questo assioma.

Casimir Kuratowski nel 1922 prese la chiusura come nozione fondamentale [@kuratowski1922a]. L'articolo è la prima parte della sua tesi del 1920 e il suo contesto è quello degli insiemi di punti dello spazio euclideo. Prese quattro proprietà della chiusura come assiomi, quelli della @def:tsp-kuratowski, e ne dedusse il resto della teoria degli insiemi chiusi e aperti. Nello stesso articolo dimostrò che chiusura e complementazione danno al più quattordici insiemi, e diede un insieme della retta che ne produce quattordici, come nel @thm:tsp-fourteen.

Gli intervalli semiaperti come base appaiono in una breve nota di Robert Sorgenfrey del 1947 [@sorgenfrey1947]. Usò la retta $\mathbb{R}_{\ell}$ per mostrare che il prodotto di due spazi paracompatti può non essere paracompatto. Il quadrato $\mathbb{R}_{\ell} \times \mathbb{R}_{\ell}$ non soddisfa un assioma di separazione del Capitolo 6.

## Dove porta questo capitolo

Il Capitolo 2 definisce le applicazioni continue tramite gli insiemi aperti, e il Capitolo 3 costruisce nuovi spazi a partire da spazi vecchi, come sottospazi, prodotti e quozienti. Il Capitolo 4 studia gli spazi connessi, e il Capitolo 6 gli assiomi di separazione, con $\mathbb{R}_{\ell}$ e $[0, \omega_1)$ come casi di esempio. Il Capitolo 8 sostituisce le successioni con reti e filtri, che trovano la chiusura in ogni spazio, a differenza delle successioni nella @prop:tsp-cocountable-sequences.

## Altri libri

[@munkres2000, Capitolo 2] tratta basi, sottobasi, topologia d'ordine e chiusura nello stesso ordine di questo capitolo, con molti esercizi. Mathlib definisce uno spazio tramite la classe `TopologicalSpace`, con `IsOpen`, `IsClosed`, `closure`, `interior`, `frontier`, `nhds`, `TopologicalSpace.IsTopologicalBasis` e `TopologicalSpace.generateFrom` [@mathlib2026].
