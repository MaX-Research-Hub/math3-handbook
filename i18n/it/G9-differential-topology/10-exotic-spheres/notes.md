---
title: Note
source: content/G9-differential-topology/10-exotic-spheres/notes.md
source_hash: "1d1369c4"
translator: agent
reviewed_by: ""
---

## Storia

Milnor non cercava sfere esotiche. Negli anni cinquanta studiò varietà chiuse di dimensione $2n$ i cui gruppi di omotopia sono nulli sotto la dimensione media. Il caso più semplice in dimensione $8$ è una 4-sfera con una 8-cella. Per costruire esempi prese i fibrati in dischi su $S^4$ il cui bordo ha l'omologia di $S^7$ e cercò di chiuderli con un disco. Il teorema della segnatura di Thom e Hirzebruch portò a una contraddizione. Quindi il bordo non poteva essere $S^7$ come varietà liscia, e trovò la funzione con due punti critici che mostra che è $S^7$ come spazio topologico. L'articolo ha sette pagine [@milnor1956].

In un preprint del 1959 Milnor costruì una sfera di omotopia con un plumbing e un manico in più, a partire da una matrice pari di rango $8$ con determinante $1$. La costruzione più semplice con il grafo $E_8$ fu suggerita da Hirzebruch. Nello stesso anno apparve l'articolo di Milnor sulle strutture lisce delle sfere [@milnor1959]. Kervaire trovò nel 1960 una varietà topologica chiusa di dimensione $10$ che non ha alcuna struttura liscia [@kervaire1960]. Eells e Kuiper diedero l'invariante più fine nel 1962 [@eellskuiper1962], e Kervaire e Milnor scrissero l'articolo sui gruppi $\Theta_n$ nel 1963 [@kervairemilnor1963]. Nel 1966 Brieskorn collegò l'argomento ai punti singolari delle ipersuperfici complesse [@brieskorn1966].

I gruppi $\Theta_n$ dipendono dai gruppi di omotopia stabili delle sfere, e questi sono ancora oggetto di calcoli. Hill, Hopkins e Ravenel hanno risolto la questione di Kervaire in tutte le dimensioni tranne $126$ [@hillhopkinsravenel2016]. Wang e Xu hanno trovato che $61$ è l'ultima dimensione dispari con una sola sfera liscia [@wangxu2017]. Isaksen, Wang e Xu hanno prolungato le tabelle alla dimensione $90$, con piccole lacune [@isaksenwangxu2023]. In dimensione $4$ la questione è aperta. Un preprint di dicembre 2026, non ancora sottoposto a revisione, afferma che esistono 4-sfere esotiche [@openai2026k].

## Dove porta

G11 costruisce le classi di Pontryagin e dimostra il teorema della segnatura, e con esso il riquadro nella @sec:exot-invariant diventa completa. La curvatura porta alle domande successive. La sfera di Gromoll e Meyer ha una metrica a curvatura non negativa [@gromollmeyer1974], e ci si può chiedere quali sfere esotiche hanno metriche a curvatura positiva.

Mathlib [@mathlib2026] ha varietà lisce e fibrati vettoriali, ma nessuna classe caratteristica e nessuna segnatura di una varietà. Enuncia l'esistenza di una 7-sfera esotica come teorema da dimostrare, senza una dimostrazione. Ha la matrice $E_8$ con il suo determinante, come matrice di Cartan di un'algebra di Lie. L'@exr:exot-lean-values la usa.

## Altri libri

L'articolo di Milnor [@milnor1956] è breve e leggibile dopo questo capitolo. Per le classi caratteristiche leggi Milnor e Stasheff [@milnorstasheff1974]: la Sezione 15 tratta le classi di Pontryagin, la Sezione 19 il teorema della segnatura, e la Sezione 20 discute le sfere esotiche. Kosinski [@kosinski1993, Capitoli 6 e 10] tratta il plumbing e i gruppi $\Theta_n$ con i manici. Crowley ed Escher [@crowleyescher2003] classificano tutti i fibrati in 3-sfere su $S^4$.
