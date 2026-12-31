---
title: Geometria combinatoria
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/index.md
source_hash: "aaf3d0cd"
translator: agent
reviewed_by: ""
---

Metti sette punti nel piano, a tre a tre non allineati. Traccia una retta per uno di essi, il perno, e fai ruotare la retta in senso orario. Quando la retta incontra un secondo punto, quel punto diventa il nuovo perno e la retta ruota attorno a esso. La @fig:cgeo-opening mostra questo mulino a vento in tre momenti. Possiamo scegliere il primo perno e la prima retta in modo che ogni punto diventi perno infinite volte? È il Problema 2 delle Olimpiadi del 2011, e la risposta è sì. La dimostrazione conta i punti su ciascun lato della retta.

::: figure fig:cgeo-opening {fig=d11-cgeo-opening}
Il mulino a vento su sette punti, a tre a tre non allineati. Primo riquadro: la retta ruota in senso orario attorno al perno $P$, con tre punti su ciascun lato. Secondo riquadro: la retta incontra il punto $Q$. Terzo riquadro: $Q$ è il nuovo perno e la retta ruota attorno ad esso, di nuovo con tre punti su ciascun lato.
:::

I problemi di questo capitolo riguardano punti, rette e poligoni, ma i loro ragionamenti provengono dai capitoli precedenti: una scelta estremale, un invariante, un conteggio, una colorazione e l'induzione. Di geometria ne serve poca. Usiamo rette e i loro due semipiani, angoli, aree e il fatto che un triangolo e un semipiano contengono ogni segmento tra due loro punti.

La Sezione 1 stabilisce quali punti di un insieme finito sono vertici del suo inviluppo convesso e calcola l'inviluppo con la catena monotona. La Sezione 2 conta le regioni determinate dalle rette e separa i punti rossi e blu delle Olimpiadi del 2013. La Sezione 3 fa ruotare rette attorno a punti: risolve il mulino a vento e trova una retta per un punto rosso e uno blu che dimezza entrambi i colori. La Sezione 4 suddivide poligoni in triangoli, colora i loro vertici e dimostra il teorema della galleria d'arte; si conclude con il poligono di 2006 lati delle Olimpiadi del 2006. La Sezione 5 dimostra la formula di Pick per l'area di un poligono a vertici interi incollando triangoli.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire quali punti di un insieme finito sono vertici del suo inviluppo convesso e calcolare l'inviluppo con la catena monotona;
- contare le regioni e le regioni limitate determinate da rette in posizione generale, e separare punti di due colori con rette;
- seguire una retta che ruota e usare il numero di punti sui suoi due lati come invariante;
- dividere ogni poligono in triangoli con diagonali, colorare i suoi vertici con tre colori e collocare guardie in una galleria;
- dimostrare la formula di Pick e stabilire quali punti a coordinate intere sono visibili dall'origine.

## Prerequisiti

Ti servono il [[extremal-principle|principio dell'estremo]] del Capitolo 4, il [[pigeonhole-principle|principio dei cassetti]] e i cinque punti della @prop:php-klein del Capitolo 5, e l'[[proof-by-induction|induzione]]. Da D1 ti servono le rette nel piano della @prop:lines-regions, gli [[tree|alberi]] e i [[planar-graph|grafi planari]] con il teorema di Jordan per i poligoni (@thm:col-jordan). La Sezione 5 usa il [[greatest-common-divisor|massimo comun divisore]] e il [[chinese-remainder-theorem|teorema cinese dei resti]]. Di poligoni convessi, inviluppi convessi e posizione generale usiamo solo quello che dicono le definizioni date nel testo.
