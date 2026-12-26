---
title: Note
source: content/N3-real-analysis/08-contractions/notes.md
source_hash: "de0d4a2e"
translator: agent
reviewed_by: ""
---

## Storia

Il metodo del capitolo è più antico del suo teorema. Carl Gustav Jacob Jacobi risolse per iterazione le equazioni normali dei minimi quadrati nel 1845. Prima rese diagonale una matrice mediante una rotazione, poi risolse ogni equazione rispetto alla propria incognita diagonale [@jacobi1845]. Questa è l'iterazione della @sec:cmap-linear. Émile Picard usò le approssimazioni successive nel 1890 per dimostrare che le soluzioni delle equazioni differenziali esistono [@picard1890]. Ernst Lindelöf dimostrò nel 1894 che le iterate convergono su un intervallo più lungo di quello trovato da Picard [@lindelof1894]. Ivar Fredholm risolse le equazioni integrali del secondo tipo nel 1903, mediante limiti di determinanti di sistemi lineari finiti [@fredholm1903].

Stefan Banach enunciò il principio delle contrazioni nella sua tesi del 1922, come Teorema 6, per gli spazi normati completi, e lo applicò alle equazioni integrali [@banach1922]. La dimostrazione richiede solo la metrica, e nel 1930 Renato Caccioppoli trovò la forma per gli spazi metrici completi, indipendentemente da Banach [@caccioppoli1930]. Molti autori chiamano questo risultato il teorema di Banach e Caccioppoli. Jacek Jachymski, Izabela Jóźwik e Małgorzata Terepeta raccontano questa storia nella loro rassegna per il centenario del teorema [@jachymski2024]. Adam Bielecki introdusse la norma pesata della @def:cmap-weighted-norm nel 1956. Con questa norma l'operatore di Picard è una contrazione sull'intero intervallo [@bielecki1956]. Thomas Grönwall dimostrò la sua disuguaglianza della @sec:cmap-parameters nel 1919 [@gronwall1919].

John Hutchinson combinò la distanza di Hausdorff con il principio delle contrazioni nel 1981. Dimostrò il @thm:cmap-hutchinson e calcolò la dimensione degli insiemi auto-simili dell'@exr:cmap-self-similar [@hutchinson1981]. Michael Barnsley e Stephen Demko diedero nel 1985 il nome ai sistemi di funzioni iterate, e disegnarono i loro attrattori mediante iterazione casuale [@barnsleydemko1985]. Il libro di Barnsley rese ampiamente noto il gioco del caos e la felce [@barnsley1993].

Michael Edelstein dimostrò la @prop:cmap-edelstein nel 1962 [@edelstein1962]. Il teorema del punto fisso di Brouwer è più antico di quello di Banach. Secondo la rassegna citata sopra, Luitzen Brouwer lo dimostrò per la palla in $\mathbb{R}^3$ nel 1909, e Jacques Hadamard per ogni dimensione un anno dopo [@jachymski2024]. Brouwer diede poi una dimostrazione per ogni dimensione con il grado di un'applicazione [@brouwer1911].

## Dove porta

N4, Capitolo 3, riprende questo capitolo per i flussi delle equazioni differenziali e per la dipendenza delle soluzioni dai dati. Il Capitolo 11 dimostra il teorema della funzione inversa negli spazi di Banach con una contrazione, come fece N2 in $\mathbb{R}^n$, e usa il @cor:cmap-invertible-open. C3 usa il principio delle contrazioni per l'iterazione del punto fisso, e C1 per i metodi iterativi per sistemi lineari. N7 tratta le equazioni integrali con operatori compatti, dove la teoria di Fredholm vale per ogni $\lambda$, e dimostra il teorema del punto fisso di Schauder. G1 dimostra il teorema di Brouwer con il grado e ne dà le applicazioni in topologia.

## Altri libri

[@rudin1976, Capitolo 9] dimostra il principio delle contrazioni per gli spazi metrici completi e lo usa per il teorema della funzione inversa. [@pugh2015, Capitolo 4] dimostra il principio delle contrazioni nello spazio delle funzioni continue e lo applica alle equazioni differenziali. [@tao2016b, Capitolo 6] dimostra il principio delle contrazioni e lo usa per il teorema della funzione inversa in $\mathbb{R}^n$. [@searcoid2006] dimostra il teorema di Banach negli spazi metrici, con esempi. [@barnsley1993] tratta in dettaglio la distanza di Hausdorff e i sistemi di funzioni iterate, con molte figure. Mathlib chiama una contrazione `ContractingWith`, con il punto fisso `ContractingWith.fixedPoint`. Le sue proprietà sono `ContractingWith.fixedPoint_isFixedPt`, `ContractingWith.fixedPoint_unique` e `ContractingWith.tendsto_iterate_fixedPoint`. Le stime del @thm:cmap-banach e della @prop:cmap-a-posteriori sono `ContractingWith.apriori_dist_iterate_fixedPoint_le` e `ContractingWith.dist_fixedPoint_le`. La serie di Neumann è `NormedRing.inverse_one_sub`, con `summable_geometric_of_norm_lt_one` e `mul_neg_geom_series`. Le ipotesi del teorema di Picard-Lindelöf formano la struttura `IsPicardLindelof`. La distanza di Hausdorff è `Metric.hausdorffDist`, e lo spazio degli insiemi compatti non vuoti è `TopologicalSpace.NonemptyCompacts`, completo per `EMetric.NonemptyCompacts.completeSpace` [@mathlib2026].
