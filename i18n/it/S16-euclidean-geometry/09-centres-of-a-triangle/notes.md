---
title: Note
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/notes.md
source_hash: "6eccf8eb"
translator: agent
reviewed_by: ""
---

## Storia

Due dei quattro centri si trovano negli *Elementi* di Euclide. Il Libro IV, Proposizione 4, inscrive una circonferenza in un triangolo dato: Euclide divide a metà due angoli, prende il loro punto d'incontro come centro e dimostra che le perpendicolari ai tre lati sono uguali [@joyce1996iv4]. La Proposizione 5 circoscrive una circonferenza a un triangolo, con due assi [@joyce1996iv5]. Euclide non afferma che la terza bisettrice passa per lo stesso punto, anche se le sue dimostrazioni lo mostrano [@heath1908].

Archimede, nel III secolo a.C., scrisse un libro sull'equilibrio delle figure piane. Vi dimostrò che il centro di gravità di un triangolo sta su ciascuna mediana e quindi nel punto dove le mediane si incontrano [@heath1897]. Il ragionamento con le strisce sottili nell'@rem:ctr-balance è una versione abbreviata della sua dimostrazione.

La concorrenza delle altezze non si trova negli *Elementi*. I geometri greci forse la conoscevano: un lemma attribuito ad Archimede e un passo di Pappo la usano senza dimostrazione. Una delle più antiche dimostrazioni stampate è nel *Cursus Mathematicus* di Pierre Hérigone, del 1634. La dimostrazione con il triangolo più grande nel @thm:ctr-orthocentre fu pubblicata da François-Joseph Servois nel 1804, e Carl Friedrich Gauss la ripresentò nel 1810. Il nome «ortocentro» arrivò solo negli anni Sessanta dell'Ottocento [@mackay1883].

Leonhard Euler voleva costruire un triangolo quando se ne conoscono solo i quattro centri. In un articolo pubblicato nel 1767 calcolò le distanze tra i centri a partire dai lati e scoprì lungo la strada che $O$, $G$ e $H$ sono allineati con $GH = 2\,OG$ [@euler1767]. La sua dimostrazione usava lunghi calcoli. La dimostrazione con i triangoli simili del @thm:ctr-euler-line è molto più recente.

La circonferenza dei nove punti fu scoperta da più persone. Charles Brianchon e Jean-Victor Poncelet pubblicarono i nove punti nel 1821 [@brianchon1821]. Karl Feuerbach dimostrò nel 1822 che la circonferenza è tangente alla circonferenza inscritta e alle tre circonferenze esterne al triangolo che toccano le rette dei suoi lati [@oconnor2010fe]. Coxeter e Greitzer raccontano questa storia e dimostrano il teorema di Feuerbach [@coxeter1967].

## Dove porta questo capitolo

Il Capitolo 10 dimostra dagli assiomi dell'area i fatti sulle aree che usa la formula $\operatorname{area} = r s$. Il Capitolo 11 dimostra che le costruzioni di questo capitolo con riga e compasso funzionano, e il Capitolo 12 dimostra di nuovo con le coordinate i fatti sul baricentro e sul circocentro. Il baricentro ritorna in N2 come centro di massa di una lastra, calcolato con integrali doppi.

I quattro centri di questo capitolo sono solo un inizio. L'*Encyclopedia of Triangle Centers* di Clark Kimberling elenca decine di migliaia di punti di un triangolo definiti in modo analogo, molti dei quali sulla retta di Eulero. Il metodo di questo capitolo ha anche una forma generale, il teorema di Ceva del 1678: tre segmenti $AD$, $BE$, $CF$ dai vertici da parti opposte si incontrano in un punto esattamente quando
$$ \frac{BD}{DC} \cdot \frac{CE}{EA} \cdot \frac{AF}{FB} = 1 . $$
Per le mediane ogni rapporto è 1. Per le bisettrici, il teorema della bisettrice del Capitolo 6 dà il prodotto $\tfrac{c}{b} \cdot \tfrac{a}{c} \cdot \tfrac{b}{a} = 1$.

## Altri libri

Kiselev [@kiselev2006] dimostra i quattro teoremi di concorrenza in una breve sezione sui punti speciali di un triangolo. Jacobs [@jacobs2003] ha un capitolo sui teoremi di concorrenza con molti esercizi di costruzione. Hadamard [@hadamard2008] dimostra la retta di Eulero e la circonferenza dei nove punti e propone molti problemi più difficili. Coxeter e Greitzer [@coxeter1967] iniziano il loro libro con questi punti, il teorema di Ceva e la circonferenza dei nove punti. Rusczyk [@rusczyk2006] usa i centri nei problemi di gara.
