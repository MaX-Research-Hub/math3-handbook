---
title: "Perché la somma degli angoli di un triangolo è 180°?"
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/index.md
source_hash: "bfef6f81"
translator: agent
reviewed_by: ""
---

Mai disegna una stella a cinque punte con un solo tratto di penna, come nella @fig:asum-opening. Con il goniometro misura gli angoli alle cinque punte: $37^\circ$, $36^\circ$, $38^\circ$, $35^\circ$ e $34^\circ$. La somma è $180^\circ$. Kim disegna una stella larga e storta, e anche per le sue cinque punte la somma è circa $180^\circ$. È una coincidenza? Ben può disegnare una stella a cinque punte con somma $200^\circ$?

::: figure fig:asum-opening {fig=s12-asum-opening width=0.6}
Una stella a cinque punte, disegnata con un solo tratto. Il goniometro di Mai dà i cinque angoli alle punte. La loro somma è sempre $180^\circ$?
:::

Non è una coincidenza. In questo capitolo dimostri che gli angoli di ogni triangolo hanno per somma $180^\circ$. Da questo solo fatto trovi l'angolo esterno di un triangolo, gli angoli di ogni poligono e le piastrelle che ricoprono un pavimento. Anche il fatto sulle stelle segue da qui.

::: note {for=teachers}
In S7 gli studenti hanno misurato gli angoli dei triangoli, li hanno strappati e hanno visto una breve spiegazione con una forma a Z. In questo capitolo trasformiamo quella spiegazione in una dimostrazione che parte dai fatti del Capitolo 1. Mostriamo ogni passo e il fatto che lo giustifica: la parallela per un vertice esiste, gli angoli alterni interni sono uguali e gli angoli nel vertice formano un angolo piatto. Un errore comune è prendere una misura accurata, o un disegno, come una dimostrazione. Il triangolo su una palla, nella prima sezione, mostra perché non basta. Un secondo errore comune è contare $n$ triangoli in un poligono di $n$ lati, invece di $n - 2$. L'ordine dei risultati segue Euclide, Libro I, Proposizione 32 [@joyce1996c], e Kiselev [@kiselev2006].
:::

## Obiettivi

Dopo questo capitolo saprai:

- spiegare perché misurare o strappare gli angoli di un triangolo non dimostra che hanno per somma $180^\circ$;
- dimostrare la somma degli angoli di un triangolo a partire dai fatti sulle rette parallele, e dare il motivo di ogni passo;
- trovare gli angoli incogniti di un triangolo con la somma degli angoli, l'angolo esterno e un'equazione;
- trovare la somma degli angoli di un poligono e ogni angolo di un poligono regolare;
- usare gli angoli esterni di un poligono e decidere quali poligoni regolari ricoprono un pavimento.

## Prima di cominciare

Da S7 ti servono gli [[angle-turn|angoli]] in gradi, l'[[straight-angle|angolo piatto]], l'[[right-angle|angolo retto]], gli [[acute-angle|angoli acuti]] e [[obtuse-angle|ottusi]], e i tipi di triangoli. Ti servono anche i [[polygon|poligoni]], i [[regular-polygon|poligoni regolari]] e le [[diagonal|diagonali]]. Dal Capitolo 1 di questo libro ti servono gli [[alternate-angles|angoli alterni]] e gli [[corresponding-angles|angoli corrispondenti]], i teoremi sulle rette parallele, e la parallela per un punto (@thm:apl-one-parallel). Da S11 ti serve saper risolvere un'[[equation|equazione]] come $4x + 20 = 180$.
