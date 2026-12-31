---
title: Note
source: content/D1-discrete-mathematics/11-trees/notes.md
source_hash: "a7ba0902"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1847 Kirchhoff contò gli alberi ricoprenti di una rete elettrica con un determinante [@kirchhoff1847], prima che si usasse la parola «albero» in questo senso. Cayley diede loro il nome di alberi nel 1857, quando li contò in uno studio sugli operatori differenziali, e in seguito li usò per contare le molecole chimiche. Nel 1889 affermò che ci sono $n^{n-2}$ alberi su $n$ vertici etichettati [@cayley1889]. Borchardt aveva trovato questo numero nel 1860 con i determinanti [@borchardt1860], e Cayley fa riferimento al suo articolo. La dimostrazione con i codici è di Prüfer, del 1918 [@pruefer1918].

Il primo algoritmo per l'albero ricoprente di peso minimo è di Borůvka, che nel 1926 progettò una rete elettrica per la Moravia meridionale [@boruvka1926]. Jarník descrisse l'algoritmo che fa crescere un albero nel 1930, in un articolo scritto come lettera a Borůvka [@jarnik1930]. Kruskal diede il suo algoritmo nel 1956 [@kruskal1956], e Prim riscoprì l'algoritmo di Jarník nel 1957, per le reti telefoniche [@prim1957]. Galler e Fischer descrissero la foresta di union-find nel 1964 [@galler1964]. Tarjan dimostrò nel 1975 che l'unione per dimensione con compressione dei cammini richiede un tempo proporzionale a $m \, \alpha(n)$ per $m$ operazioni su $n$ elementi [@tarjan1975]. Schrijver racconta le origini dell'albero ricoprente di peso minimo con citazioni dalle fonti [@schrijver2005].

## Dove porta

Il Capitolo 12 trova gli accoppiamenti con cammini che alternano due tipi di archi, e la relativa ricerca fa crescere alberi. Il Capitolo 13 colora i grafi, e un albero ha bisogno di due soli colori. Gli alberi con radice di questo capitolo diventano gli alberi binari di ricerca e gli heap di un volume successivo sugli algoritmi, dove l'albero ricoprente di peso minimo ritorna insieme ai cammini minimi e ai flussi nelle reti. Il teorema matrice-albero appartiene alla teoria algebrica dei grafi, che studia i grafi attraverso gli autovalori delle loro matrici. Gli alberi casuali e il numero di alberi a meno di isomorfismo sono oggetti della combinatoria analitica.

## Altri libri

[@west2001, Sezioni 2.1-2.3] tratta le descrizioni degli alberi, i codici di Prüfer, il teorema matrice-albero e gli algoritmi di Kruskal e Prim, con molti esercizi. [@bondy2008, Capitolo 4] tratta gli alberi e gli alberi ricoprenti con cura. [@diestel2017, Sezione 1.5] è breve e denso. [@lovasz2003, Capitoli 8 and 9] conta gli alberi in diversi modi e discute gli algoritmi golosi.
