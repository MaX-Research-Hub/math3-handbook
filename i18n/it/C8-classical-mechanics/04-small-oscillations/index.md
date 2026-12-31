---
title: Piccole oscillazioni
source: content/C8-classical-mechanics/04-small-oscillations/index.md
source_hash: "a91b0dfc"
translator: agent
reviewed_by: ""
---

Sposta leggermente da un lato le due masse di un pendolo doppio e lascia andare. Il moto di solito sembra irregolare, ma due condizioni iniziali sono speciali. Se la asta inferiore si inclina $\sqrt2$ volte più dell'inferiore, dallo stesso lato, tutte e due le aste oscillano insieme con un unico ritmo lento. Se si inclina $\sqrt2$ volte verso l'altro lato, oscillano in opposizione con un unico ritmo più veloce. La @fig:sosc-opening mostra tutte e due le forme. Ogni piccolo moto è vicino a una somma di questi due.

::: figure fig:sosc-opening {fig=c8-sosc-opening width=0.95}
Le due forme di moto di un pendolo doppio con masse uguali e aste uguali vicino alla quiete, nell'unità di tempo con $g/\ell = 1$. Ogni immagine mostra sette posizioni delle aste, equidistanti nel tempo su un semiperiodo, con gli angoli ingranditi. (a) Nel modo lento tutte e due le aste si inclinano dallo stesso lato. (b) Nel modo veloce si inclinano da lati opposti.
:::

Questo capitolo spiega queste forme per ogni sistema vicino a un equilibrio. Prima scopriamo quando un sistema resta vicino al suo equilibrio. Poi sostituiamo l'energia con la sua parte quadratica, e l'algebra lineare divide questa parte in oscillatori indipendenti, uno per ogni grado di libertà. Li calcoliamo per pendoli, una catena di masse e una molecola, e ci chiediamo come una molla più rigida o un vincolo li modifichi. Nelle ultime due sezioni una forza, o una variazione del sistema stesso, agisce con un ritmo fisso. Il secondo tipo può spingere un'altalena, o tenere in piedi un pendolo capovolto.

## Obiettivi

Dopo questo capitolo potrai:

- trovare gli equilibri di un sistema naturale, e dimostrare la stabilità in un minimo stretto;
- scrivere le equazioni lineari vicino a un equilibrio a partire da due matrici simmetriche;
- calcolare i modi normali e le pulsazioni, e riconoscere un modo nullo;
- spiegare i battimenti, e determinarne il periodo;
- stimare la pulsazione più bassa, e dire come una molla più rigida o un vincolo sposta le pulsazioni;
- trovare la risposta a una forza periodica, in risonanza e lontano da essa;
- decidere la stabilità di un'equazione $q'' = -c(t)q$ con coefficiente periodico da una sola traccia.

## Prerequisiti

Dal Capitolo 2 ti servono i [[natural-mechanical-system|sistemi meccanici naturali]] (@def:lagm-natural-system), le loro equazioni del moto (@eq:lagm-natural-equations) e la loro energia (@thm:lagm-energy). Da A1 ti servono la [[quadratic-form|forma quadratica]] di una matrice simmetrica, le matrici [[positive-definite|definite positive]], la [[cholesky-factorization|fattorizzazione di Cholesky]], il teorema spettrale (@thm:spectral-real) e il [[rayleigh-quotient|rapporto di Rayleigh]] (@def:rayleigh-quotient). Da N4 ti servono la [[resonance|risonanza]] (@prop:lsys-resonance), la [[linearization|linearizzazione]] in un equilibrio (@def:lzn-linearization), i teoremi di Ljapunov e Chetaev (@thm:lyap-stability, @thm:lyap-chetaev), e la [[monodromy-matrix|matrice di monodromia]] (@def:lvar-monodromy) con l'[[hill-equation|equazione di Hill]] (@thm:lvar-hill).
