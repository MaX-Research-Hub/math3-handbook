---
title: Note
source: content/G1-topology/12-function-spaces/notes.md
source_hash: "c7a72ac7"
translator: agent
reviewed_by: ""
---

## Storia

Giulio Ascoli nel 1884 e Cesare Arzelà nel 1895 studiarono famiglie di curve su un intervallo e trovarono la condizione che divenne l'equicontinuità [@ascoli1884; @arzela1895]. Il loro teorema era un enunciato sulle successioni, e le topologie di questo capitolo arrivarono dopo. La tesi di René Baire del 1899 studiò i limiti puntuali di funzioni continue [@baire1899], il primo indizio che la convergenza puntuale richiede più delle successioni.

Ralph Fox introdusse la topologia compatto-aperta in un breve articolo del 1945 [@fox1945]. Chiese una topologia su uno spazio di applicazioni in cui le omotopie coincidano con i cammini, come nella @prop:fsp-homotopy-paths. La topologia compatto-aperta va bene per un dominio localmente compatto, e Witold Hurewicz chiese a Fox degli altri domini. Fox dimostrò che per un dominio metrico separabile non va bene nessuna topologia, a meno che il dominio non sia localmente compatto. Richard Arens studiò la stessa topologia nel 1946 sotto il nome di $k$-topologia [@arens1946]. Dimostrò che per uno spazio localmente compatto è la topologia più grossolana per cui la valutazione è continua (@exr:fsp-arens-paper). Il termine «currying» viene dal logico Haskell Curry, che usava applicazioni di una variabile alla volta nella logica combinatoria.

## Dove porta questo capitolo

G5 costruisce il gruppo fondamentale a partire dalle classi di omotopia di lacci, e la @prop:fsp-homotopy-paths permette di leggere un'omotopia di lacci come un cammino in uno spazio di lacci. La legge esponenziale non vale per certi spazi che non sono localmente compatti. Per questo la topologia algebrica lavora spesso con gli spazi compattamente generati, per i quali un prodotto modificato e una topologia compatto-aperta modificata fanno valere la legge per tutti questi spazi. N7 usa $C(K)$ con la norma del sup come primo esempio di spazio di Banach, e il teorema di Ascoli ne dà gli insiemi compatti e gli operatori compatti delle equazioni integrali. F6 legge la legge esponenziale $C(X \times Y, Z) \cong C(X, C(Y, Z))$ come un'adiunzione, e una categoria in cui questa legge vale per tutti gli oggetti è cartesiamente chiusa.

## Altri libri

Munkres tratta la convergenza puntuale e compatta, la topologia compatto-aperta e il teorema di Ascoli nelle Sezioni 45-47 del Capitolo 7 [@munkres2000]. Engelking tratta la topologia della convergenza puntuale nella Sezione 2.6 e la topologia compatto-aperta nella Sezione 3.4, con la legge esponenziale e il teorema di Ascoli [@engelking1989]. In Mathlib il tipo `C(X, Y)` ha la topologia compatto-aperta `ContinuousMap.compactOpen`, e per un codominio metrico la topologia della convergenza compatta è `ContinuousMap.compactConvergenceUniformSpace` [@mathlib2026]. La valutazione è `continuous_eval`, le due metà della legge esponenziale sono `ContinuousMap.curry` e `ContinuousMap.uncurry`, e `Homeomorph.curry` è l'omeomorfismo della legge quando $X$ e $Y$ sono tutti e due localmente compatti. Le omotopie sono `ContinuousMap.Homotopy`, e il teorema della Sezione 5 è `ArzelaAscoli.isCompact_closure_of_isClosedEmbedding` e `BoundedContinuousFunction.arzela_ascoli`.
