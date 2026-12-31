---
title: Note
source: content/P1-probability/12-markov/notes.md
source_hash: "150b3395"
translator: agent
reviewed_by: ""
---

## Storia

Andrej Markov introdusse le sue catene nel 1906 [@markov1906]. Pavel Nekrasov sosteneva che la legge dei grandi numeri richiedesse l'indipendenza, e Markov rispose con una successione di variabili dipendenti per cui la legge vale comunque. Nel 1913 applicò le sue catene a un testo: contò le vocali e le consonanti nelle prime 20 000 lettere del romanzo in versi *Evgenij Onegin* di Puškin e stimò la probabilità che a una vocale segua una vocale. Fu il primo impiego di una catena di Markov su dati reali.

Paul e Tatiana Ehrenfest proposero il loro modello dell'urna nel 1907 [@ehrenfest1907]. I fisici di quell'epoca si chiedevano come le leggi della meccanica, che possono scorrere all'indietro nel tempo, potessero dare il secondo principio della termodinamica, che invece non può. Il modello mostra che una catena ritorna in ogni stato, ma che il tempo medio di ritorno a uno stato lontano dall'equilibrio è così grande che nessuno lo osserva mai. Mark Kac rese preciso questo fatto nel 1947 con la sua formula per il tempo medio di ritorno [@kac1947].

George Pólya dimostrò il suo teorema sulle passeggiate aleatorie nel 1921 [@polya1921]. Raccontò che la domanda gli venne durante le passeggiate in un parco vicino a Zurigo, dove incontrava ogni volta la stessa giovane coppia. La costante $0.3405$ per la probabilità di ritorno in tre dimensioni viene dagli integrali che George Neville Watson calcolò nel 1939 [@watson1939]. Sydney Chapman scrisse nel 1928 le equazioni del @thm:chapman-kolmogorov per il moto delle particelle, e Andrej Kolmogorov costruì su di esse nel 1931 la teoria generale dei processi di Markov.

Wolfgang Doeblin trovò l'idea dell'accoppiamento della @sec:markov-convergence nel 1938, all'età di 23 anni [@doeblin1938]. Morì nel 1940, soldato nell'esercito francese. Prima di morire inviò una lettera sigillata con nuovi risultati sulla diffusione all'Accademia delle Scienze di Parigi, e questa fu aperta solo nel 2000. Sergey Brin e Lawrence Page descrissero PageRank nel 1998, come legge stazionaria di un navigatore casuale [@brin1998].

## Dove porta

Il Capitolo 13 usa il teorema ergodico al contrario. Per campionare da una legge $\pi$ difficile da campionare direttamente, costruisci una catena la cui legge stazionaria sia $\pi$, falla girare a lungo e usa i suoi stati. L'algoritmo di Metropolis costruisce una catena di questo tipo dal bilancio dettagliato (@prop:detailed-balance-stationary). È il metodo Monte Carlo per catene di Markov, ed è lo strumento principale della statistica bayesiana e della fisica statistica. La velocità di convergenza decide allora il costo della simulazione, e da lì comincia lo studio dei tempi di mescolamento [@levin2017].

Il teorema del limite centrale per le catene, enunciato nella @sec:markov-ergodic, dà le barre d'errore di queste simulazioni. Una dimostrazione per catene su spazi di stati generali si trova in Sean Meyn e Richard Tweedie (2009) [@meyn2009]. Le catene in tempo continuo, come il processo di Poisson e le code, sono il passo successivo, e P3 le tratta.

## Altri libri

James Norris (1997) è un testo breve e accurato, con analisi del primo passo, ricorrenza e teorema ergodico in forma completa [@norris1997]. David Levin, Yuval Peres e Elizabeth Wilmer (2017) sono il testo di riferimento sui tempi di mescolamento, con accoppiamento, variazione totale e molti esempi [@levin2017]. Geoffrey Grimmett e David Stirzaker (2020) trattano le catene in tempo discreto e continuo [@grimmett2020]. William Feller (1968) dà la trattazione classica, con passeggiate aleatorie e molti problemi [@feller1968]. Charles Grinstead e Laurie Snell (1997) presentano catene assorbenti ed ergodiche con programmi, in un libro gratuito [@grinstead1997].

## Lean

In Mathlib, `Matrix.rowStochastic R n` è il sottomonoide delle matrici quadrate a elementi non negativi e con ogni riga di somma 1. Sono le matrici di transizione della @def:transition-matrix su un insieme finito, e l'@exr:markov-lean le usa. Le matrici non negative irriducibili e primitive sono `Matrix.IsIrreducible` e `Matrix.IsPrimitive`, e la seconda corrisponde al caso della @prop:markov-positive-power. Per spazi di stati generali, Mathlib ha nuclei di Markov, `ProbabilityTheory.IsMarkovKernel`. Mathlib non ha un teorema di convergenza per le catene di Markov né un teorema di Pólya; l'esistenza della legge stazionaria (@thm:stationary-exists-unique) e il teorema di convergenza (@thm:markov-convergence) sono obiettivi del modulo Lean del libro.
