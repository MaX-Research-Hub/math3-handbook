---
title: Note
source: content/D1-discrete-mathematics/13-colorings-planar/notes.md
source_hash: "9294b3cb"
translator: agent
reviewed_by: ""
---

## Storia

F. Guthrie notò nel 1852, mentre colorava una carta delle contee dell'Inghilterra, che quattro colori erano sufficienti. A. Cayley sollevò la questione alla London Mathematical Society nel 1878, e nel 1879 A. B. Kempe pubblicò una dimostrazione [@kempe1879]. Nel 1890 P. J. Heawood trovò una carta per cui il ragionamento di Kempe non funziona. Ne ricavò la dimostrazione del teorema dei cinque colori.

La questione rimase aperta per 86 anni. G. D. Birkhoff e H. Heesch svilupparono i due strumenti che la risolsero. Una configurazione riducibile non può comparire in un controesempio minimo. Il metodo di scarica sposta delle cariche lungo un grafo e mostra che qualche configurazione riducibile deve comparire. K. Appel e W. Haken completarono questo programma nel 1976 con l'aiuto di un computer [@appel1977]. N. Robertson, D. Sanders, P. Seymour e R. Thomas diedero una dimostrazione più breve dello stesso tipo nel 1997 [@robertson1997], e G. Gonthier la verificò integralmente nell'assistente di dimostrazione Coq nel 2005 [@gonthier2008]. R. Wilson racconta tutta la storia per un pubblico non specialista [@wilson2014].

La formula $v - e + f = 2$ per i solidi convessi appare in una lettera di L. Eulero a C. Goldbach del 1750. Il libro di D. Richeson è una storia della formula e delle sue molte dimostrazioni [@richeson2008].

J. Mycielski diede la sua costruzione di grafi senza triangoli e con numero cromatico grande nel 1955 [@mycielski1955]; l'@exr:col-mycielski segue la sua nota di due pagine.

## Dove porta

D3 Teoria dei grafi dimostra il teorema di Brooks, il teorema di Vizing e il teorema di Kuratowski, e studia colorazioni di grafi disegnati su altre superfici, dove la stima di Heawood sostituisce i quattro colori. Il metodo probabilistico del Capitolo 15 dà grafi in cui i cicli sono tutti lunghi e il numero cromatico è comunque grande, un risultato di P. Erdős del 1959. C2 torna sulla domanda perché il numero cromatico è difficile da calcolare. Decidere se un grafo è 3-colorabile è NP-completo, mentre un test di planarità richiede un tempo proporzionale alla dimensione del grafo.

## Altri libri

*Introduction to Graph Theory* di D. West [@west2001, Capitoli 5-7] tratta questi argomenti in maggiore dettaglio, con molti esercizi. *Graph Theory* di R. Diestel [@diestel2017, Capitoli 4 and 5] è il testo standard per la laurea magistrale e tratta la topologia del piano con cura. L. Lovász, J. Pelikán e K. Vesztergombi [@lovasz2003, Capitolo 13] danno un'esposizione breve e accessibile dei grafi planari e del teorema dei cinque colori. *Proofs from THE BOOK* [@aigner2018] contiene capitoli sulla formula di Eulero e sulla colorazione a cinque colori dei grafi planari.
