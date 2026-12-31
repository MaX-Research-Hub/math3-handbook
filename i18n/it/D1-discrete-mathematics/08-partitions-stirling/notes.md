---
title: Note
source: content/D1-discrete-mathematics/08-partitions-stirling/notes.md
source_hash: "e6694d79"
translator: agent
reviewed_by: ""
---

## Storia

J. Stirling nel 1730 diede le tavole di entrambi i tipi di numeri, nel suo libro sulle serie e sulle differenze finite [@stirling1730]. Le usò per passare dalle potenze $x^n$ ai prodotti $x(x - 1) \cdots (x - k + 1)$, come nell'@eq:ptn-powers e la @prop:ptn-rising-expansion. Il significato di questi numeri come conteggi di partizioni e di cicli arrivò molto più tardi. A. L. Cauchy scrisse le permutazioni come prodotti di cicli all'inizio dell'Ottocento e dimostrò che ogni permutazione ha una decomposizione in cicli, come nel @thm:cycle-decomposition-unique.

G. Dobiński sommò la serie $\sum_m m^n/m!$ per piccoli $n$ nel 1877 [@dobinski1877] e trovò i numeri $1, 2, 5, 15, 52$ volte $e$. Questa è la formula dell'@exr:ptn-dobinski. C. S. Peirce trovò il triangolo della @fig:ptn-bell-triangle nel 1880, nel suo lavoro sull'algebra della logica. E. T. Bell studiò i numeri $B_n$ e la loro serie esponenziale nel 1934 [@bell1934] e da allora essi portano il suo nome. Molto prima, il gioco da salotto giapponese genji-kō, giocato con cinque tipi di incenso già intorno al 1700, usava le 52 partizioni di un insieme di cinque elementi come schemi.

I diagrammi delle partizioni di un intero risalgono a N. M. Ferrers; J. J. Sylvester li usò negli anni 1850 per dimostrare identità con la coniugazione, come nel @thm:conjugate-partition. P. A. MacMahon studiò le partizioni in un dato numero di parti nel suo *Combinatory Analysis* del 1915. G.-C. Rota chiamò «dei dodici modi» (*twelvefold way*) la tabella della Sezione 5 nelle sue lezioni e R. P. Stanley la rese ben nota [@stanley2012].

## Dove porta

I numeri di Stirling tornano in D2 Combinatoria, con le loro funzioni generatrici esponenziali e l'indice di ciclo di un gruppo di permutazioni. Il tipo di ciclo di una permutazione è il primo passo verso le classi di coniugio del gruppo simmetrico, studiate in A3. Due permutazioni sono coniugate esattamente quando hanno lo stesso tipo di ciclo, come nell'@exr:ptn-lean. La formula dell'@exr:ptn-cycle-types conta gli elementi di ogni classe. Le partizioni di un intero $n$ etichettano anche le rappresentazioni irriducibili di questo gruppo. In P1 i numeri di Bell sono i momenti di una legge di Poisson, come nell'@exr:ptn-dobinski, e il numero di cicli di una permutazione casuale è un esempio classico. Nell'analisi degli algoritmi, i cicli di una permutazione misurano il lavoro dell'ordinamento in posto. Mathlib ha `Nat.stirlingFirst`, `Nat.stirlingSecond`, `Nat.bell`, `Equiv.Perm.cycleType` e `Nat.Partition`, usati nell'esercizio in Lean.

## Altri libri

[@graham1994, Sezione 6.1] tratta entrambi i tipi di numeri di Stirling con le loro ricorrenze, molte identità e la conversione tra potenze e fattoriali decrescenti. [@stanley2012, Sezioni 1.3 e 1.9] conta le permutazioni per cicli e dà il metodo dei dodici modi con tutte le dodici caselle. [@knuth2011, Sezioni 7.2.1.4 e 7.2.1.5] genera al calcolatore tutte le partizioni di un intero e tutte le partizioni di un insieme, con la storia di entrambi. [@andrews1976] è il testo standard sulle partizioni di un intero, con la coniugata e le partizioni in $k$ parti. [@wilf2006] dà le funzioni generatrici dei numeri di Stirling e di Bell.
