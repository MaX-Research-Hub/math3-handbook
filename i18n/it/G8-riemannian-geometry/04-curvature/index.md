---
title: Curvatura
source: content/G8-riemannian-geometry/04-curvature/index.md
source_hash: "7e7a3f17"
translator: agent
reviewed_by: ""
---

In questo capitolo $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$ per la connessione di Levi-Civita $\nabla$, e con questo segno la sfera unitaria ha curvatura $+1$. La domanda è quanto di una metrica resta quando si possono scegliere le coordinate. In un punto si può dare alla matrice $(g_{ij})$ la forma della matrice identità, e se ne possono annullare le derivate prime. Le derivate seconde sono troppe. La @fig:rcur-count le conta.

::: figure fig:rcur-count {fig=g8-rcur-count width=1.0}
I numeri che descrivono una metrica in un punto. (a) Per $n = 2, 3, 4$: i valori $g_{ij}$, le loro derivate prime e le loro derivate seconde (barre), e la parte di ognuna che un cambio di coordinate può eliminare (in grigio). (b) Ciò che resta dopo il miglior cambio, per $n = 2$ a $6$: nulla nei primi due gruppi, e $\frac{1}{12} n^2(n^2 - 1)$ numeri nel terzo.
:::

Per $n = 2$ resta un numero, ed è la curvatura gaussiana. Per $n = 3$ ci sono $6$ numeri, e per $n = 4$ ce ne sono $20$. Sono le componenti di un tensore.

Le Sezioni da 4.2 a 4.4 trovano questo tensore, i suoi valori sui piani e le sue medie. Le Sezioni 4.5 e 4.6 lo leggono da palle piccole e da sottovarietà. Le Sezioni 4.7 e 4.8 lo calcolano, e la Sezione 4.9 dimostra il teorema di Gauss-Bonnet.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una metrica è piatta;
- calcolare la curvatura sezionale, di Ricci e scalare di prodotti, prodotti distorti e metriche conformi;
- scomporre il tensore di curvatura in parte scalare, parte di Ricci e parte di Weyl;
- leggere la curvatura da palle piccole e da una seconda forma fondamentale;
- calcolare la curvatura di metriche biinvarianti e della base di una submersione riemanniana;
- dimostrare il teorema di Gauss-Bonnet per una superficie compatta astratta.

## Prerequisiti

I Capitoli 1 e 2: prodotti distorti, la [[riemannian-submersion|submersione riemanniana]], la [[levi-civita-connection|connessione di Levi-Civita]] e la [[curvature-of-connection|curvatura di una connessione]]. Capitolo 3: l'applicazione esponenziale (@def:rgeo-exp), le coordinate normali (@prop:rgeo-normal-coordinates) e le palle piccole (@thm:rgeo-locally-shortest). Da G3: la [[gauss-curvature|curvatura gaussiana]] e la [[second-fundamental-form|seconda forma fondamentale]] di una superficie in $\mathbb{R}^3$. Da A2: il quadrato esterno di uno spazio vettoriale. Da G4: il teorema di Stokes, le partizioni dell'unità e le triangolazioni.
