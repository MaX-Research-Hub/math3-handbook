---
title: Note
source: content/N2-multivariable-calculus/02-open-sets-continuity/notes.md
source_hash: "c7fad418"
translator: agent
reviewed_by: ""
---

## Storia

Georg Cantor introdusse i punti di accumulazione di un insieme di numeri nel 1872, in un articolo sulle serie trigonometriche, e negli anni successivi studiò gli insiemi chiusi e la loro struttura. Eduard Heine dimostrò nel 1872 che una funzione continua su un intervallo chiuso e limitato è uniformemente continua, il @thm:uniform-continuity-rn in una variabile.

La versione della compattezza con i ricoprimenti nacque dallo stesso circolo di idee. Nel 1895 Émile Borel dimostrò che ogni ricoprimento di un intervallo chiuso e limitato mediante una successione di intervalli aperti ammette un sottoricoprimento finito, come passo del suo lavoro sulle serie di funzioni [@borel1895]. Henri Lebesgue lo dimostrò per ogni famiglia di intervalli aperti nelle sue lezioni sull'integrazione [@lebesgue1904], con il ragionamento dell'@exr:top-lebesgue-number. Maurice Fréchet usò la parola compatto nella sua tesi del 1906 per gli insiemi in cui ogni successione ammette una sottosuccessione convergente, la definizione della @def:compact-rn [@frechet1906].

Felix Hausdorff prese gli insiemi aperti come punto di partenza nel 1914 [@hausdorff1914]. Definì uno spazio tramite i suoi intorni e gli assiomi che essi soddisfano, dando così inizio alla topologia generale. Gli insiemi connessi per cammini derivano dallo studio delle curve, e la nozione di insieme connesso nel senso dell'@rem:top-connected risale a Nels Lennes nel 1911 e a Hausdorff.

## Dove porta

Il Capitolo 3 studia i cammini dotati di velocità, le curve in $\mathbb{R}^n$. Il Capitolo 4 definisce le derivate nei punti di un insieme aperto, poiché serve una palla attorno al punto per confrontare $\mathbf{f}(\mathbf{a} + \mathbf{h})$ con $\mathbf{f}(\mathbf{a})$ in ogni direzione. La ricerca di massimi e minimi nei Capitoli 7 e 9 parte dal @thm:extreme-value-rn. Una funzione continua su un insieme compatto ammette un massimo, e tale massimo si trova in un punto critico all'interno o sul bordo. Il Capitolo 10 usa il @thm:uniform-continuity-rn per integrare funzioni continue su scatole. Volumi successivi di analisi e topologia definiscono gli insiemi aperti negli spazi metrici e negli spazi topologici, dove la compattezza tramite ricoprimenti e tramite successioni in generale non coincide più.

## Altri libri

[@spivak1965, Capitolo 1] definisce la compattezza tramite ricoprimenti aperti e dimostra con essi il teorema di Heine-Borel, in poche pagine. [@rudin1976, Capitoli 2 e 4] tratta insiemi aperti, insiemi compatti e insiemi connessi in uno spazio metrico, poi la continuità, e dimostra i risultati di questo capitolo in quella generalità. Mathlib li enuncia per spazi topologici e metrici, con `IsOpen`, `IsClosed`, `IsCompact` e `IsPathConnected` [@mathlib2026].
