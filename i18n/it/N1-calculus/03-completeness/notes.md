---
title: Note
source: content/N1-calculus/03-completeness/notes.md
source_hash: "d4555a6b"
translator: agent
reviewed_by: ""
---

## Storia

La regola di Erone per le radici quadrate si trova nella sua *Metrica*, del primo secolo; Heath la descrive con l'esempio $\sqrt{720}$ [@heath1921]. Le tavolette babilonesi suggeriscono che la regola sia molto più antica. Erone la usava come metodo di calcolo, senza chiedersi se i passi avessero un limite.

Jakob Bernoulli incontrò la successione $(1 + 1/n)^n$ nel 1683, in un problema sugli interessi composti, e dimostrò che essa resta compresa tra 2 e 3. Eulero scrisse la lettera $e$ per il suo limite negli anni 1730, e nel suo *Introductio in analysin infinitorum* del 1748 diede la serie $\sum 1/k!$ e calcolò $e$ con 23 decimali. Per Eulero che il limite esistesse era ovvio. La dimostrazione mediante la disuguaglianza di Bernoulli nella @sec:cpl-number-e è del XIX secolo.

Bernard Bolzano, nel suo articolo del 1817 sul teorema dei valori intermedi, enunciò il criterio che oggi porta il nome di Cauchy: una successione i cui termini si avvicinano tra loro ha un limite [@russ1980]. Dimostrò anche che un insieme limitato ha un estremo superiore, dimezzando un intervallo più volte. Cauchy enunciò il criterio per le serie nel suo *Cours d'analyse* del 1821 [@cauchy1821]. Nessuno dei due riuscì a dimostrarlo completamente, perché non esisteva ancora una definizione dei numeri reali. Il lavoro di Bolzano fu poco letto fino agli anni 1860 [@oconnor2005b].

Karl Weierstrass, nelle sue lezioni a Berlino a partire dagli anni 1860, dimostrò che ogni insieme infinito limitato di numeri ha un punto di accumulazione. Usò il metodo di dimezzamento di Bolzano, e oggi il teorema porta entrambi i nomi [@oconnor1998w]. Leopold Kronecker dimostrò nel 1884 il teorema sui multipli di un numero irrazionale alla base dell'@exr:cpl-sin-n-dense [@hardy2008]. Dedekind e Cantor pubblicarono le loro costruzioni dei numeri reali nel 1872 [@oconnor2005a]. Con esse, l'assioma di completezza, il teorema di convergenza monotona, il teorema di Bolzano-Weierstrass e il criterio di Cauchy diventarono teoremi su un unico oggetto.

## Dove porta questo capitolo

Il Capitolo 4 usa il criterio di Cauchy per le serie e il teorema di convergenza monotona per le serie a termini non negativi. Il Capitolo 6 dimostra il teorema di Weierstrass con il @thm:bolzano-weierstrass: una funzione continua su un intervallo chiuso e limitato raggiunge un massimo. Lo stesso teorema dà la continuità uniforme di tale funzione, di cui la teoria dell'integrale ha bisogno. Il Capitolo 16 dimostra che $e = \sum 1/k!$ e definisce la funzione esponenziale. Nei volumi successivi il criterio di Cauchy diventa la definizione di spazio metrico completo, e il teorema di Bolzano-Weierstrass diventa la compattezza degli insiemi chiusi e limitati in $\mathbb{R}^n$. Il Capitolo 13 mostra che l'iterazione di Erone è il metodo di Newton per $x^2 - c = 0$, e dimostra che il metodo di Newton raddoppia il numero di cifre esatte vicino a una radice semplice.

## Altri libri

[@abbott2015, Capitolo 2] tratta la convergenza monotona, il teorema di Bolzano-Weierstrass e il criterio di Cauchy nello stesso nostro ordine, e dimostra la loro equivalenza. [@spivak2008, Capitolo 22] contiene la dimostrazione di Bolzano-Weierstrass con le vette e molti problemi. [@rudin1976, Capitolo 3] dà il limite superiore e il criterio di Cauchy per spazi metrici in poche pagine. [@knopp1990] è un classico e lungo trattamento di successioni e serie, con molto sul numero $e$.
