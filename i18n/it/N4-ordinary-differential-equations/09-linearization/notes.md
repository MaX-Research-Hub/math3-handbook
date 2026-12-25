---
title: Note
source: content/N4-ordinary-differential-equations/09-linearization/notes.md
source_hash: "356c93a6"
translator: agent
reviewed_by: ""
---

## Storia

La memoria di Henri Poincaré sulle curve definite da un'equazione differenziale [@poincare1881a] studia l'equazione $\frac{dx}{X} = \frac{dy}{Y}$ nel piano attraverso i suoi punti singolari, gli zeri di $X$ e $Y$. Li classifica con i termini lineari nei tipi che chiama cols, nœuds, foyers e centres, i nostri punti di sella, nodi, fuochi e centri. Osserva che in un centro i termini lineari non decidono, il che è il problema della @prop:lzn-center-fails. La tesi di A. M. Ljapunov del 1892, punto di partenza del Capitolo 10, dimostrò che i segni delle parti reali degli autovalori decidono la stabilità quando nessuno di essi è $0$. Il teorema della varietà stabile risale a J. Hadamard (1901) e O. Perron (1928), che lo dimostrarono con i due metodi di questo capitolo. Hadamard muoveva i grafici con il flusso, come nella @fig:lzn-graph-transform. Perron usò un'equazione integrale per le soluzioni limitate, come nella dimostrazione della @prop:lzn-planar-saddle.

Il @thm:lzn-hartman-grobman fu trovato indipendentemente da D. M. Grobman [@grobman1959] in una breve nota sui Doklady e da Philip Hartman [@hartman1960]. Hartman lo dimostrò prima per le applicazioni vicino a un punto fisso e poi per i flussi, e l'@exr:lzn-hartman-paper segue il suo articolo. Eberhard Hopf dimostrò il teorema sulla nascita di orbite periodiche nel 1942, per sistemi in qualsiasi dimensione, dopo i casi piani di Poincaré e di A. A. Andronov. Il suo articolo è tradotto, con note sugli sviluppi successivi, nel libro di Marsden e McCracken [@marsden1976].

W. O. Kermack e A. G. McKendrick [@kermack1927] scrissero il modello SIR nel 1927. Il loro articolo ammette tassi che dipendono dal tempo trascorso dall'infezione. Nel caso di tassi costanti dimostra il teorema di soglia. Un'epidemia cresce solo quando la densità di individui suscettibili supera $\gamma / \beta$. Alla fine ne lascia sotto la soglia circa quanti ce n'erano sopra. Gli autori confrontarono il modello con i decessi nella peste di Bombay del 1905-06 (@exr:lzn-kermack-paper).

## Dove porta questo capitolo

Il Capitolo 10 sostituisce la linearizzazione con le funzioni di Ljapunov, che gestiscono equilibri come quelli della @prop:lzn-center-fails, e stimano l'ampiezza del bacino di attrazione che il @thm:lzn-attracting lascia indeterminata. Il Capitolo 11 traccia i ritratti di fase dei sistemi piani, dove le varietà stabile e instabile dei punti di sella separano le regioni con destini diversi, come nella @fig:lzn-competition e nella @fig:lzn-stable-manifold. Il Capitolo 12 studia le orbite periodiche, come quelle nate in una biforcazione di Hopf, e la loro stabilità. N10 estende l'iperbolicità dagli equilibri alle orbite periodiche e agli insiemi invarianti con dinamica caotica, dove le varietà stabile e instabile di un punto di sella possono intersecarsi. Porta anche più avanti la teoria delle biforcazioni. Gli strumenti di questo capitolo provengono da volumi precedenti. A2 dà la decomposizione di Jordan e le norme vicino al raggio spettrale, N2 la matrice jacobiana e il teorema della funzione implicita, e N3 il principio di contrazione.

## Altri libri

[@teschl2012, Capitolo 9] tratta il comportamento locale vicino ai punti fissi. La sezione 9.1 dimostra la stabilità dei sistemi lineari. La sezione 9.2 dimostra il teorema della varietà stabile in $\mathbb{R}^n$ con un'equazione integrale di Ljapunov-Perron, come nella @prop:lzn-planar-saddle. La sezione 9.3 dimostra il teorema di Hartman-Grobman con l'applicazione al tempo $1$, come abbozza l'@exr:lzn-hartman-paper.

Mathlib ha la derivata `fderiv` di un'applicazione tra spazi normati, e le regole per costruirla, come `HasFDerivAt.prodMk` per un'applicazione con due componenti, che l'@exr:lzn-lean usa insieme a `HasDerivAt.comp_hasFDerivAt` e `Real.hasDerivAt_sin`. Definisce i flussi su spazi topologici, `Flow`, e le semiconiugazioni e i fattori tra flussi, `Flow.IsSemiconjugacy` e `Flow.IsFactorOf`, di cui una coniugazione è il caso in cui l'applicazione è un omeomorfismo. Non ha un teorema di linearizzazione per gli equilibri, nessun teorema di Hartman-Grobman e nessun teorema della varietà stabile [@mathlib2026].
