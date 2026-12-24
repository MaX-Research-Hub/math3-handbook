---
title: "Perché tre rette si incontrano in un punto? I centri di un triangolo"
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/index.md
source_hash: "56b247c7"
translator: agent
reviewed_by: ""
---

La pagina iniziale di questo libro ha posto una domanda. Ritaglia un triangolo di carta. Piegalo lungo una retta che passa per un vertice, in modo che il lato opposto cada su se stesso. Riaprilo e ripeti per gli altri due vertici. Le tre pieghe si incontrano in un punto (@fig:ctr-opening (a)). In un triangolo allungato, con un angolo ottuso, le pieghe non si incontrano sulla carta. Le rette delle pieghe, tracciate sul tavolo, si incontrano comunque in un punto (@fig:ctr-opening (b)).

::: figure fig:ctr-opening {fig=s16-ctr-opening width=0.87}
Le tre pieghe di un triangolo di carta. Ogni piega passa per un vertice ed è perpendicolare al lato opposto. I segmenti tratteggiati prolungano un lato oltre la carta. In ogni triangolo le tre pieghe si incontrano nel punto $H$.
:::

Due rette non parallele si incontrano sempre. Tre rette di solito no: due si incontrano e la terza non passa per quel punto. Dietro le pieghe c'è quindi un motivo. Un disegno può mostrare il punto per un triangolo, entro lo spessore di una linea a matita. Non può mostrarlo per tutti i triangoli.

Un triangolo ha quattro punti di questo tipo e ciascuno risponde a una domanda dello stesso genere. Gli assi dei tre lati si incontrano in un punto, le bisettrici degli angoli si incontrano in un punto e le rette dai vertici ai punti medi dei lati opposti si incontrano in un punto. Le pieghe della carta sono il quarto caso. Ogni dimostrazione usa un teorema di un capitolo precedente: i luoghi geometrici del Capitolo 4, il teorema della corda dei punti medi del Capitolo 5 e i triangoli simili del Capitolo 6. Nella @sec:ctr-orthocentre rispondiamo alla domanda sulle pieghe e nella @sec:ctr-euler-line scopriamo che tre dei quattro punti stanno sempre su una retta.

## Obiettivi

Dopo questo capitolo saprai:

1. dire che cosa significa che tre rette sono concorrenti e dimostrarlo trovando il punto su due delle rette e verificandolo sulla terza;
2. dimostrare che gli assi dei lati di un triangolo si incontrano nel centro della circonferenza per i vertici, e trovare questo punto per triangoli acutangoli, rettangoli e ottusangoli;
3. dimostrare che le bisettrici degli angoli si incontrano nel centro della circonferenza tangente ai tre lati, e trovare il suo raggio dall'area;
4. dimostrare che le mediane si incontrano in un punto che divide ciascuna nel rapporto $2 : 1$;
5. dimostrare che le altezze si incontrano in un punto, e spiegare le pieghe della carta della pagina iniziale;
6. dimostrare che il circocentro, il baricentro e l'ortocentro stanno sulla retta di Eulero, con $GH = 2\,OG$.

## Che cosa ti serve

Dal Capitolo 1 servono il teorema di Pasch (@exr:prf-pasch) e le parti di una retta (@lem:prf-ray-one-side). Dal Capitolo 3 servono l'assioma delle parallele (@def:pll-axiom-parallel) e i suoi corollari sulle rette parallele e perpendicolari. Dal Capitolo 4 servono il teorema dell'asse del segmento (@thm:iso-perp-bisector), il teorema della bisettrice (@thm:iso-angle-bisector) e la distanza più breve da una retta (@thm:iso-shortest). Dal Capitolo 5 servono il teorema della corda dei punti medi (@thm:pgm-midpoint) e le proprietà del parallelogramma (@thm:pgm-properties), e dal Capitolo 6 i criteri AA e LAL per la similitudine (@thm:smr-aa e @thm:smr-sas).

::: note {for=teachers}
Il capitolo ha un solo metodo, esposto nell'@rem:ctr-method: trova il punto su due delle rette e dimostra che ha la proprietà che definisce la terza retta. Ognuno dei quattro teoremi principali lo usa. Le dimostrazioni sono brevi perché i Capitoli 4-6 hanno già fatto il lavoro. La @sec:ctr-concurrent aggiunge due lemmi sulle rette che si incrociano dentro un triangolo. Colmano una lacuna che la maggior parte dei libri scolastici lascia aperta, ma la classe può accettarli e tornare più tardi alle dimostrazioni. La dimostrazione dell'incentro verifica la condizione sui piedi nel @thm:iso-angle-bisector (b), come aveva promesso il Capitolo 4. La dimostrazione dell'ortocentro con un triangolo più grande (@thm:ctr-orthocentre) piace alla maggior parte degli studenti; conviene chiedere prima di provare una dimostrazione diretta. Carta, forbici e una squadretta bastano per l'introduzione, e la classe può piegare tutti e quattro i tipi di rette (@exr:ctr-folds). Le Sezioni 1 e 2 occupano ciascuna una lezione, le Sezioni 3-5 ciascuna una lezione, e la Sezione 6 una lezione con la circonferenza dei nove punti come argomento supplementare.
:::
