---
title: Note
source: content/A2-advanced-linear-algebra/09-spectral/notes.md
source_hash: "680987f9"
translator: agent
reviewed_by: ""
---

## Storia

Issai Schur dimostrò la forma triangolare nel 1909 [@schur1909] e la usò per limitare la somma dei quadrati degli autovalori, come nell'@exr:spec-schur-inequality. Otto Toeplitz [@toeplitz1918] definì le forme bilineari normali nel 1918 e dimostrò che sono quelle che ammettono una base ortonormale di autovettori. Léon Autonne [@autonne1902] scrisse una matrice reale invertibile come prodotto di una matrice ortogonale per una matrice simmetrica positiva nel 1902, e il caso complesso seguì nei decenni successivi. Francis Murnaghan e Aurel Wintner [@murnaghan1931] dimostrarono la forma reale del teorema di Schur nel 1931, che contiene il @cor:spec-real-normal-form.

John von Neumann [@vonneumann1932] estese il teorema spettrale agli operatori su spazi di dimensione infinita nel suo libro sulla meccanica quantistica. Lì gli operatori autoaggiunti sono le osservabili e gli operatori positivi di traccia 1 sono gli stati. Nicholas Higham [@higham1986] rese l'iterazione di Newton per il fattore polare un metodo standard nel 1986, con il riscalamento che ne elimina l'avvio lento.

## Dove porta questo capitolo

Il Capitolo 10 elimina la positività del prodotto scalare e studia le forme bilineari simmetriche. La legge d'inerzia di Sylvester conta le loro direzioni positive e negative, e il teorema spettrale fornisce un modo per trovarle. In P1 la radice quadrata di una matrice di covarianza trasforma campioni normali standard indipendenti in campioni correlati. In C4 l'hessiano in un punto critico è un operatore autoaggiunto, e i suoi autovalori determinano il tipo del punto. In N7 il teorema spettrale vale per operatori autoaggiunti compatti su uno spazio di Hilbert, con una successione di autovalori che tende a 0.

## Altri libri

Axler [@axler2024] dimostra i teoremi spettrali con il teorema di Schur come qui, e tratta anche la decomposizione polare e la SVD di un operatore. Halmos [@halmos1958] offre il punto di vista senza coordinate. Horn e Johnson [@hornjohnson2013] raccolgono i risultati sulle matrici, con molti criteri per le matrici normali. Golub e Van Loan [@golubvanloan2013] e Higham [@higham2002] trattano l'algoritmo QR, il metodo di Jacobi e il calcolo della decomposizione polare.
