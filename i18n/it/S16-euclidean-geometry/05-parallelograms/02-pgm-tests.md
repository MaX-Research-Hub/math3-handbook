---
title: Criteri di un parallelogramma
source: content/S16-euclidean-geometry/05-parallelograms/02-pgm-tests.md
source_hash: "2d1eab5d"
translator: agent
reviewed_by: ""
---

Il @thm:pgm-properties parte da un parallelogramma e dimostra le proprietà che ne derivano. Gli inversi partono dalle proprietà. Se un quadrilatero ha i lati opposti uguali, è un parallelogramma? Un inverso di questo tipo è un criterio: ci permette di dimostrare che due coppie di rette sono parallele a partire da informazioni su lunghezze o angoli. Sappiamo già dal @pit:prf-converse-used che un inverso ha bisogno di una propria dimostrazione.

::: theorem thm:pgm-tests (Criteri per un parallelogramma)
Un quadrilatero $ABCD$ è un parallelogramma se vale una di queste condizioni:

(a) $ABCD$ è convesso, e tutte e due le coppie di lati opposti sono uguali: $AB = CD$ e $BC = DA$;

(b) $ABCD$ è convesso, e tutte e due le coppie di angoli opposti sono uguali: $\angle A = \angle C$ e $\angle B = \angle D$;

(c) le diagonali si dimezzano a vicenda: si incontrano in un punto $O$ con $AO = OC$ e $BO = OD$;

(d) $ABCD$ è convesso, e una coppia di lati opposti è uguale e parallela: $AB = CD$ e $AB \parallel DC$.
:::

La @fig:pgm-tests mostra i triangoli usati nelle dimostrazioni di (c) e (d).

::: figure fig:pgm-tests {fig=s16-pgm-tests width=0.83}
(a) Criterio (c): le diagonali si dimezzano a vicenda, e i triangoli $AOB$ e $COD$ sono congruenti. (b) Criterio (d): una coppia di lati è uguale e parallela, e la diagonale $AC$ dà due triangoli congruenti.
:::

::: proof
(c) Guarda la @fig:pgm-tests (a). Gli angoli $\angle AOB$ e $\angle COD$ sono angoli opposti al vertice, quindi sono uguali per il @thm:prf-vertical-angles. Con $AO = CO$ e $BO = DO$, il criterio LAL (@def:cgr-axiom-sas) dà $\triangle AOB \cong \triangle COD$. Quindi $\angle OAB = \angle OCD$, cioè $\angle CAB = \angle ACD$. Il segmento $BD$ incontra la retta $AC$ in $O$, quindi $B$ e $D$ stanno da parti opposte della retta $AC$ per l'Assioma 3(a). Quindi $\angle CAB$ e $\angle ACD$ sono angoli alterni rispetto alla trasversale $AC$ delle rette $AB$ e $DC$, e sono uguali. Per il @thm:pll-alternate-parallel, $AB \parallel DC$. Allo stesso modo i triangoli $AOD$ e $COB$ sono congruenti, e $AD \parallel BC$.

(a) Per il @lem:pgm-diagonals, $B$ e $D$ stanno da parti opposte della retta $AC$. Per il criterio LLL (@thm:cgr-sss), con $AB = CD$, $BC = DA$ e il lato comune $AC$, si ha $\triangle ABC \cong \triangle CDA$. Quindi $\angle BAC = \angle DCA$ e $\angle BCA = \angle DAC$. Sono due coppie di angoli alterni uguali, quindi $AB \parallel DC$ e $BC \parallel AD$ per il @thm:pll-alternate-parallel.

(b) Sia $\angle A = \angle C = \alpha$ e $\angle B = \angle D = \beta$. Gli angoli di un quadrilatero convesso hanno somma $360^\circ$ (@thm:pll-polygon-sum), quindi $2\alpha + 2\beta = 360^\circ$ e $\alpha + \beta = 180^\circ$. Ora $AB$ è una trasversale delle rette $AD$ e $BC$, e $C$ e $D$ stanno dalla stessa parte di $AB$ per la convessità. Quindi $\angle A$ e $\angle B$ sono angoli coniugati interni con somma $180^\circ$, e $AD \parallel BC$ per il @cor:pll-corresponding-parallel. Allo stesso modo $\angle A + \angle D = 180^\circ$ dà $AB \parallel DC$.

(d) Guarda la @fig:pgm-tests (b). Per il @lem:pgm-diagonals, $B$ e $D$ stanno da parti opposte della retta $AC$, quindi $\angle BAC$ e $\angle DCA$ sono angoli alterni delle rette parallele $AB$ e $DC$. Per il @thm:pll-parallel-alternate sono uguali. Con $AB = CD$ e il lato comune $AC$, il criterio LAL dà $\triangle BAC \cong \triangle DCA$. Quindi $\angle BCA = \angle DAC$, e questi angoli alterni danno $BC \parallel AD$ per il @thm:pll-alternate-parallel.
:::

Il criterio (c) non richiede l'ipotesi di convessità, perché il punto d'intersezione $O$ è dato. Gli altri tre criteri suppongono che il quadrilatero sia convesso, e il prossimo riquadro mostra che per (a) serve davvero.

::: pitfall pit:pgm-crossed (Quattro aste possono incrociarsi)
Prendi quattro aste, due di lunghezza 5 e due di lunghezza 3. Uniscile ad anello con le due aste lunghe opposte tra loro, come nella @fig:pgm-crossed (a). Il telaio $ABCD$ ha $AB = CD$ e $BC = DA$, ed è un parallelogramma. Ma le stesse quattro aste formano anche il telaio della @fig:pgm-crossed (b), dove i lati lunghi $AB$ e $CD$ si incrociano. Anche qui i lati opposti sono uguali, eppure $AB$ e $CD$ non sono paralleli, perché si incontrano. La dimostrazione di (a) si ferma al primo passo: qui $B$ e $D$ stanno dalla stessa parte della retta $AC$, e gli angoli uguali non sono angoli alterni. Dunque «lati opposti uguali» è un criterio solo per un quadrilatero convesso, o per uno la cui diagonale $AC$ abbia $B$ e $D$ da parti opposte.
:::

::: figure fig:pgm-crossed {fig=s16-pgm-crossed width=0.75}
Le stesse quattro aste, due di lunghezza 5 e due di lunghezza 3. (a) Un parallelogramma. (b) Un telaio incrociata con $AB = CD$ e $BC = DA$. I lati $AB$ e $CD$ si incrociano, quindi non è un parallelogramma.
:::

Criteri e proprietà insieme dicono: un quadrilatero convesso è un parallelogramma esattamente quando i suoi lati opposti sono uguali, ed esattamente quando i suoi angoli opposti sono uguali. Un quadrilatero qualsiasi è un parallelogramma esattamente quando le sue diagonali si dimezzano a vicenda. Ognuno di questi può servire come definizione di parallelogramma, e alcuni libri ne usano uno.

::: example ex:pgm-same-midpoint
Due segmenti $AC$ e $BD$, non sulla stessa retta, hanno lo stesso punto medio $O$. Allora $ABCD$ è un parallelogramma, per il criterio (c). Questo dà un modo per tracciare un parallelogramma con riga e compasso: disegna due segmenti che si incrociano nei loro punti medi, e unisci gli estremi. Dà anche il quarto vertice $D$ di un parallelogramma $ABCD$ a partire da $A$, $B$ e $C$. Trova il punto medio $O$ di $AC$, e prolunga $BO$ oltre $O$ di una lunghezza uguale a $BO$.
:::

::: example ex:pgm-points-on-diagonal
Nel parallelogramma $ABCD$, i punti $E$ e $F$ stanno sulla diagonale $AC$ con $AE = CF$. Dimostriamo che $EBFD$ è un parallelogramma.

Le diagonali di $ABCD$ si incontrano in $O$, e $AO = OC$ e $BO = OD$ per il @thm:pgm-properties (c). Supponi che $E$ stia tra $A$ e $O$. Allora $F$ sta tra $O$ e $C$, e $OE = AO - AE = CO - CF = OF$. Quindi i segmenti $EF$ e $BD$ hanno lo stesso punto medio $O$, e il criterio (c) mostra che $EBFD$ è un parallelogramma. Se $E$ sta tra $O$ e $C$, la stessa sottrazione funziona con $E$ e $F$ scambiati.
:::

::: example ex:pgm-lamp
Una lampada da scrivania mantiene la testa in posizione orizzontale grazie a un telaio di quattro barre. Due barre uguali corrono lungo il braccio, e altre due barre uguali ne uniscono gli estremi. Gli snodi ruotano, quindi gli angoli del telaio cambiano quando il braccio si muove. Il telaio resta convessa, e i suoi lati opposti restano uguali, quindi per il criterio (a) è un parallelogramma in ogni posizione. Quindi la barra alla testa resta parallela alla barra alla base, e la testa non si inclina. Molti meccanismi pieghevoli usano la stessa idea: cassette degli attrezzi con cassetti scorrevoli, alcuni cric per auto, e il pantografo per copiare disegni.
:::

::: check chk:pgm-tests
1. Nel quadrilatero $KLMN$, le diagonali si incontrano in $X$ con $KX = 4$, $XM = 4$, $LX = 3$ e $XN = 5$. $KLMN$ è un parallelogramma per il criterio (c)?
2. Un quadrilatero convesso ha $\angle A = \angle C = 75^\circ$. È necessariamente un parallelogramma?
3. Quale criterio non richiede l'ipotesi che il quadrilatero sia convesso, e perché?
:::
