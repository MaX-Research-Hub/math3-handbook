---
title: Piattezza
source: content/A7-commutative-algebra/12-flatness/index.md
source_hash: "8a178f6c"
translator: agent
reviewed_by: ""
---

Un omomorfismo di anelli $A \to B$ dà una famiglia di anelli, le fibre $B \otimes_A k(\mathfrak{p})$, una per ogni primo $\mathfrak{p}$ di $A$. Le curve $xy = t$ formano una famiglia di questo tipo sulla retta dei valori di $t$. Per $t \ne 0$ la curva è un'iperbole, e per $t = 0$ è una coppia di rette, che è ancora una curva (@fig:flt-opening). Nello scoppiamento del piano nell'origine le fibre sono punti, tranne una che è una retta intera. La figura mostra una carta, con fibre vuote sopra $(0, b)$ per $b \neq 0$. Quale condizione su $A \to B$ permette la prima famiglia e vieta la seconda?

::: figure fig:flt-opening {fig=a7-flt-opening width=0.95}
A sinistra: le curve $xy = t$ per $t = -1$ (tratteggiata), $t = 0$ (spessa) e $t = 1$ (sottile). Ogni fibra è una curva. A destra: il piano $(x, u)$ con l'applicazione $(x, u) \mapsto (x, xu)$. La retta spessa $x = 0$ è la fibra sopra l'origine, e la fibra sopra $(1, 1)$ è un solo punto.
:::

La condizione è che $B$ sia un $A$-modulo piatto: il prodotto tensoriale con $B$ manda applicazioni iniettive in applicazioni iniettive. In questo capitolo controlliamo la piattezza con gli ideali e con le equazioni lineari, e dimostriamo che un modulo finitamente presentato è piatto esattamente quando è localmente libero. Poi si passa agli omomorfismi di anelli. Un omomorfismo piatto ha la proprietà del going down, e la dimensione dello spazio totale è la somma di quelle della base e della fibra. Così si chiarisce il caso di uguaglianza lasciato aperto dal Capitolo 7.

## Obiettivi

Dopo questo capitolo saprai:

- verificare la piattezza di un modulo con gli ideali dell'anello e con le relazioni lineari del modulo;
- stabilire quando un modulo finitamente presentato è piatto, controllando se è localmente libero o con i suoi ideali di Fitting;
- distinguere gli omomorfismi piatti dagli omomorfismi fedelmente piatti, e dimostrare che un omomorfismo locale piatto è suriettivo sugli spettri;
- dimostrare il going down per gli omomorfismi piatti, e calcolare dimensioni con $\dim B = \dim A + \dim B/\mathfrak{m}B$;
- dimostrare che il completamento di un anello noetheriano è piatto sull'anello;
- stabilire la piattezza su un dominio a ideali principali con la torsione, e verificarla su famiglie di curve.

## Prerequisiti

Da A6 servono il [[tensor-product-modules|prodotto tensoriale]] e la sua esattezza a destra (Capitolo 5), e i [[flat-module|moduli piatti]], gli [[injective-module|moduli iniettivi]] e i [[character-module|moduli dei caratteri]] (Capitolo 7). Servono anche i [[projective-module|moduli proiettivi]] (Capitolo 3), gli [[fitting-ideal|ideali di Fitting]] (Capitolo 8) e il lemma di Nakayama (Capitolo 12). L'@exr:flt-local-criterion usa moduli di lunghezza finita (Capitolo 9). Da A4 servono i moduli privi di torsione e la forma normale di Smith (Capitolo 9). Da questo volume servono lo [[prime-spectrum|spettro]] (Capitolo 1), la [[ring-localization|localizzazione]], le [[local-property|proprietà locali]] e le [[ring-map-fibre|fibre]] (Capitolo 2). Le sezioni successive usano il [[going-down|going down]] (Capitolo 5), la disuguaglianza per le fibre (Capitolo 7) e il [[adic-completion|completamento]] (Capitolo 8). Un esempio usa il [[hilbert-polynomial|polinomio di Hilbert]] (Capitolo 9), e una dimostrazione usa i domini di Dedekind (Capitolo 10).
