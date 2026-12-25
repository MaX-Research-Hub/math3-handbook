---
title: Massimo comune divisore e minimo comune multiplo
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/index.md
source_hash: "73269349"
translator: agent
reviewed_by: ""
---

Un pavimento è lungo 18 unità e largo 12 unità. Vuoi coprirlo con piastrelle quadrate uguali e non vuoi tagliarne nessuna. Quali piastrelle sono possibili e qual è la più grande? Una piastrella di lato 4 va bene per la larghezza 12, ma non per la lunghezza 18, come mostra la @fig:gcl-opening. Il lato di una piastrella deve dividere 18 e anche dividere 12. I numeri che dividono entrambi sono 1, 2, 3 e 6. Quindi la piastrella più grande ha lato 6 e 6 piastrelle coprono il pavimento.

::: figure fig:gcl-opening {fig=s10-gcl-opening width=0.9}
A sinistra: piastrelle di lato 6 coprono il pavimento di 18 per 12 senza tagli. A destra: piastrelle di lato 4 vanno bene per la larghezza ma non per la lunghezza, e avanza una striscia.
:::

Ecco una seconda domanda. L'autobus A parte dalla fermata ogni 4 minuti e l'autobus B ogni 6 minuti. Alle 08:00 partono insieme. Quando partiranno di nuovo insieme? Le partenze dell'autobus A sono a 4, 8, 12, 16, ... minuti dopo le 08:00, e le partenze dell'autobus B sono a 6, 12, 18, ... minuti dopo le 08:00. Il primo tempo comune a entrambi gli elenchi è 12. Quindi partiranno di nuovo insieme alle 08:12.

La prima domanda cerca il numero più grande che divide due numeri. La seconda cerca il numero più piccolo divisibile per entrambi. Questo capitolo dà un nome a questi numeri, mostra tre modi per trovarli e li usa per le frazioni.

::: note {for=teachers}
Il capitolo definisce il massimo comune divisore e il minimo comune multiplo a partire dagli elenchi, in modo che il significato sia chiaro prima di qualsiasi metodo. Poi li trova dalle scomposizioni in fattori primi (Capitolo 7) e infine con l'algoritmo di Euclide basato su sottrazioni e resti. L'algoritmo di Euclide è quello che usano i computer e non richiede scomposizioni. La relazione $\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b$ ha una spiegazione negli esponenti. Gli errori più comuni sono confondere le due idee, credere che il minimo comune multiplo sia sempre il prodotto e pensare che «primi tra loro» significhi «entrambi primi». Il capitolo lavora con numeri naturali. Le stesse idee per i numeri negativi sono rimandate ai libri successivi.
:::

## Obiettivi

Dopo questo capitolo saprai:

- trovare i divisori comuni e il massimo comune divisore di due numeri, e stabilire se due numeri sono primi tra loro;
- ridurre una frazione ai minimi termini usando il massimo comune divisore;
- trovare i multipli comuni e il minimo comune multiplo di due numeri, e usarlo per il denominatore comune;
- trovare il massimo comune divisore e il minimo comune multiplo dalle scomposizioni in fattori primi, e usare $\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b$;
- trovare il massimo comune divisore di due numeri con l'algoritmo di Euclide.

## Prima di cominciare

Ti servono le [[factorization-into-primes|scomposizioni in fattori primi]] del Capitolo 7. Ti servono anche i divisori, i multipli, la divisione con resto e le frazioni equivalenti dei libri precedenti. In questo capitolo, «numero» significa un numero naturale maggiore di 0, a meno che il testo non dica altro.
