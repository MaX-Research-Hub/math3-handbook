---
title: Note
source: content/N1-calculus/09-taylor/notes.md
source_hash: "58c9650d"
translator: agent
reviewed_by: ""
---

## Storia

Brook Taylor pubblicò la serie che porta il suo nome nel 1715, nel suo libro *Methodus incrementorum directa et inversa*. La ottenne come limite di una formula per differenze finite e non si chiese se la serie convergesse. Gregory, Newton, Leibniz, Johann Bernoulli e de Moivre avevano trovato forme della serie prima di lui [@oconnor2000t]. Nel 1772 Lagrange la chiamò il principio fondamentale del calcolo differenziale.

Lagrange cercò di fondare l'intero calcolo sulle serie di potenze, nel suo *Théorie des fonctions analytiques* del 1797, e definì le derivate di $f$ come i coefficienti della sua serie [@oconnor1999l]. In quest'opera diede anche il resto del @thm:taylor-lagrange, usando come strumento il teorema di Lagrange [@hairer2008]. Cauchy diede la seconda forma del resto negli anni 1820. Diede inoltre la funzione $\exp(-1/x^2)$ dell'@ex:tay-flat, mostrando così che una funzione non è sempre la somma della sua serie di Taylor [@hairer2008]. Questo mise fine al programma di Lagrange.

La dimostrazione dell'@exr:tay-e-irrational che $e$ è irrazionale è di solito attribuita a Joseph Fourier. Nella sua tesi del 1895, Émile Borel dimostrò che ogni successione di numeri reali è la successione delle derivate in un punto di una funzione liscia [@borel1895]. Questo è l'@exr:tay-borel. La tesi, con Darboux come relatore, contiene anche il teorema di copertura ora chiamato di Heine-Borel [@oconnor2008b].

## Dove porta questo capitolo

Il Capitolo 13 usa il resto per stimare l'errore dei metodi numerici: la regola dei trapezi e la regola di Simpson, e il metodo di Newton. Il Capitolo 15 studia la serie di Taylor come serie di potenze, con il suo raggio di convergenza, e dà condizioni alle quali una funzione liscia è la somma della sua serie di Taylor. Il Capitolo 16 dimostra le proprietà di $\exp$, $\sin$ e $\cos$ che gli esempi di questo capitolo utilizzano. In più variabili il criterio della derivata seconda usa la matrice delle derivate seconde, e le funzioni a campana dell'@exr:tay-bump sono uno strumento fondamentale dell'analisi sulle varietà.

## Altri libri

Spivak [@spivak2008, Capitolo 20] dà il teorema di Taylor con la forma di Lagrange, di Cauchy e integrale del resto, il calcolo di $e$, e molti esercizi. Abbott [@abbott2015, Capitolo 6] dimostra la forma di Lagrange con il teorema del valor medio generalizzato, e discute $\exp(-1/x^2)$ con le serie di potenze. Rudin [@rudin1976, Capitolo 5] dimostra il teorema di Taylor con la forma di Lagrange in poche righe, come Teorema 5.15. Hairer e Wanner [@hairer2008] mostrano come questi risultati sono nati dai calcoli di Newton, Eulero e Lagrange.
