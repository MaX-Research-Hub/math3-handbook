---
title: "Il tipo identità e uno sguardo all'univalenza"
source: content/F7-type-theory/11-identity-types/index.md
source_hash: "9c28fd4e"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 dichiarava l'uguaglianza come una famiglia induttiva con un unico costruttore, e il Capitolo 9 la verificava in un kernel. Questo capitolo si chiede che cosa sia una dimostrazione di $a = b$ e dà due risposte. In Lean una dimostrazione di un'equazione non porta alcuna informazione: un'equazione è una proposizione, e due qualsiasi sue dimostrazioni sono uguali. Nella teoria dei tipi di Martin-Löf una dimostrazione di un'equazione può portare informazione, e l'immagine giusta è un cammino tra due punti di uno spazio, come nella @fig:idty-opening.

::: figure fig:idty-opening {fig=f7-idty-opening width=1.0}
Due punti $a$ e $b$ di uno spazio con un buco, e due cammini $p$ e $q$ da $a$ a $b$. Ogni cammino è una dimostrazione di $\mathrm{Id}_A(a, b)$. A sinistra i due cammini passano dalla stessa parte del buco, e un'omotopia, disegnata come la striscia colorata, trasforma $p$ in $q$: è una dimostrazione di $\mathrm{Id}_{\mathrm{Id}_A(a, b)}(p, q)$. A destra passano da parti diverse, e nessuna omotopia li collega.
:::

Il capitolo enuncia le regole del tipo identità con il suo eliminatore J, dimostra per induzione sui cammini che i cammini formano un gruppoide, e sposta i termini lungo i cammini con il trasporto. Poi si chiede se due dimostrazioni qualsiasi di un'equazione siano uguali. Le regole non rispondono, come mostra un modello di Hofmann e Streicher. Lo stesso vale per l'estensionalità funzionale. L'ultima parte legge i tipi come spazi, definisce le equivalenze ed enuncia l'assioma di univalenza di Voevodsky, che afferma che tipi equivalenti sono uguali. L'univalenza contraddice Lean, e il capitolo lo dimostra in Lean. Il pacchetto Go `examples/F7/idty` aggiunge il tipo identità al kernel del Capitolo 9 e verifica per induzione sui cammini le dimostrazioni delle leggi del gruppoide.

## Obiettivi

Dopo questo capitolo sei in grado di:

- enunciare le regole del tipo identità, con J e la sua regola di calcolo, e usare l'induzione sui cammini;
- dimostrare le leggi del gruppoide dei cammini, e calcolare il trasporto lungo un cammino;
- enunciare l'unicità delle dimostrazioni di identità e l'assioma K, dimostrare che sono equivalenti, e dire perché le regole non le dimostrano;
- dire che cosa aggiunge l'estensionalità funzionale e dove Lean la ottiene;
- definire tipi contraibili, proposizioni, insiemi e applicazioni bi-invertibili, ed enunciare l'assioma di univalenza;
- dimostrare che l'univalenza è incoerente con Lean, e dire che cosa usa Mathlib al suo posto.

## Prerequisiti

Da F4 ti servono l'uguaglianza in Lean e la riscrittura come eliminazione (@prop:tac-rw-is-eq-rec), e l'estensionalità funzionale dai quozienti (@prop:sfq-funext-from-quot). Dal Capitolo 7 ti servono i tipi Π (@def:dept-pi), i tipi Σ (@def:dept-sigma) e la conversione (@def:dept-conversion). Dal Capitolo 8 ti servono i ricursori (@def:indt-recursor) e le famiglie induttive (@def:indt-family). Dal Capitolo 9 ti servono le regole del calcolo (@def:cic-judgement) e il suo kernel (@alg:cic-kernel).
