---
title: Parallelogrammi e teorema della corda dei punti medi
source: content/S16-euclidean-geometry/05-parallelograms/index.md
source_hash: "536172ea"
translator: agent
reviewed_by: ""
---

Disegna quattro punti qualsiasi su un foglio di carta e uniscili uno dopo l'altro per formare un quadrilatero. Segna il punto medio di ogni lato e unisci in ordine i quattro punti medi. La @fig:pgm-opening mostra due tentativi. Il nuovo quadrilatero è un parallelogramma in entrambi i casi. Prova con un quadrilatero lungo e sottile, oppure con uno che ha una rientranza. Il risultato è comunque un parallelogramma.

::: figure fig:pgm-opening {fig=s16-pgm-opening width=0.83}
Due quadrilateri $ABCD$ e i quadrilateri $PQRS$ formati dai punti medi dei loro lati. (a) Un quadrilatero convesso. (b) Un quadrilatero con una rientranza in $D$. In entrambi, $PQRS$ sembra un parallelogramma.
:::

Un disegno non mostra perché succede, e non dimostra che succede per ogni quadrilatero. Ci vuole una dimostrazione. È breve, ma richiede due strumenti che non abbiamo ancora. Il primo è un insieme di criteri che stabiliscono quando un quadrilatero è un parallelogramma. Il secondo è il teorema della corda dei punti medi: il segmento che unisce i punti medi di due lati di un triangolo è parallelo al terzo lato ed è lungo la metà. Il capitolo costruisce i due strumenti e dimostra il risultato nella @sec:pgm-intercepts.

In S7 hai incontrato il parallelogramma, il rettangolo, il rombo e il quadrato, e ne hai misurato lati e angoli. Qui dimostriamo le loro proprietà a partire dagli assiomi e verifichiamo ogni teorema inverso. Alcuni inversi sono veri e altri sono falsi, e bisogna sapere quali.

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare che un parallelogramma ha lati opposti uguali, angoli opposti uguali e diagonali che si dimezzano a vicenda;
2. dimostrare che un quadrilatero è un parallelogramma con uno dei quattro criteri;
3. riconoscere un rettangolo, un rombo e un quadrato dalle loro diagonali, e fornire un controesempio per ogni inverso falso;
4. dimostrare il teorema della corda dei punti medi e il suo inverso, e usarli per trovare lunghezze;
5. dimostrare che rette parallele che staccano segmenti uguali su una trasversale staccano segmenti uguali su ogni trasversale, e usarlo per dividere un segmento in parti uguali;
6. dimostrare che i punti medi dei lati di un quadrilatero formano un parallelogramma.

## Che cosa ti serve

Dal Capitolo 1 servono gli assiomi di separazione del piano e del goniometro (@def:prf-axiom-plane e @def:prf-axiom-protractor). Dal Capitolo 2 servono i criteri LAL, ALA e LLL. Dal Capitolo 3 servono i criteri per le rette parallele (@thm:pll-alternate-parallel e @cor:pll-corresponding-parallel) e il fatto che rette parallele formano angoli alterni uguali (@thm:pll-parallel-alternate). Servono inoltre l'Assioma 6 (@def:pll-axiom-parallel), i poligoni convessi (@def:pll-convex) e la somma degli angoli di un quadrilatero (@thm:pll-polygon-sum). Da S7, Capitolo 3, servono i nomi dei quadrilateri speciali.

::: note {for=teachers}
Il capitolo riguarda gli inversi. Ogni proprietà di un parallelogramma ha un inverso che è un criterio, e ogni criterio di un rettangolo o di un rombo ha parenti falsi, che gli studenti credono veri guardando le figure. Il @pit:pgm-false-converses raccoglie i controesempi e l'@exr:pgm-true-false li esercita. Le dimostrazioni richiedono anche attenzione alle due parti di una retta. Una figura mostra che le diagonali di un parallelogramma si intersecano, ma questo va dimostrato, e il @lem:pgm-diagonals lo fa con l'assioma del goniometro. Una classe può accettare il lemma e leggerne la dimostrazione più tardi. Il teorema della corda dei punti medi (@thm:pgm-midpoint) ha la dimostrazione più lunga del capitolo; vale la pena svolgerla su due colonne alla lavagna. Le Sezioni 1 e 2 occupano due lezioni, la Sezione 3 una, la Sezione 4 una e la Sezione 5 una o due. Il Capitolo 6 usa il teorema del fascio di parallele (@thm:pgm-equal-intercepts) per avviare la teoria dei triangoli simili.
:::
