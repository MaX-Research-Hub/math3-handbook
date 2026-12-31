---
title: Note
source: content/D3-graph-theory/10-graphs-and-matrices/notes.md
source_hash: "e4d7921d"
translator: agent
reviewed_by: ""
---

## Storia

G. Kirchhoff trovò il teorema matrice-albero nel 1847, nel suo studio delle correnti in una rete elettrica [@kirchhoff1847]. C. W. Borchardt usò i determinanti per dimostrare la formula di Cayley nel 1860 [@borchardt1860]. C. A. B. Smith e W. T. Tutte collegarono i circuiti euleriani agli alberi nel 1941 [@smith1941]. T. van Aardenne-Ehrenfest e N. G. de Bruijn dimostrarono il teorema generale nel 1951 [@vanaardenne1951], e le quattro iniziali danno al teorema BEST il suo nome.

Tutte dimostrò il suo teorema sugli accoppiamenti perfetti nel 1947 con i Pfaffiani [@tutte1947]. L. Lovász lo trasformò in un algoritmo casuale nel 1979 [@lovasz1979]. La stima per i punti casuali è dovuta a R. Zippel e a J. T. Schwartz [@zippel1979; @schwartz1980]. P. W. Kasteleyn, e H. N. V. Temperley con M. E. Fisher, contarono le tassellazioni a domino nel 1961, per un modello di molecole su una superficie [@kasteleyn1961; @temperley1961].

L. Collatz e U. Sinogowitz trovarono la coppia cospettrale della @fig:gmx-cospectral nel 1957. H. S. Wilf dimostrò $\chi \le 1 + \lambda_1$ nel 1967 [@wilf1967] e la stima per le clique nel 1986 [@wilf1986]. A. J. Hoffman dimostrò la sua stima dal basso nel 1970 [@hoffman1970]. V. Nikiforov dimostrò la stima spettrale di Turán nel 2002 [@nikiforov2002]. M. Fiedler introdusse la connettività algebrica nel 1973 [@fiedler1973]. N. Alon collegò gli autovalori con gli espansori nel 1986 [@alon1986].

## Dove porta

Il Capitolo 11 usa i tre autovalori di un grafo fortemente regolare, come nell'@exr:gmx-three-eigenvalues, per dimostrare il teorema dell'amicizia. D22 Teoria spettrale dei grafi ed espansori dimostra la disuguaglianza di Cheeger e costruisce espansori. D2, Capitolo 2, conta famiglie di cammini con un altro determinante, il lemma di Lindström-Gessel-Viennot. A2 dimostra il teorema di Perron e Frobenius per tutte le matrici non negative, e tratta i Pfaffiani insieme alle forme alternati. D12 Algoritmi ritorna agli algoritmi casuali come il test dell'@alg:gmx-tutte-test.

## Altri libri

[@brouwer2012] è un libro completo sugli spettri dei grafi, gratuito e consultabile online. [@godsil2001, Capitoli 9 e 13] tratta l'intreccio e il laplaciano. [@aigner2018] dà quattro dimostrazioni della formula di Cayley, una delle quali con il teorema matrice-albero. [@west2001, Sezione 2.2] dimostra il teorema matrice-albero per gli studenti.
