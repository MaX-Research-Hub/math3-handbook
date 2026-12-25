---
title: Note
source: content/N4-ordinary-differential-equations/10-lyapunov/notes.md
source_hash: "e95893ec"
translator: agent
reviewed_by: ""
---

## Storia

Aleksandr Ljapunov difese la sua tesi di dottorato sul problema generale della stabilità del moto nel 1892, in russo. Una versione francese apparve nel 1907, e una traduzione inglese della versione francese a cura di A. T. Fuller apparve nel 1992 [@lyapunov1992]. Ljapunov studia un dato moto di un sistema meccanico e i moti perturbati che partono lì vicino, attraverso le deviazioni $x_1, \dots, x_n$ dal moto dato. Dà due metodi. Il primo sviluppa le soluzioni in serie ed è vicino alla linearizzazione del Capitolo 9. Il secondo, oggetto di questo capitolo, usa una funzione $V$ delle deviazioni e il segno della sua derivata lungo le equazioni. Ljapunov dimostra teoremi sulla stabilità, sulla stabilità asintotica e sull'instabilità con queste funzioni, e mostra che un sistema lineare le cui radici caratteristiche hanno parti reali negative ha una funzione quadratica di questo tipo. L'@exr:lyap-lyapunov-paper legge questi risultati.

L'idea alla base del secondo metodo è più antica. Un minimo dell'energia potenziale di un sistema meccanico senza attrito è un equilibrio stabile, perché l'energia si conserva. Questo è il caso della @prop:lyap-hamiltonian con l'energia come $H$. Ljapunov sostituì l'energia con una qualsiasi funzione con i segni opportuni.

Il teorema della sezione 10.7 porta il nome di Nikolaj Chetaev, che sostituì la condizione di Ljapunov su tutto un intorno dell'equilibrio con una condizione su una regione $G$. Il @cor:lyap-lasalle-asymptotic porta spesso il nome di Evgenij Barbashin e Nikolaj Krasovskii. Krasovskii trovò anche la funzione $\lVert \mathbf{f} \rVert^2$ dell'@exr:lyap-krasovskii.

Joseph LaSalle pubblicò il principio di invarianza nel 1960 [@lasalle1960], e lo usò per stimare i bacini di attrazione. Il principio tolse la necessità di una funzione di Ljapunov stretta in molti problemi di meccanica e di ingegneria, dove l'attrito agisce solo su alcune variabili, come nel pendolo smorzato. L'@exr:lyap-lasalle-paper legge il suo articolo.

## Dove porta questo capitolo

Il Capitolo 11 traccia i ritratti di fase dei sistemi nel piano e usa le funzioni di questo capitolo per determinare dove vanno le orbite. Il Capitolo 12 studia i punti limite del @lem:lyap-limit-set nel piano, e dimostra il teorema di Poincaré e Bendixson: un'orbita limitata senza equilibri nel suo insieme limite tende a un'orbita periodica. La circonferenza dell'@ex:lyap-lasalle-circle e il bordo del bacino nell'@exr:lyap-compute sono orbite di questo tipo.

N10 tratta i sistemi dinamici in generale. Dimostra integralmente il teorema di Hartman e Grobman che la @sec:lzn-hartman-grobman enuncia, e le sue varietà stabili descrivono i bordi dei bacini, come l'asse $x_2$ nell'@ex:lyap-gradient-two-wells. C24 usa le funzioni di Ljapunov e il principio di LaSalle per progettare una retroazione che rende stabile un equilibrio, e il suo regolatore quadratico lineare risolve un'equazione di Riccati, una parente dell'equazione di Ljapunov. P4 usa funzioni che decrescono in media lungo una catena di Markov, nello spirito di questo capitolo, per dimostrare che la catena ritorna a un insieme finito.

## Altri libri

[@hirsch2013, Capitolo 9] tratta la stabilità degli equilibri con funzioni di Ljapunov, sistemi gradiente e sistemi hamiltoniani nel piano, con molte figure e il pendolo smorzato. [@teschl2012, Capitolo 6] tratta la stabilità dei punti fissi di un flusso, il metodo di Ljapunov e gli insiemi limite delle orbite per sistemi in $\mathbb{R}^n$.

Mathlib non ha una teoria della stabilità degli equilibri né funzioni di Ljapunov. Ha le matrici definite positive, `Matrix.PosDef`, il contesto del @thm:lyap-equation. La soluzione dell'@exr:lyap-lean usa `HasDerivAt.pow`, `HasDerivAt.add` e `antitone_of_hasDerivAt_nonpos` [@mathlib2026].
