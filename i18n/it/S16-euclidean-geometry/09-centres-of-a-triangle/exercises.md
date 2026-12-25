---
title: Esercizi
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/exercises.md
source_hash: "218f955c"
translator: agent
reviewed_by: ""
---

::: exercise exr:ctr-match {level=1}
Indica il centro del triangolo $ABC$ che risponde a ciascuna domanda, e le tre rette che vi si incontrano.

(a) Dove si dovrebbe scavare un pozzo perché sia alla stessa distanza da tre villaggi in $A$, $B$ e $C$?

(b) Dove sta il centro dello stagno rotondo più grande in un campo a forma di $ABC$?

(c) In quale punto un triangolo di cartoncino sta in equilibrio sulla punta di una matita?

(d) Dove si incontrano le tre pieghe della pagina iniziale?
:::

::: exercise exr:ctr-right-numbers {level=1}
Un triangolo $ABC$ ha un angolo retto in $C$, con $CA = 9$ cm e $CB = 12$ cm.

(a) Trova l'ipotenusa e il raggio della circonferenza circoscritta.

(b) Dove si trova l'ortocentro?

(c) Trova la distanza da $C$ al baricentro.

(d) Trova il raggio della circonferenza inscritta.
:::

::: exercise exr:ctr-median-lengths {level=1}
In un triangolo $ABC$ con baricentro $G$, le mediane sono $AD$, $BE$ e $CF$.

(a) Se $AG = 10$ cm, trova $GD$ e $AD$.

(b) Se $GE = 2.5$ cm, trova $BE$.

(c) Se $CF = 13.5$ cm, trova $CG$.
:::

::: exercise exr:ctr-inradius-numbers {level=1}
Trova il raggio della circonferenza inscritta nel triangolo con i lati

(a) 5 cm, 12 cm e 13 cm;

(b) 13 cm, 14 cm e 15 cm, la cui area è $84\ \text{cm}^2$;

(c) 6 cm, 6 cm e 6 cm, la cui area è $9\sqrt{3}\ \text{cm}^2$.
:::

::: exercise exr:ctr-draw {level=1}
Disegna un triangolo con lati di 6 cm, 7 cm e 8 cm con riga e compasso. Costruisci il circocentro $O$ con due assi, il baricentro $G$ con due mediane e l'ortocentro $H$ con due altezze. Misura $OG$ e $GH$, e confronta il loro rapporto con il @thm:ctr-euler-line. Poi disegna la terza retta di ciascun tipo come verifica.
:::

::: exercise exr:ctr-folds {level=1}
Ritaglia un triangolo di carta.

(a) Porta $A$ su $B$ e segna la piega. Quale retta del triangolo è la piega? Fai lo stesso per $B$ e $C$, e per $C$ e $A$. Quale centro ottieni?

(b) Piega lungo una retta per $A$, in modo che il lato $AB$ cada sul lato $AC$. Quale retta è la piega? Quale centro danno le tre pieghe di questo tipo?

(c) Come puoi piegare le tre mediane?
:::

::: exercise exr:ctr-euler-coordinates {level=2}
Sia $A = (0, 0)$, $B = (8, 0)$ e $C = (2, 6)$.

(a) Trova il baricentro $G$.

(b) Trova il circocentro $O$ come punto d'incontro degli assi del segmento di $AB$ e $AC$.

(c) Trova l'ortocentro $H$ come punto d'incontro delle altezze da $C$ e da $A$.

(d) Verifica che $O$, $G$ e $H$ sono allineati e che $GH = 2\,OG$.
:::

::: exercise exr:ctr-collinear {level=2}
Siano $A$, $B$ e $C$ tre punti distinti su una retta $\ell$. Il Capitolo 8 mostra con il @cor:cir-line-twice che nessuna circonferenza passa per tutti e tre. Dimostralo di nuovo con gli assi di $AB$ e $BC$.
:::

::: exercise exr:ctr-right-converse {level=2}
In un triangolo $ABC$, il circocentro $O$ è il punto medio di $AB$. Allora $\angle C = 90^\circ$ per il @cor:cir-semicircle (a). Dimostralo di nuovo senza circonferenze: usa i triangoli isosceli $OAC$ e $OBC$.
:::

::: exercise exr:ctr-six-triangles {level=2}
Le tre mediane dividono un triangolo $ABC$ in sei triangoli piccoli. Dimostra che i sei triangoli hanno la stessa area. Parti dai triangoli $GBD$ e $GDC$, che hanno basi uguali e la stessa altezza.
:::

::: exercise exr:ctr-median-strips {level=2}
Nel triangolo $ABC$ con la mediana $AD$, una retta parallela a $BC$ incontra $AB$ in $P$, $AC$ in $Q$ e $AD$ in $R$. Dimostra che $PR = RQ$. Questo è il passo sulle strisce nell'@rem:ctr-balance.
:::

::: exercise exr:ctr-centroid-mean {level=2}
Siano $A = (x_1, y_1)$, $B = (x_2, y_2)$ e $C = (x_3, y_3)$. Usa il punto medio $D$ di $BC$ e il fatto che $G$ si trova a due terzi del cammino da $A$ a $D$ per dimostrare che
$$ G = \left( \tfrac{1}{3}(x_1 + x_2 + x_3), \ \tfrac{1}{3}(y_1 + y_2 + y_3) \right) . $$
:::

::: exercise exr:ctr-obtuse-h {level=2}
Sia $\angle C$ del triangolo $ABC$ ottuso, e sia $P$ il piede dell'altezza da $A$ sulla retta $BC$. Dimostra che $P$ appartiene alla semiretta opposta a $CB$, quindi $P$ non sta sul lato $BC$. Usa il @cor:pll-one-obtuse.
:::

::: exercise exr:ctr-incentre-euler {level=2}
Sia $AB = AC$ in un triangolo $ABC$ non equilatero. Dimostra che l'incentro sta sulla retta di Eulero.
:::

::: exercise exr:ctr-student-gap {level=2}
Uno studente dimostra il @thm:ctr-incentre in questo modo: «Le bisettrici di $\angle B$ e $\angle C$ si incontrano in $I$. Per il @thm:iso-angle-bisector (a), $I$ è alla stessa distanza dai tre lati. Per il @thm:iso-angle-bisector (b), $I$ sta sulla bisettrice di $\angle A$.» Lo studente disegna un triangolo con $\angle A = 120^\circ$. Che cosa deve verificare lo studente prima di usare la parte (b) in $A$? Perché un punto interno a un angolo di $120^\circ$ può essere alla stessa distanza dalle rette delle due semirette senza stare sulla bisettrice? In che modo la dimostrazione del testo evita questa verifica?
:::

::: exercise exr:ctr-circumcentre-position {level=3}
Sia $O$ il circocentro di un triangolo $ABC$, e supponi che $O$ non stia sulla retta $AB$. Usa il teorema dell'angolo alla circonferenza (@thm:cir-inscribed) per dimostrare: se $\angle C < 90^\circ$, allora $C$ e $O$ stanno dalla stessa parte della retta $AB$; se $\angle C > 90^\circ$, stanno da parti opposte. Deduci che il circocentro di un triangolo acutangolo è interno al triangolo.
:::

::: exercise exr:ctr-centroid-parallelogram {level=3}
Dai una seconda dimostrazione che le mediane $BE$ e $CF$ si incontrano in un punto $G$ con $BG = 2\,GE$. Siano $P$ e $Q$ i punti medi di $GB$ e $GC$. Mostra con il teorema della corda dei punti medi che $FE$ e $PQ$ sono entrambe parallele a $BC$ e lunghe la metà, e che $FPQE$ è un parallelogramma; puoi assumere che $FPQE$ sia convesso. Poi usa le sue diagonali.
:::

::: exercise exr:ctr-orthocentre-swap {level=3}
Sia $H$ l'ortocentro del triangolo acutangolo $ABC$. Dimostra che $A$ è l'ortocentro del triangolo $HBC$. Quali sono gli ortocentri dei triangoli $HCA$ e $HAB$?
:::

::: exercise exr:ctr-equal-centres {level=3}
Dimostra che un triangolo è equilatero in ciascuno di questi casi.

(a) Il baricentro e l'ortocentro sono lo stesso punto.

(b) Il circocentro e l'ortocentro sono lo stesso punto.

(c) L'incentro e il baricentro sono lo stesso punto.
:::

::: exercise exr:ctr-tangent-lengths {level=3}
La circonferenza inscritta di $ABC$ tocca i lati $BC$, $CA$, $AB$ in $X$, $Y$, $Z$. Poni $a = BC$, $b = CA$, $c = AB$ e $s = \tfrac{1}{2}(a + b + c)$.

(a) Dimostra che $AY = AZ$, $BZ = BX$ e $CX = CY$.

(b) Dimostra che $AY = s - a$, e trova $BX$ e $CX$ nello stesso modo.

(c) Per il triangolo con lati 5, 12 e 13, trova le tre parti di ciascun lato.
:::

::: exercise exr:ctr-largest-circle {level=3}
Sia $P$ un punto interno al triangolo $ABC$, con le distanze $d_a$, $d_b$, $d_c$ dalle rette $BC$, $CA$, $AB$. Dimostra che $a\, d_a + b\, d_b + c\, d_c = 2 \operatorname{area}(ABC)$. Concludi che se una circonferenza con centro $P$ e raggio $\rho$ sta dentro il triangolo, allora $\rho \le r$. Quindi la circonferenza inscritta è la circonferenza più grande interna al triangolo.
:::

::: exercise exr:ctr-nine-point {level=4}
Sia $ABC$ un triangolo con ortocentro $H$, e siano $D$, $E$, $F$ i punti medi di $BC$, $CA$, $AB$. Siano $K$, $L$, $M$ i punti medi di $AH$, $BH$, $CH$. Supponi che $H$ non sia un vertice.

(a) Dimostra che $FEML$ è un rettangolo. Usa il teorema della corda dei punti medi nei triangoli $ABC$, $HBC$ e $ABH$.

(b) Dimostra nello stesso modo che $DFKM$ è un rettangolo.

(c) I due rettangoli hanno la diagonale comune $FM$. Concludi che $D$, $E$, $F$, $K$, $L$, $M$ stanno sulla circonferenza di diametro $FM$, e che $DK$ è anche un diametro.

(d) Sia $P$ il piede dell'altezza da $A$. Usa la @prop:ctr-right-triangle nel triangolo $KPD$ per dimostrare che $P$ sta sulla stessa circonferenza. Per gli altri due piedi si procede allo stesso modo.

(e) La dimostrazione del @thm:ctr-euler-line dà $AH \parallel OD$ e $AH = 2\,OD$ quando $O$ non sta sulla retta $AD$. Usa i parallelogrammi $AKDO$ e $KHDO$ per dimostrare che il centro della circonferenza è il punto medio di $OH$ e che il suo raggio è $\tfrac{1}{2} R$.
:::

## Parliamone

1. Un amico disegna dieci triangoli, e in ciascuno le tre mediane sembrano incontrarsi. Discuti che cosa mostrano i disegni e che cosa non possono mostrare. Usa il @pit:ctr-drawing.
2. Spiega a un compagno perché la dimostrazione del @thm:ctr-orthocentre ha bisogno dell'assioma delle parallele, e quale passo della dimostrazione del @thm:ctr-circumcentre ne ha bisogno anche lui.
3. Progetto: disegna un grande triangolo acutangolo su un foglio A3, e segna i quattro centri e la circonferenza dei nove punti. Poi sposta un vertice passo dopo passo finché il triangolo diventa ottusangolo, e registra come si muove ciascun centro.
