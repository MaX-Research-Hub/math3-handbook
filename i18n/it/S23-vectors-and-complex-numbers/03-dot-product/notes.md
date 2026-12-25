---
title: Note
source: content/S23-vectors-and-complex-numbers/03-dot-product/notes.md
source_hash: "3645a236"
translator: agent
reviewed_by: ""
---

## Storia

Il prodotto scalare nacque dai quaternioni di William Rowan Hamilton, nel 1843. Hamilton moltiplicava due vettori come quaternioni e il prodotto aveva due parti. La parte numerica era il prodotto scalare con un segno meno, e la parte vettoriale era il prodotto vettoriale del Capitolo 5 [@crowe1967]. Hermann Grassmann aveva definito in modo indipendente un prodotto interno di due segmenti orientati nella sua opera del 1844 [@crowe1967].

Negli anni Ottanta dell'Ottocento Josiah Willard Gibbs divise il prodotto di Hamilton in due prodotti distinti, da usare in fisica. Scrisse il primo con un punto e lo chiamò prodotto diretto [@crowe1967]. Oliver Heaviside fece lo stesso nei suoi studi sull'elettricità. La notazione $\mathbf{u} \cdot \mathbf{v}$ viene da Gibbs.

## Dove porta questo capitolo

Il Capitolo 4 usa un vettore perpendicolare a una retta, un vettore normale, per scrivere l'equazione della retta, e calcola la distanza da un punto qualsiasi a una retta mediante una proiezione. Il Capitolo 5 estende il prodotto scalare a tre componenti, con le stesse regole e la stessa formula per l'angolo. Nel Capitolo 7 il prodotto scalare ricompare dentro il prodotto di due numeri complessi.

In A1, *Algebra lineare*, il prodotto scalare di due liste di $n$ numeri è $u_1 v_1 + u_2 v_2 + \dots + u_n v_n$. Il modulo e l'angolo si definiscono a partire da questo, e l'@rem:dot-bound diventa la disuguaglianza di Cauchy-Schwarz con una dimostrazione che non ha bisogno di figure. La proiezione della @def:dot-projection diventa la proiezione su un piano o su uno spazio più grande, ed è lo strumento principale del metodo dei minimi quadrati per adattare una retta a dei dati.

Nella libreria Lean di questo libro il prodotto scalare è il prodotto interno di Mathlib, scritto $\langle \mathbf{u}, \mathbf{v} \rangle$. Le regole della @prop:dot-rules sono gli assiomi di uno spazio con prodotto interno.

## Altri libri

Strang [@strang2023, Sezione 1.2] introduce l'algebra lineare con moduli e prodotti scalari, e dimostra la formula per l'angolo in modo diverso. Strang e Herman [@strang2016, Sezione 2.3] offrono molti esempi di lavoro e di proiezioni dalla fisica. Hefferon [@hefferon2020, Capitolo Uno, Sezione II] definisce modulo e angolo per vettori con un numero qualsiasi di componenti. Rusczyk [@rusczyk2009] contiene problemi difficili in cui il prodotto scalare dimostra fatti di geometria. Coxeter e Greitzer [@coxeter1967] dimostrano il teorema sulle altezze di un triangolo senza vettori.
