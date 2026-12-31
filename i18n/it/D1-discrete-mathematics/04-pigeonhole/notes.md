---
title: Note
source: content/D1-discrete-mathematics/04-pigeonhole/notes.md
source_hash: "88cdc9da"
translator: agent
reviewed_by: ""
---

## Storia

Il ragionamento dell'@ex:pig-hairs è antico. Un libro francese di ricreazioni del 1622, attribuito di solito al gesuita J. Leurechon, sosteneva che due persone devono necessariamente avere lo stesso numero di capelli; [@rittaud2014] ricostruisce questo e altri usi antichi. P. G. L. Dirichlet usò il principio nel 1842 per dimostrare il @thm:dirichlet-approximation e la sua forma per più numeri, come nell'@exr:pig-dirichlet-full. In tedesco il principio si chiama *Schubfachprinzip*, principio dei cassetti, e per molto tempo portò il nome di Dirichlet. [@hardy2008, Capitolo 11] dimostra il teorema di approssimazione nello stesso modo e prosegue con le frazioni continue.

P. Erdős e G. Szekeres dimostrarono il @thm:erdos-szekeres nel 1935 [@erdos1935] come passo verso una domanda di Esther Klein. Klein si chiedeva se ogni insieme sufficientemente grande di punti nel piano, senza tre punti allineati, contenga i vertici di un poligono convesso con $n$ lati. Il loro articolo contiene anche una forma del teorema di Ramsey e diede origine a gran parte della teoria di Ramsey. La dimostrazione con le coppie di etichette è di A. Seidenberg, del 1959 [@seidenberg1959]. La questione sulle coppie di divisori della Sezione 3 era una delle preferite di Erdős, che la proponeva a studenti giovani [@aigner2018].

S. Ulam chiese nel 1961 quale sia la lunghezza tipica della sottosuccessione crescente più lunga di una permutazione casuale. J. Hammersley mostrò nel 1972 che il rapporto con $\sqrt{N}$ ha un limite, e nel 1977 B. Logan e L. Shepp [@logan1977] e, nella stessa epoca, A. Vershik e S. Kerov [@vershik1977] mostrarono che il limite è 2. L'ordinamento a pile fu descritto per la prima volta da C. Mallows come metodo per ordinare un mazzo di carte. D. Aldous e P. Diaconis [@aldous1999] raccontano la storia e collegano il gioco alle matrici casuali alla base del risultato di Baik, Deift e Johansson.

## Dove porta

Il Capitolo 5 conta gli elementi che non appartengono a nessun insieme di una famiglia, mediante inclusione ed esclusione. Il Capitolo 14 trasforma la Sezione 6 nel teorema di Ramsey: una festa con 6 persone presenta 3 amici a vicenda oppure 3 sconosciuti a vicenda, e il teorema di Ramsey infinito segue la dimostrazione della @prop:pig-infinite-monotone passo per passo. Il Capitolo 15 dimostra la linearità del valore atteso, la regola alla base della media $\mathbb{E} X_k = \binom{n}{k}/k!$ dell'@exr:pig-random-lis. Il teorema di Dirichlet è il punto di partenza dell'approssimazione diofantea nella teoria dei numeri, dove le frazioni continue forniscono le migliori frazioni per un dato numero reale. La sottosuccessione crescente più lunga è un esempio standard nei corsi di algoritmi.

## Altri libri

[@aigner2018] ha un capitolo sul principio dei cassetti e sul doppio conteggio, con la coppia di divisori, il teorema di Erdős-Szekeres e molte altre gemme. [@lovasz2003, Capitolo 2] tratta il principio dei cassetti con lo stesso ritmo di questo capitolo. [@hardy2008, Capitolo 11] colloca il teorema di Dirichlet nella teoria dell'approssimazione.
