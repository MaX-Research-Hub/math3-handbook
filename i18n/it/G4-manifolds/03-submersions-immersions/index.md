---
title: Submersioni, immersioni ed embedding
source: content/G4-manifolds/03-submersions-immersions/index.md
source_hash: "3714f542"
translator: agent
reviewed_by: ""
---

Un'applicazione liscia può non essere un diffeomorfismo in molti modi. La curva della @fig:sie-opening (a) ha una velocità che non si annulla mai, ma passa due volte per un punto. La retta del riquadro (b) si avvolge attorno a un toro e non si chiude mai, quindi torna infinite volte vicino a ognuno dei suoi punti. Le circonferenze del riquadro (c) sono le fibre di un'applicazione dalla sfera $S^3$ alla sfera $S^2$, e due qualsiasi di esse sono allacciate. Tutte e tre le applicazioni hanno differenziali di rango massimo possibile, eppure si comportano in modi diversi.

::: figure fig:sie-opening {fig=g4-sie-opening width=1.0}
(a) La figura a otto $\beta(t) = (\sin 2t, \sin t)$ per $-\pi < t < \pi$. Tutti e due gli estremi dell'intervallo portano al punto $\beta(0)$. (b) La retta $t \mapsto (t, \sqrt{2}\,t)$ sul toro, disegnata nel quadrato unitario con i lati opposti incollati, per $0 \le t \le 10$. (c) Sei fibre dell'applicazione di Hopf $S^3 \to S^2$ dopo una proiezione stereografica di $S^3$ in $\mathbb{R}^3$, con la circonferenza unitaria e l'asse verticale, che sono due fibre in più.
:::

Questo capitolo classifica le applicazioni lisce secondo il rango dei loro differenziali. Un'immersione ha un differenziale iniettivo in ogni punto, e una submersione ha un differenziale suriettivo. Il teorema del rango dice che un'applicazione di rango costante somiglia a una proiezione lineare in carte opportune. Da esso vengono i due modi di trovare sottovarietà: come immagini di embedding e come insiemi di livello di valori regolari. Il secondo modo mostra che le sfere, i gruppi ortogonali e i gruppi lineari speciali sono varietà, senza scrivere esplicitamente carte. Il capitolo si conclude con le sottovarietà immerse, come la retta del riquadro (b), e il loro posto tra le applicazioni lisce.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il rango di un'applicazione liscia in carte e trovare i suoi punti critici;
- enunciare il teorema del rango e scrivere le forme locali di immersioni e submersioni;
- decidere se un'immersione iniettiva è un embedding, verificando se è propria o usando la compattezza;
- dimostrare che un sottoinsieme è una sottovarietà regolare, mediante carte adattate, mediante grafici o mediante insiemi di livello regolari;
- calcolare la dimensione e gli spazi tangenti di $O(n)$, $SO(3)$, $SL(n, \mathbb{R})$ e $O(2, 1)$;
- usare le sezioni locali di submersioni e dimostrare che l'applicazione di Hopf è una submersione che ha per fibre circonferenze;
- distinguere sottovarietà regolari e immerse, e sapere quando un'applicazione in una sottovarietà è liscia;
- calcolare il rango di un differenziale con i valori singolari e le fibre dell'applicazione di Hopf, con un programma.

## Prerequisiti

Dal Capitolo 2 servono le applicazioni lisce e i differenziali (@def:tgt-smooth-map, @def:tgt-differential), la regola della catena (@thm:tgt-chain-rule), la matrice di un differenziale in carte (@prop:tgt-jacobian) e il teorema della funzione inversa per le varietà (@thm:tgt-inverse-function). Dal Capitolo 1 servono le sfere, il toro e $SO(3)$ come varietà (@thm:smf-sphere, @ex:smf-torus, @thm:smf-so3). Da N2 servono il teorema della funzione inversa (@thm:inverse-function), i [[regular-value|valori regolari]] di applicazioni tra insiemi aperti (@def:regular-value) e lo spazio tangente di un insieme di livello (@prop:tangent-space-kernel). Da G1 servono gli [[top-embedding|embedding]] (@def:tmap-embedding) e le [[proper-map|applicazioni proprie]] (@def:tcpt-proper). Da A1 serve il [[rank-of-map|rango]] di un'applicazione lineare (@def:rank-of-map).
