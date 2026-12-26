---
title: Note
source: content/A2-advanced-linear-algebra/13-matrix-analysis/notes.md
source_hash: "22257931"
translator: agent
reviewed_by: ""
---

## Storia

O. Perron dimostrò il suo teorema per matrici positive nel 1907, in uno studio sulle frazioni continue [@perron1907]. G. Frobenius lo estese alle matrici irriducibili a elementi non negativi nel 1912 e determinò la forma del caso periodico [@frobenius1912]. La dimostrazione della @sec:man-perron-frobenius, con la funzione $r(x)$, segue L. Collatz [@collatz1942] e H. Wielandt [@wielandt1950]. A. Markov introdusse le sue catene nel 1906, e il libro di E. Seneta [@seneta2006] racconta come le due linee si incontrarono.

S. Gershgorin pubblicò i suoi dischi nel 1931 [@gershgorin1931]. L'invertibilità di una matrice a diagonale strettamente dominante è più antica; è spesso chiamata teorema di Lévy e Desplanques, da articoli degli anni ottanta dell'Ottocento. F. Bauer e C. Fike dimostrarono il loro limite nel 1960 [@bauerfike1960], quando i computer resero pratica la questione dello spostamento degli autovalori. H. Weyl dimostrò le sue disuguaglianze nel 1912, in un articolo sugli autovalori delle equazioni differenziali [@weyl1912]. E. Fischer diede la forma min-max nel 1905 [@fischer1905], e R. Courant la usò per operatori differenziali nel 1920 [@courant1920]. L'analisi degli errori di arrotondamento e del numero di condizionamento nacque dal lavoro di A. Turing e J. von Neumann negli anni quaranta e di J. Wilkinson dopo di loro; il libro di N. Higham [@higham2002] è la trattazione di riferimento.

## Dove porta questo capitolo

Il Capitolo 14 usa i limiti della @sec:man-perturbation per valutare algoritmi, e l'interlacciamento del @cor:man-interlacing per spiegare il metodo di Lanczos. In N2 e nell'analisi funzionale il raggio spettrale e la serie di Neumann della @prop:man-neumann funzionano per operatori limitati su spazi di Banach, e il @thm:man-gelfand diventa un teorema delle algebre di Banach. Il vettore di Perron di una grande matrice di collegamenti è il PageRank delle pagine web. Nei modelli di popolazione la radice di Perron di una matrice di Leslie è il tasso di crescita. Il divario spettrale della @sec:man-markov è il punto di partenza della teoria dei grafi espandenti e dei tempi di mescolamento [@levin2017]. L'@exr:man-huang mostra fin dove può arrivare un breve ragionamento con l'interlacciamento.

## Altri libri

*Matrix Analysis* di R. Horn e C. Johnson [@hornjohnson2013] è il riferimento standard per tutto questo capitolo e molto altro. Higham [@higham2002] tratta in profondità gli errori di calcolo. Seneta [@seneta2006] copre insieme matrici non negative e catene di Markov, con la storia.
