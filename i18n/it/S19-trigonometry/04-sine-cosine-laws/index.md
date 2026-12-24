---
title: "Il teorema dei seni e il teorema del coseno"
source: content/S19-trigonometry/04-sine-cosine-laws/index.md
source_hash: "38839c42"
translator: agent
reviewed_by: ""
---

Due punti $A$ e $B$ si trovano sulla sponda di un lago (@fig:law-opening). Quanto distano l'uno dall'altro? Non puoi misurare attraverso l'acqua. Ma puoi raggiungere un punto $C$ sulla terraferma, misurare le distanze $CA$ e $CB$ e misurare l'angolo in $C$. Questi tre numeri fissano il triangolo $ABC$, per il criterio LAL di S16. Fissano quindi anche la lunghezza $AB$. La domanda è come calcolarla.

::: figure fig:law-opening {fig=s19-law-opening width=0.6}
Un lago tra $A$ e $B$. Sulla terraferma possiamo misurare $a = CB$, $b = CA$ e l'angolo $C$, ma non la distanza $AB$ attraverso l'acqua.
:::

Il triangolo $ABC$ non ha un angolo retto, quindi i metodi dei Capitoli 1 e 3 non si applicano direttamente. Questo capitolo presenta due teoremi che valgono in ogni triangolo. Il teorema dei seni mette in relazione ogni lato con il seno dell'angolo opposto. Il teorema del coseno è il teorema di Pitagora con un termine correttivo. Insieme risolvono ogni triangolo che i criteri di congruenza di S16 fissano.

::: note {for=teachers}
La Sezione 1 estende il seno, il coseno e la tangente ad angoli compresi tra $0^\circ$ e $180^\circ$, con un punto sul secondo lato dell'angolo. Il Capitolo 5 li estende di nuovo a tutti gli angoli, con la circonferenza goniometrica, e le due definizioni coincidono. La Sezione 2 dimostra la formula dell'area $\frac12 ab \sin C$ e il teorema dei seni, con il diametro $2R$ della circonferenza circoscritta. La Sezione 3 dimostra il teorema del coseno con le coordinate. La Sezione 4 risolve i triangoli nei quattro casi dei criteri di congruenza e tratta il caso di due lati e un angolo opposto a uno di essi, che può dare due triangoli. Chiedi agli studenti di disegnare questo caso con il compasso prima di fare i calcoli.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il seno, il coseno e la tangente di un angolo ottuso, e usare $\sin(180^\circ - \theta) = \sin \theta$ e $\cos(180^\circ - \theta) = -\cos \theta$;
2. trovare l'area di un triangolo da due lati e l'angolo compreso tra essi;
3. enunciare e dimostrare il teorema dei seni e il teorema del coseno;
4. scegliere il teorema giusto per risolvere un triangolo a partire da tre dei suoi elementi;
5. decidere quanti triangoli hanno due lati assegnati e un angolo assegnato opposto a uno di essi.

## Che cosa ti serve

Dal Capitolo 1 ti servono i tre rapporti (@def:rtt-trig) e l'identità $\sin^2 A + \cos^2 A = 1$ (@prop:rtt-basic). Dal Capitolo 2 ti servono i valori esatti degli angoli notevoli (@prop:spa-values). Da S16 ti servono i criteri di congruenza (@thm:cgr-sss, @thm:cgr-asa), l'area di un triangolo (@thm:ara-triangle), la formula della distanza (@cor:pyt-distance), la circonferenza circoscritta (@def:ctr-circumcentre) e i teoremi sugli angoli alla circonferenza (@thm:cir-inscribed, @cor:cir-semicircle, @thm:cir-cyclic).
