---
title: Note
source: content/F1-proofs/03-proofs/notes.md
source_hash: "b710ae71"
translator: agent
reviewed_by: ""
---

## Storia

I Greci scoprirono che il lato e la diagonale di un quadrato non hanno una misura comune. Con le nostre parole: $\sqrt2$ non è una frazione. La scoperta risale alla scuola di Pitagora nel V secolo a.C.. Aristotele (384-322 a.C.) ricorda una dimostrazione che la diagonale non ha una misura comune col lato, «perché i numeri dispari sarebbero uguali a quelli pari». Questa è la dimostrazione di parità del @thm:no-rational-square-two. Heath racconta la storia e indica le fonti [@heath1921v1].

I Greci diedero anche le prime dimostrazioni in senso moderno: catene di ragionamenti a partire da definizioni e assiomi, come negli *Elementi* di Euclide (circa 300 a.C.) [@heath1921v1]. Le parole assioma, teorema e lemma sono greche, e le forme di dimostrazione di questo capitolo c'erano tutte già nella matematica greca.

Il polinomio $n^2 + n + 41$ è di Leonhard Eulero, che lo pubblicò nel 1772 [@ribenboim1996]. Ribenboim lo discute insieme a molte altre formule che producono lunghe sequenze di primi. Dov Jarden pubblicò la dimostrazione dell'@exr:pf-irrational-power nel 1953 [@jarden1953]. È un esempio tipico di dimostrazione che mostra l'esistenza di un oggetto senza dire quale oggetto sia.

## Dove porta questo capitolo

Ciascun capitolo successivo di questo libro usa le forme di dimostrazione di questo capitolo. Il Capitolo 7 aggiunge un'altra forma, la dimostrazione per induzione, per enunciati su tutti i numeri naturali. Il Capitolo 8 dimostra la divisione con resto, che questo capitolo ha usato come un fatto di scuola. Il Capitolo 9 dimostra che $\sqrt{p}$ è irrazionale per ogni primo $p$, con il metodo del @thm:no-rational-square-two. Il Capitolo 12 torna a Lean e scrive dimostrazioni più lunghe con le tattiche della @sec:proofs-in-lean.

## Altri libri

[@hammack2018] dedica un capitolo a ciascuna forma di dimostrazione: dimostrazione diretta nel Capitolo 4, contronominale nel Capitolo 5 e per assurdo nel Capitolo 6, con molti esercizi su interi pari e dispari. [@velleman2019, Capitolo 3] mostra come la forma dell'enunciato suggerisca la forma della dimostrazione. [@macbeth2023] insegna le stesse dimostrazioni in Lean, con tattiche come `intro` e `obtain` nei suoi primi capitoli.
