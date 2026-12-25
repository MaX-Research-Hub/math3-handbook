---
title: "Chi è stato interrogato? Studi ed esperimenti"
source: content/S22-statistics/01-studies-experiments/index.md
source_hash: "4392b474"
translator: agent
reviewed_by: ""
---

Nel 1936 la rivista americana Literary Digest chiese agli elettori degli Stati Uniti chi avrebbero scelto come presidente: Franklin Roosevelt o Alf Landon. Inviò circa 10 milioni di schede e ne ricevette quasi 2.4 milioni di ritorno [@lusinchi2012]. Nessun sondaggio, prima o dopo di allora, ha avuto così tante risposte. La rivista previde che Landon avrebbe vinto con il 54% dei voti. Roosevelt vinse con circa il 61% [@lusinchi2012]. La @fig:sty-opening mostra il sondaggio e il risultato.

::: figure fig:sty-opening {fig=s22-sty-opening width=1}
La quota di voti per ciascun candidato nel sondaggio del Literary Digest e nelle elezioni del 1936, in percentuale. La parte bianca di ogni barra rappresenta gli altri candidati.
:::

Come può un sondaggio con 2.4 milioni di risposte indicare il vincitore sbagliato, quando un sondaggio di poche migliaia di persone spesso dà quello giusto? La risposta non sta nei calcoli. Sta nel modo in cui sono state scelte le persone e in chi ha deciso di rispondere. In questo capitolo ci chiediamo, prima di qualsiasi calcolo, da dove provengono i dati. Solo dati provenienti da un campione ben progettato possono descrivere una popolazione, e solo un esperimento controllato randomizzato può dimostrare che una cosa causa un'altra.

::: note {for=teachers}
Questo capitolo contiene poca algebra e molto ragionamento, ma ogni enunciato ha comunque una dimostrazione. Le dimostrazioni usano le combinazioni (Sezione 2), le medie ponderate (Sezioni 3 e 4) e la linearità del valore atteso (Sezione 5). Gli errori tipici sono la fiducia in un campione grande ma distorto e la conclusione su una relazione causale a partire da uno studio osservazionale. Chiedi «Chi è stato interrogato?» e «Chi ha scelto il trattamento?» ogni volta che compaiono dei dati.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. individuare la popolazione, il parametro, il campione e la statistica di uno studio;
2. descrivere un campione casuale semplice e un campione stratificato, e spiegare perché ogni membro della popolazione ha la stessa probabilità di essere scelto;
3. riconoscere la lista di campionamento di un'indagine e la distorsione da selezione, la distorsione da mancata risposta o quella dovuta alla formulazione delle domande;
4. distinguere uno studio osservazionale da un esperimento e individuare una variabile confondente che può spiegare una differenza;
5. descrivere un esperimento controllato randomizzato in doppio cieco e spiegare perché solo la randomizzazione ci permette di concludere che un trattamento causa un effetto.

## Che cosa ti serve

Da S13 servono la [[population|popolazione]], il [[sample-of-population|campione]], il [[biased-sample|campione distorto]] e il [[random-sample|campione casuale]] (@def:smp-population, @def:smp-biased, @def:smp-random), e la media di una popolazione composta da due parti (@prop:smp-parts). Da S21 serve il numero $\binom{N}{n}$ di combinazioni, il [[expected-value|valore atteso]] e la linearità del valore atteso. Da S20 servono le somme con il simbolo $\Sigma$.
