---
title: Note
source: content/A2-advanced-linear-algebra/11-tensor-products/notes.md
source_hash: "ea96ea6f"
translator: agent
reviewed_by: ""
---

## Storia

Il prodotto di Kronecker è più antico del suo nome. J. G. Zehfuss dimostrò la formula $\det(A \otimes B) = (\det A)^m (\det B)^n$ nel 1858, e K. Hensel attribuì il prodotto a L. Kronecker, che lo usò nelle sue lezioni. H. V. Henderson, F. Pukelsheim e S. R. Searle raccontano come il nome sia rimasto [@henderson1983].

La definizione tramite una proprietà universale senza coordinate venne più tardi. H. Whitney definì il prodotto tensoriale di due gruppi abeliani nel 1938 come quoziente di un gruppo libero rispetto alle relazioni di bilinearità [@whitney1938], la costruzione della @sec:tp-construction. N. Bourbaki la rese la definizione standard per i moduli negli anni 1940, e *Algebra* di S. Lang la presenta in questa forma [@lang2002, Capitolo XVI].

F. L. Hitchcock definì il rango di un tensore con più indici nel 1927 come il numero minimo di prodotti in una somma che lo restituisce [@hitchcock1927].

L'articolo di V. Strassen del 1969 ha per titolo «L'eliminazione di Gauss non è ottimale» [@strassen1969]: con la moltiplicazione rapida di matrici risolse anche sistemi lineari e invertì matrici in $O(n^{2.81})$ operazioni. S. Winograd dimostrò nel 1971 che sette prodotti sono necessari per matrici $2 \times 2$ [@winograd1971]. La ricerca di $\omega$ che seguì, dagli algoritmi approssimati di D. Bini e altri nel 1979 ai limiti del 2024 e 2025 [@vassilevskawilliams2024; @almanduan2025], è la storia della @fig:tp-omega-bounds.

## Dove porta questo capitolo

Il Capitolo 12 costruisce l'algebra esterna all'interno delle potenze tensoriali $V \otimes \dots \otimes V$, come tensori alternanti dell'@exr:tp-sym-alt, e dà il determinante come l'azione di un operatore sulla più alta potenza esterna. Il Capitolo 14 usa la struttura di Kronecker delle matrici che derivano da griglie, come il laplaciano dell'@exr:tp-kronecker-eigen. I prodotti tensoriali di moduli su anelli, dove le basi potrebbero non esistere e il prodotto tensoriale può annullare elementi, compaiono in A4 e A6. L'estensione degli scalari della @sec:tp-extension è il primo caso di cambio di base, che la geometria algebrica e la teoria dei numeri usano ovunque.

## Altri libri

*Advanced Linear Algebra* di S. Roman [@roman2008, Capitolo 14] tratta il prodotto tensoriale di spazi vettoriali nello stesso spirito di questo capitolo, con la proprietà universale al primo posto, e prosegue con le algebre tensoriali. *Tensors: Geometry and Applications* di J. M. Landsberg [@landsberg2012] è il libro sul rango e sul rango di bordo dei tensori e sulla complessità della moltiplicazione di matrici. G. Golub e C. Van Loan [@golubvanloan2013, Capitolo 12] trattano il prodotto di Kronecker e l'identità con vec nel calcolo numerico, e N. Higham [@higham2002, Capitolo 23] analizza gli errori della moltiplicazione rapida di matrici.
