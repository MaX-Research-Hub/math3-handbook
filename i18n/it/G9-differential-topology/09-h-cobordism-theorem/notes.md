---
title: Note
source: content/G9-differential-topology/09-h-cobordism-theorem/notes.md
source_hash: "07e7ae27"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré si chiese nel 1904 se una 3-varietà chiusa semplicemente connessa sia la sfera [@poincare1904]. Nello stesso articolo costruì la sfera di omologia dell'@ex:hcob-homology-sphere, che mostra che l'omologia non basta. Per più di cinquant'anni nessuno riuscì a rispondere alla domanda in alcuna dimensione superiore a $2$.

Il trucco del disco risale al 1944. Whitney lo usò per trovare un embedding di ogni $n$-varietà in $\mathbb{R}^{2n}$: tolse coppie di punti doppi di una varietà immersa [@whitney1944]. Nel 1960 Smale trovò la dimostrazione per le dimensioni alte. Il primo articolo ordina i punti critici di una funzione secondo i loro indici e dimostra che una sfera di omotopia di dimensione almeno $5$ è omeomorfa alla sfera [@smale1961]. Il secondo contiene il teorema dell'h-cobordismo e le sue conseguenze per i dischi e per la struttura delle varietà [@smale1962]. Più o meno nello stesso periodo Stallings diede un'altra dimostrazione per le varietà triangolate di dimensione almeno $7$ [@stallings1960], e Zeeman la estese alle dimensioni $5$ e $6$ [@zeeman1961]. Nelle loro dimostrazioni una sfera è unione di due insiemi che stanno dentro delle palle.

Le due dimensioni mancanti richiesero più tempo. Freedman dimostrò la congettura topologica in dimensione $4$ nel 1982 [@freedman1982]. Donaldson mostrò qualche anno dopo che il teorema dell'h-cobordismo è falso per le 4-varietà lisce [@donaldson1987]. Perelman dimostrò la congettura in dimensione $3$ con il flusso di Ricci [@perelman2002]. La domanda se ogni sfera di omotopia di dimensione $4$ sia diffeomorfa a $S^4$ è ancora aperta. Un preprint di dicembre 2026, non ancora sottoposto a revisione, afferma che alcune non lo sono [@openai2026k].

Il caso di un gruppo fondamentale non banale cominciò con l'esempio di Milnor del 1961 [@milnor1961b]. Barden, Mazur e Stallings dimostrarono indipendentemente il teorema dell'h-cobordismo semplice, e l'articolo di Kervaire porta i loro nomi nel titolo [@kervaire1965].

## Dove porta

Il Capitolo 10 costruisce sfere di omotopia di dimensione $7$ che non sono diffeomorfe a $S^7$. Per il @thm:hcob-poincare ognuna di esse è formata da due dischi con un'applicazione di incollaggio, e per il @cor:hcob-diffeomorphic formano un gruppo con l'h-cobordismo come relazione di equivalenza. Lì si incontrano anche i prodotti $\Sigma \times \mathbb{R}$.

Mathlib [@mathlib2026] enuncia la congettura generalizzata di Poincaré come risultato da dimostrare: per le varietà topologiche in tutte le dimensioni, e per le varietà lisce in dimensione $3$. Le dimostrazioni mancano. Non ci sono manici né cobordismi, quindi il teorema di questo capitolo non può essere formulato lì con poco sforzo. La soluzione dell'@exr:hcob-lean-matrices dimostra la parte algebrica per matrici di ordine $2$.

## Altri libri

Le lezioni di Milnor [@milnor1965b] sono la fonte classica. Lavora con funzioni e campi di tipo gradiente. Le sue Sezioni 5 e 6 contengono i due teoremi di cancellazione, e la Sezione 7 contiene il cambio di base. La Sezione 8 tratta gli indici $0$ e $1$, e la Sezione 9 contiene il teorema con le sue conseguenze. Kosinski [@kosinski1993, Capitoli 6-8] usa i manici come noi e tratta allo stesso tempo le varietà con bordo. Per la torsione e il teorema dell'h-cobordismo semplice leggi la rassegna di Milnor [@milnor1966].
