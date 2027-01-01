---
title: Gruppi senza etichette
source: content/C5-data-analysis/07-k-means/01-kmc-opening.md
source_hash: "49fb7adf"
translator: agent
reviewed_by: ""
---

I pinguini del Capitolo 1 appartengono a tre specie, Adelie, Chinstrap e Gentoo, con rispettivamente 151, 68 e 123 esemplari. Supponi che un biologo abbia le quattro misure di ogni uccello ma abbia perso i nomi delle specie. Gli uccelli si raggruppano, e in quanti gruppi? Trovare gruppi nei dati senza etichette è il compito del clustering.

## Partizioni ed etichette

Siano i dati i punti $x_1, \dots, x_n \in \mathbb{R}^p$, le righe di una matrice dei dati. Un clustering in $k$ gruppi è una partizione $\mathcal{C} = \{C_1, \dots, C_k\}$ degli indici $\{1, \dots, n\}$ in $k$ insiemi non vuoti, i gruppi. Un programma la memorizza come etichette $\ell_1, \dots, \ell_n \in \{1, \dots, k\}$, con $i \in C_{\ell_i}$. Le etichette sono determinate solo a meno di una permutazione di $1, \dots, k$. Le etichette $(1, 1, 2, 2)$ e $(2, 2, 1, 1)$ danno la stessa partizione.

Il numero di partizioni di $n$ punti in $k$ gruppi non vuoti è il numero di Stirling $S(n, k)$ della @def:stirling-second. Per $k = 3$ è $(3^n - 3 \cdot 2^n + 3)/6$, quindi i pinguini hanno circa $2.5 \cdot 10^{162}$ partizioni in tre gruppi. Nessun programma può provarle tutte.

## Non esiste una risposta giusta

Un gruppo dovrebbe essere un insieme di punti che stanno vicini tra loro e lontani dagli altri punti. Gli stessi punti possono mostrare due gruppi a una scala grossolana e sei a una scala fine. Una variazione delle unità di una variabile cambia tutte le distanze e, con esse, i gruppi. Un programma ha bisogno di un obiettivo preciso, e obiettivi diversi danno gruppi diversi. La @sec:kmc-limits lo precisa con un teorema di Kleinberg.

Due scelte vengono prima di qualsiasi metodo. La prima è la distanza. Usiamo la distanza euclidea sui dati standardizzati della @def:dmx-standardized, così che ogni misura abbia varianza 1. Sui dati grezzi la massa corporea in grammi ha varianza $6.43 \cdot 10^5$, contro 198 o meno nelle altre colonne, e decide i gruppi quasi da sola (@exr:kmc-raw-penguins). La seconda scelta è il numero $k$ di gruppi. La maggior parte dei metodi prende $k$ come dato, e la @sec:kmc-validity chiede come sceglierlo.

## Le specie come verifica

Il secondo riquadro della @fig:kmc-opening mostra i gruppi del k-means con $k = 3$, il metodo dalla @sec:kmc-problem alla @sec:kmc-plusplus. La tabella conta gli uccelli di ogni gruppo per specie.

| gruppo | Adelie | Chinstrap | Gentoo | dimensione |
| --- | --- | --- | --- | --- |
| 1 | 127 | 5 | 0 | 132 |
| 2 | 24 | 63 | 0 | 87 |
| 3 | 0 | 0 | 123 | 123 |

Il gruppo 3 contiene tutti gli uccelli Gentoo e nessun altro. I gruppi 1 e 2 dividono gli uccelli Adelie e Chinstrap, con 29 uccelli dalla parte sbagliata. Per contarli associamo ogni gruppo a una specie diversa in modo che il maggior numero possibile di uccelli sia d'accordo con il proprio gruppo. Gli altri uccelli sono collocati male. Qui l'associazione migliore accoppia il gruppo 1 con Adelie e il gruppo 2 con Chinstrap, e $24 + 5 = 29$ uccelli sono collocati male.

Le medie dei gruppi nelle unità originali mostrano ciò che il programma ha trovato. Il gruppo 1 ha lunghezza del becco media 38.2 mm, profondità del becco 18.1 mm, lunghezza della pinna 188.4 mm e massa corporea 3584.7 g. Il gruppo 2 ha 47.5 mm, 18.8 mm, 196.9 mm e 3902.0 g, e il gruppo 3 ha 47.5 mm, 15.0 mm, 217.2 mm e 5076.0 g. Quindi gli uccelli Gentoo sono grandi, con pinne lunghe e becchi poco profondi. Gli uccelli Chinstrap hanno i becchi lunghi dei Gentoo e le profondità del becco degli Adelie.

Con $k = 2$ lo stesso metodo mette tutti i 151 Adelie e tutti i 68 Chinstrap in un gruppo e i 123 Gentoo nell'altro.

::: check chk:kmc-opening
1. Trova il numero di partizioni di quattro punti in due gruppi non vuoti, e elencale per i punti $a, b, c, d$.
2. Le etichette $(1, 1, 2, 2, 3)$ e $(3, 3, 1, 1, 2)$ danno la stessa partizione di cinque punti?
3. Con $k = 2$ i gruppi contengono 151 uccelli Adelie e 68 Chinstrap, e 123 Gentoo. Quanti uccelli sono collocati male rispetto alle tre specie?
:::
