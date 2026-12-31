---
title: Note
source: content/G5-algebraic-topology/08-cellular-homology/notes.md
source_hash: "86afe4cd"
translator: agent
reviewed_by: ""
---

## Storia

Eulero enunciò $V - E + F = 2$ per i poliedri convessi nel 1758 [@euler1758], come relazione tra angoloidi, spigoli e facce. Per un secolo la formula fu un fatto sui solidi. Le sue eccezioni, come una cornice con un buco, portarono ai primi conteggi di connessione.

Poincaré trasformò il conteggio in un teorema sulle celle nel 1895 e nel 1899 [@poincare1895; @poincare1899b]. Suddivise una varietà in celle e scrisse i numeri di incidenza delle celle come matrici con elementi $0$ e $\pm 1$. Dimostrò che la somma alternata del numero delle celle è uguale alla somma alternata dei numeri di Betti. Questo è il @thm:cell-euler-invariance nel suo linguaggio. La sua dimostrazione che i numeri di Betti non dipendono dalla suddivisione aveva delle lacune, che l'approssimazione simpliciale colmò in seguito.

Brouwer definì il grado di un'applicazione tra varietà chiuse della stessa dimensione nel 1911 [@brouwer1911]. Usò l'approssimazione simpliciale e contò i simplessi dell'immagine con i segni. Con il grado dimostrò il teorema del punto fisso per la palla in tutte le dimensioni, e il teorema secondo cui una sfera di dimensione pari non ha un campo tangente senza zeri.

Hopf portò il grado molto oltre. Nel 1926 dimostrò che il grado dell'applicazione di Gauss di un'ipersuperficie chiusa di dimensione pari è la metà della caratteristica di Eulero [@hopf1926]. Nel 1927 dimostrò che la somma degli indici di un campo vettoriale con zeri isolati su una varietà chiusa è la caratteristica di Eulero [@hopf1927], il teorema dell'@exr:cell-hopf1927. Negli stessi anni dimostrò che il grado classifica le applicazioni $S^n \to S^n$ a meno di omotopia. Nel 1935 dimostrò che una curva piana chiusa semplice ha indice di rotazione $\pm 1$ [@hopf1935], l'Umlaufsatz che l'ultima sezione di questo capitolo legge come un enunciato sui gradi.

L'omologia cellulare nella forma di questo capitolo, con i gruppi $H_n(X^n, X^{n-1})$ e le applicazioni di connessione tra gli scheletri, nacque con i complessi CW. Whitehead introdusse i complessi CW nel 1949 [@whitehead1949], con la finitezza della chiusura e la topologia debole che danno loro il nome. Dimostrò lì il teorema di approssimazione cellulare e calcolò omologia e omotopia a partire dalle celle.

## Dove porta

Il Capitolo 9 dualizza il complesso di catene cellulare nel complesso di cocatene cellulare, con le matrici di bordo trasposte, e calcola la coomologia di $\mathbb{R}P^n$ e degli spazi lenticolari a partire dalle celle della @sec:cell-computations. Lì il sollevamento e l'estensione sulle celle mostrano inoltre che $H^1(X; \mathbb{Z})$ è il gruppo delle classi di omotopia delle applicazioni $X \to S^1$. Il Capitolo 10 introduce un prodotto sulla coomologia e determina l'anello di $\mathbb{C}P^n$, i cui gruppi provengono dalla @prop:cell-cpn. Il Capitolo 11 dimostra la dualità di Poincaré per le varietà chiuse, e questo spiega la simmetria dei numeri di Betti delle superfici e degli spazi proiettivi di dimensione dispari. Il Capitolo 12 dimostra il teorema del punto fisso di Lefschetz, dove il numero di Lefschetz dell'identità è la caratteristica di Eulero della @def:cell-euler, e dimostra il @cor:cell-spheres-homotopy per approssimazione simpliciale.

In Mathlib [@mathlib2026], `HomologicalComplex.eulerChar` è la somma alternata dei ranghi di un complesso di catene finito di moduli, la caratteristica di Eulero della @def:cell-euler applicata al complesso di catene cellulare a coefficienti razionali. La somma alternata dei ranghi dell'omologia è `HomologicalComplex.homologyEulerChar`; stanno tutte e due nel file `Algebra/Homology/EulerCharacteristic.lean`. Il passo da una all'altra si basa su rango e nullità, `LinearMap.finrank_range_add_finrank_ker`, che serve nell'@exr:cell-lean-rank-nullity. I complessi CW sono `Topology.RelCWComplex` e `Topology.CWComplex`. Il grado di un'applicazione tra sfere, l'omologia cellulare e il teorema di approssimazione cellulare non sono ancora in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 2.2] tratta il grado e l'omologia cellulare come questo capitolo, con più esempi di strutture cellulari, e dimostra il teorema di approssimazione cellulare nella sua Sezione 4.1. Massey [@massey1991] costruisce tutta l'omologia a partire dai complessi CW e dalle catene cellulari, e il suo libro contiene molti calcoli con celle. Milnor [@milnor1965] definisce il grado di un'applicazione differenziabile contando le controimmagini di un valore regolare con i segni, come nel @lem:cell-local-sum. Poi dimostra i teoremi di Hopf sui campi vettoriali e sul grado con pochissimi strumenti.
