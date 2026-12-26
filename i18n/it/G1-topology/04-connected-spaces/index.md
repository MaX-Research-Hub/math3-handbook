---
title: Spazi connessi e connessi per archi
source: content/G1-topology/04-connected-spaces/index.md
source_hash: "7124bdcf"
translator: agent
reviewed_by: ""
---

Uno spazio è tutto d'un pezzo quando non è l'unione di due insiemi aperti non vuoti e disgiunti. Lo è in un senso più forte quando due suoi punti qualsiasi sono uniti da un cammino continuo. In N3 abbiamo incontrato tutte e due le idee per gli spazi metrici, e abbiamo incontrato uno spazio che ha la prima proprietà ma non la seconda: la curva sinusoidale del topologo della @fig:tcon-opening.

::: figure fig:tcon-opening {fig=g1-tcon-opening width=0.85}
La curva sinusoidale del topologo: il grafico $G$ di $\sin(1/x)$ per $0 < x \le 1$, insieme al segmento $J$ da $(0, -1)$ a $(0, 1)$. Lo spazio è connesso e ha due componenti per archi, $G$ e $J$.
:::

In questo capitolo estendiamo queste idee agli spazi topologici. Le definizioni e molte dimostrazioni di N3 usano solo insiemi aperti, quindi passano senza modifiche. Con i nuovi spazi nascono nuove domande. Un prodotto di infiniti spazi connessi è connesso nella topologia prodotto, ma può non esserlo nella topologia box. Uno spazio si spezza in componenti, e anche in quasi-componenti, e le due divisioni possono essere diverse. Uno spazio può essere connesso per archi e avere lo stesso punti in cui gli intorni piccoli non sono connessi, come lo spazio pettine. Il capitolo si chiude con la connessione come strumento per dimostrare che due spazi non sono omeomorfi.

## Obiettivi

Dopo questo capitolo saprai:

- verificare la connessione di uno spazio con gli insiemi clopen o con le applicazioni in $\{ 0, 1 \}$, e usare immagini, unioni e chiusure di insiemi connessi;
- dimostrare che un prodotto di spazi connessi è connesso, e trovare una separazione di $\mathbb{R}^\omega$ nella topologia box;
- trovare le componenti, le quasi-componenti e le componenti per archi di uno spazio;
- distinguere la connessione locale dalla connessione, con lo spazio pettine come esempio;
- usare la connessione e i punti di taglio per dimostrare che due spazi non sono omeomorfi.

## Prerequisiti

Da N3 servono le separazioni, gli insiemi connessi, le componenti, i cammini e i punti di taglio (@def:mcon-separation, @def:mcon-connected, @def:mcon-component, @def:mcon-path-connected, @def:mcon-cut-point), con i sottoinsiemi connessi di $\mathbb{R}$ (@thm:mcon-intervals) e la curva sinusoidale del topologo (@prop:mcon-sine-curve). Dai Capitoli da 1 a 3 servono gli insiemi chiusi, la chiusura, le basi, le applicazioni continue, gli omeomorfismi, i sottospazi, i prodotti e i quozienti (@def:tsp-closed, @def:tsp-closure, @def:tsp-basis, @def:tmap-continuous, @def:tmap-homeomorphism, @def:spq-subspace, @def:spq-product, @def:spq-box, @def:spq-quotient).
