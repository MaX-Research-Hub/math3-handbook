---
title: Note
source: content/G1-topology/07-urysohn-tietze/notes.md
source_hash: "cfd865e5"
translator: agent
reviewed_by: ""
---

## Storia

Pavel Urysohn dimostrò il suo lemma in una lunga memoria sulla potenza degli insiemi connessi [@urysohn1925]. Annegò nell'agosto 1924, all'età di 26 anni, mentre nuotava al largo della Bretagna, e la memoria apparve nel 1925, dopo la sua morte. Usò il lemma per dimostrare che uno spazio normale connesso con due punti ha almeno $\mathfrak{c}$ punti, come nell'@exr:ury-urysohn-paper. Diede anche uno spazio di Hausdorff connesso numerabile per mostrare che la proprietà di Hausdorff non può sostituire la normalità. Sul lemma si regge anche il suo teorema di metrizzazione, nel Capitolo 10.

Heinrich Tietze dimostrò il teorema di prolungamento per gli insiemi chiusi degli spazi metrici nel 1915 [@tietze1915]. Brouwer e Lebesgue avevano dimostrato casi speciali nello spazio euclideo. Il lemma di Urysohn permise di estendere la dimostrazione agli spazi normali, e l'@exr:ury-tietze-normal mostra che il teorema richiede la normalità. Andrej Tychonoff diede il nome agli spazi completamente regolari nel 1930 e li immerse in prodotti di intervalli [@tychonoff1930]: è il contenuto del @thm:ury-cube-embedding. Edwin Hewitt rispose a una delle domande di Urysohn nel 1946 con uno spazio regolare su cui ogni funzione reale continua è costante [@hewitt1946], e mostrò così che gli spazi regolari possono non essere completamente regolari.

## Dove porta questo capitolo

Il Capitolo 9 dimostra che il cubo $[0, 1]^J$ è compatto, quindi gli spazi completamente regolari sono i sottospazi degli spazi di Hausdorff compatti, e costruisce la compattificazione di Stone-Čech dall'applicazione $e$ del @thm:ury-cube-embedding. Il Capitolo 10 immerge uno spazio regolare secondo numerabile nel cubo di Hilbert, dimostra così il teorema di metrizzazione di Urysohn, ed estende le partizioni dell'unità a ricoprimenti infiniti sugli spazi paracompatti. In G4, le partizioni dell'unità incollano oggetti locali sulle varietà, come metriche e integrali, e l'immersione del @thm:ury-manifold-embedding diventa il teorema di immersione di Whitney. In N6, il lemma di Urysohn su uno spazio di Hausdorff localmente compatto dà le funzioni che servono al teorema di rappresentazione di Riesz per costruire una misura da un funzionale lineare positivo.

## Altri libri

[@munkres2000, Capitolo 4] tratta il lemma di Urysohn, il teorema di Tietze, le partizioni dell'unità e l'immersione delle varietà compatte, e nel Capitolo 5 gli spazi completamente regolari. [@engelking1989, Capitoli 1 e 2] dà il lemma, il teorema e gli spazi di Tychonoff con la loro immersione in cubi. [@steen1978] contiene lo spazio di Hewitt e molti altri spazi regolari che non sono completamente regolari. In Mathlib il lemma di Urysohn è `exists_continuous_zero_one_of_isClosed`, il teorema di Tietze è `ContinuousMap.exists_restrict_eq` con la classe `TietzeExtension`, e gli spazi completamente regolari sono `CompletelyRegularSpace` e, con $T_1$, `T35Space` [@mathlib2026]. Il supporto di una funzione è `tsupport`, le partizioni dell'unità finite e localmente finite sono `PartitionOfUnity`, e la loro esistenza per un ricoprimento di un insieme chiuso di uno spazio normale paracompatto è `PartitionOfUnity.exists_isSubordinate`. Mathlib costruisce le varietà su `ChartedSpace`, e la sua forma differenziabile del @thm:ury-manifold-embedding è `exists_embedding_euclidean_of_compact`.
