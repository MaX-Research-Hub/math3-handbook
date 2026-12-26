---
title: Note
source: content/N2-multivariable-calculus/09-lagrange/notes.md
source_hash: "2680e093"
translator: agent
reviewed_by: ""
---

## Storia

Joseph-Louis Lagrange introdusse i moltiplicatori nella sua Méchanique analitique del 1788, un libro di meccanica senza una sola figura [@lagrange1788]. Un sistema di corpi con vincoli, come aste di lunghezza fissa o una perlina su un filo, è in equilibrio quando le forze compiono lavoro nullo in ogni movimento che i vincoli consentono. Lagrange scrisse ogni vincolo come un'equazione $g = 0$, aggiunse ogni $g$ moltiplicato per un fattore incognito al lavoro delle forze, e poi trattò tutte le coordinate come libere. I fattori incogniti si rivelarono essere le forze con cui i vincoli agiscono, la stessa interpretazione della @prop:lag-multiplier-rate. In seguito usò lo stesso metodo per i valori massimo e minimo delle funzioni.

Il metodo fu usato per più di un secolo prima che le sue condizioni fossero rese precise. La dimostrazione della @sec:lag-theorem richiede il teorema delle funzioni implicite, che divenne un teorema con una dimostrazione solo nel XIX secolo. I vincoli con disuguaglianze arrivarono con i problemi di ottimizzazione del XX secolo. William Karush enunciò le condizioni dell'@rem:lag-kkt nella sua tesi di laurea a Chicago nel 1939 [@karush1939]. Fritz John dimostrò la forma debole dell'@exr:lag-degenerate, con un fattore anche su $\nabla f$, nel 1948, e Harold Kuhn e Albert Tucker pubblicarono le condizioni nel 1951 [@kuhn1951]. Per anni le condizioni portarono soltanto i nomi di Kuhn e Tucker, finché la tesi di Karush non divenne nota.

## Dove porta

Il Capitolo 10 avvia la teoria dell'integrazione in più variabili, e il Capitolo 11 usa il determinante jacobiano, che nasce dalle stesse idee di questo capitolo. I volumi di geometria descrivono l'insieme $\{\mathbf{g} = \mathbf{c}\}$ con gradienti indipendenti come una varietà, e la condizione del @thm:lagrange-several-constraints dice che $df$ si annulla sul suo spazio tangente. Il calcolo delle variazioni usa moltiplicatori che sono funzioni, non numeri, per problemi come la curva di data lunghezza che racchiude la massima area. Il volume C4, *Ottimizzazione*, dimostra le condizioni di Karush, Kuhn e Tucker, studia la dualità, in cui i moltiplicatori diventano le incognite di un secondo problema, e trasforma le equazioni di questo capitolo in algoritmi.

## Altri libri

[@spivak1965, Capitolo 5] dimostra il teorema con più vincoli come esercizio sulle varietà. [@lebl2023, Capitolo 8] dimostra il teorema delle funzioni implicite sul quale si fonda la nostra dimostrazione. Mathlib enuncia il teorema nella forma dell'@exr:lag-degenerate: in un estremo locale su un insieme di livello, una combinazione non nulla delle derivate di $f$ e dei vincoli è zero, come `IsLocalExtrOn.exists_multipliers_of_hasStrictFDerivAt` [@mathlib2026].
