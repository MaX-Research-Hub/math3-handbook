---
title: Note
source: content/G4-manifolds/11-frobenius/notes.md
source_hash: "5f8012f8"
translator: agent
reviewed_by: ""
---

## Storia

Il problema di Pfaff chiede come scrivere una $1$-forma, o un sistema di esse, con il minor numero possibile di funzioni, e quando un'equazione $\theta = 0$ ha varietà integrali di una data dimensione. Jacobi e Clebsch lo studiarono attraverso sistemi di equazioni lineari alle derivate parziali del primo ordine. Clebsch chiamò completo un sistema di questo tipo quando le parentesi dei suoi operatori sono combinazioni degli operatori stessi, e nel 1866 mostrò come integrare i sistemi completi [@clebsch1866]. Deahna aveva già dimostrato nel 1840 che un sistema di equazioni totali ha varietà integrali sotto la condizione di involutività [@deahna1840] (@exr:frb-deahna1840).

Frobenius diede un trattamento completo nel 1877 [@frobenius1877], con la covariante bilineare di una $1$-forma, che divenne $d\theta$. Dimostrò il teorema che oggi porta il suo nome e le forme normali delle $1$-forme (@exr:frb-frobenius1877). Hawkins ricostruisce questo lavoro e la sua influenza sul calcolo delle forme esterne di Cartan [@hawkins2005]. Cartan iniziò la teoria dei sistemi differenziali esterni nei suoi articoli sui sistemi di Pfaff [@cartan1899; @cartan1901], e la costruì sulla versione dell'@eq:frb-differential-ideal. Il suo libro del 1945 la raccoglie [@cartan1945].

Reeb fondò lo studio delle foliazioni nella sua tesi, diretta da Ehresmann, discussa nel 1948 e pubblicata nel 1952 [@reeb1952]. Contiene la foliazione di $S^3$ della @sec:frb-foliations e il teorema di stabilità dell'@exr:frb-reeb1952. Raševskij nel 1938 [@rashevsky1938] e Chow nel 1939 [@chow1939] dimostrarono in modo indipendente che, se le parentesi generano tutto, le curve tangenti a una distribuzione uniscono due punti qualsiasi.

## Dove porta

Il Capitolo 12 usa il teorema di Frobenius per trovare il sottogruppo connesso di un gruppo di Lie con una data algebra di Lie. I campi invarianti a sinistra a valori in una sottoalgebra generano una distribuzione involutiva, e la foglia per l'identità è il sottogruppo. G8 mette le connessioni sui fibrati vettoriali. Una connessione definisce una distribuzione di piani orizzontali, e la sua curvatura misura quanto questi piani non sono involutivi. Le strutture di contatto, di cui $\ker(dz - y \, dx)$ è il modello locale, sono l'oggetto della geometria di contatto in G16. L'auto della @sec:frb-holonomy è un primo esempio della teoria del controllo di C24, dove il teorema di Chow è il criterio fondamentale di controllabilità.

## Altri libri

[@lee2013, Capitolo 19] è la fonte più vicina. Dimostra il teorema di Frobenius locale con i flussi che commutano, e il teorema globale con le foglie. [@arnold1989, Appendice 4] tratta le strutture di contatto e il problema di Pfaff con la geometria della meccanica in primo piano. Mathlib contiene la parentesi di Lie di campi vettoriali su uno spazio normato come `VectorField.lieBracket`, con la sua identità di Leibniz (@exr:frb-lean), e la parentesi su varietà come `VectorField.mlieBracket` [@mathlib2026]. Non contiene ancora né distribuzioni, né foliazioni, né il teorema di Frobenius.
