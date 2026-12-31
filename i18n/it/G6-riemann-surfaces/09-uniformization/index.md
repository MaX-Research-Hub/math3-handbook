---
title: Il teorema di uniformizzazione
source: content/G6-riemann-surfaces/09-uniformization/index.md
source_hash: "3a4682d9"
translator: agent
reviewed_by: ""
---

Esistono molte superfici di Riemann, ma solo tre sono semplicemente connesse: la sfera $\mathbb{P}^1$, il piano $\mathbb{C}$ e il disco $\mathbb{D}$ (@fig:unfm-opening). Questo è il teorema di uniformizzazione. In questo capitolo lo dimostriamo con i potenziali. Una carica puntiforme sulla superficie dà una funzione armonica reale, e la funzione armonica dà un'applicazione olomorfa nel disco. Quando questa carica non può esistere, un dipolo dà un'applicazione nella sfera. Ne segue che ogni superficie di Riemann è un quoziente di uno dei tre modelli e ha una metrica a curvatura costante.

::: figure fig:unfm-opening {fig=g6-unfm-opening width=1}
Le tre superfici di Riemann semplicemente connesse. (a) La sfera, a curvatura positiva. (b) Il piano, a curvatura $0$. (c) Il disco con la sua metrica iperbolica, a curvatura negativa. Le curve sono geodetiche nelle metriche della Sezione 9.7, tratteggiate sul retro della sfera.
:::

La Sezione 9.1 mostra che i tre modelli sono diversi e dà lo schema della dimostrazione. La Sezione 9.2 definisce le funzioni subarmoniche su una superficie, e la Sezione 9.3 le usa per costruire funzioni armoniche. La Sezione 9.4 dice quali superfici hanno una funzione di Green, il potenziale di una carica puntiforme. La Sezione 9.5 dimostra il teorema. La Sezione 9.6 elenca le superfici di Riemann che non sono ricoperte dal disco, e la Sezione 9.7 studia le metriche conformi e dimostra il teorema di Picard. La Sezione 9.8 è un collegamento con il teorema di Gauss-Bonnet.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare con funzioni subarmoniche e applicare il principio del massimo su una superficie;
- usare il metodo di Perron per costruire funzioni armoniche, su una superficie e su una griglia con il pacchetto Go `uniformize`;
- stabilire per superfici semplici se hanno una funzione di Green;
- spiegare la dimostrazione del teorema di uniformizzazione in tutti e due i suoi casi;
- trovare il modello che ricopre una data superficie di Riemann;
- calcolare la curvatura di una metrica conforme e le distanze nel semipiano;
- dimostrare il piccolo teorema di Picard con un'applicazione di rivestimento.

## Prerequisiti

Da questo volume servono la forma locale delle applicazioni olomorfe (@thm:rsurf-local-normal-form), l'operatore $\star$ (@def:sdf-star), l'applicazione dei periodi (@thm:sdf-period-map) e i differenziali con poli assegnati (@thm:hodg-singularities). Dal volume N5 servono il problema di Dirichlet e il principio di Harnack per i dischi (@thm:harm-dirichlet-disc, @thm:harm-harnack-principle), il teorema di rappresentazione conforme di Riemann (@thm:rmt-riemann-mapping), il lemma di Schwarz-Pick (@thm:conf-schwarz-pick) e il teorema di Liouville (@thm:cif-liouville). Dal volume G5 servono i sollevamenti e i rivestimenti semplicemente connessi (@cor:covr-simply-connected-lift, @thm:covr-universal), e dal volume G4 il teorema di Stokes (@thm:stk-stokes). Nessuna dimostrazione usa i Capitoli da 6 a 8.
