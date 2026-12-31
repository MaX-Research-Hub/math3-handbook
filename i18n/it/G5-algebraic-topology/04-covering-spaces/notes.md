---
title: Note
source: content/G5-algebraic-topology/04-covering-spaces/notes.md
source_hash: "4182b132"
translator: agent
reviewed_by: ""
---

## Storia

I rivestimenti nascono dalle superfici di Riemann delle funzioni a più valori, come $\sqrt{z}$ e $\log z$, che si dispongono a fogli sopra il piano. Poincaré definì il gruppo fondamentale nel 1895 [@poincare1895] e utilizzò il legame tra il gruppo e queste superfici nel suo lavoro sull'uniformizzazione. Il libro di Weyl del 1913 sulle superfici di Riemann diede la prima definizione accurata di superficie di rivestimento e del @thm:covr-universal, il rivestimento universale.

Tietze descrisse gli spazi lenticolari nel 1908 [@tietze1908], come spazi di dimensione $3$ incollati a partire da una lente piena, e si chiese se due varietà chiuse con lo stesso gruppo fondamentale fossero necessariamente omeomorfe. Alexander dimostrò nel 1919 che $L(5, 1)$ e $L(5, 2)$ non sono omeomorfi, anche se tutti e due hanno il gruppo $\mathbb{Z}/5$. La classificazione di Reidemeister del 1935 utilizzò un nuovo invariante, la torsione. Whitehead li classificò a meno di equivalenza omotopica nel 1941.

Nielsen dimostrò nel 1921 che i sottogruppi finitamente generati di un gruppo libero sono liberi [@nielsen1921], e Schreier estese il risultato a tutti i sottogruppi nel 1927 [@schreier1927], con le classi laterali e il grafo della @prop:covr-schreier. Baer e Levi diedero la dimostrazione con rivestimenti nel 1936. Hall contò i sottogruppi di indice finito di un gruppo libero nel 1949 [@hall1949], con le azioni transitive su $n$ punti. Artin introdusse i gruppi delle trecce nel 1925 [@artin1925], e Fox e Neuwirth dimostrarono nel 1962 che sono i gruppi fondamentali degli spazi di configurazione. Stallings introdusse le piegature nel 1983 [@stallings1983] e con queste dimostrò i teoremi di Howson e di Marshall Hall dell'@exr:covr-stallings-howson. Le piegature sono ormai un algoritmo standard della teoria combinatoria dei gruppi.

## Dove porta

Il Capitolo 5 costruisce $\mathbb{R}P^n$ e gli spazi lenticolari come complessi CW, con una cella in ogni dimensione. Il Capitolo 8 calcola la loro omologia a partire da queste celle, e nemmeno l'omologia distingue $L(7, 1)$ da $L(7, 2)$. Il Capitolo 9 calcola la loro coomologia. Il Capitolo 10 dimostra il teorema di Borsuk-Ulam in tutte le dimensioni, con il doppio rivestimento $S^n \to \mathbb{R}P^n$ e l'anello di coomologia di $\mathbb{R}P^n$. I grafi di rivestimento della @sec:covr-graphs portano alla teoria dei gruppi che agiscono su alberi.

In Mathlib [@mathlib2026], un rivestimento è `IsCoveringMap`. L'unicità dei sollevamenti è `IsCoveringMap.eq_of_comp_eq`, il sollevamento delle omotopie è `IsCoveringMap.liftHomotopy` e il criterio di sollevamento è `IsCoveringMap.existsUnique_continuousMap_lifts_of_range_le`. L'azione su una fibra è `IsCoveringMap.monodromy` e il gruppo di rivestimento è `deck p`. La parte 3 del @thm:covr-orbit è `IsQuotientCoveringMap.fundamentalGroupEquiv`, enunciata con il gruppo opposto $G^{\mathrm{op}} \cong G$. Mathlib non contiene il rivestimento universale né la classificazione.

## Altri libri

Hatcher [@hatcher2002, Sezione 1.3] dimostra il criterio di sollevamento e la classificazione con la stessa costruzione del rivestimento universale, e disegna i rivestimenti a $2$ e $3$ fogli della figura a otto. Massey [@massey1991] offre una trattazione completa dei rivestimenti e dei loro gruppi di rivestimento, con molti esercizi. Fulton [@fulton1995] parte dai rivestimenti del piano privato di un punto e dalle superfici di Riemann, la fonte della teoria. Stillwell [@stillwell1993] tratta i grafi di rivestimento, il teorema di Nielsen-Schreier e gli spazi lenticolari insieme alla loro storia.
