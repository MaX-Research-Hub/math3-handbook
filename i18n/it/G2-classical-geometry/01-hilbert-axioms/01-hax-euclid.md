---
title: I postulati di Euclide
source: content/G2-classical-geometry/01-hilbert-axioms/01-hax-euclid.md
source_hash: "76bf2c36"
translator: agent
reviewed_by: ""
---

Il Libro I degli [Elementi]{.idx} di Euclide inizia con 23 definizioni, 5 postulati e 5 nozioni comuni [@heath1908]. Le definizioni descrivono gli oggetti: un punto è «ciò che non ha parte», e una retta è «lunghezza senza larghezza». Queste frasi non vengono usate in alcuna dimostrazione. I postulati e le nozioni comuni sono gli enunciati che le dimostrazioni utilizzano. Nella traduzione di Heath, i postulati chiedono:

1. di tracciare una retta da un punto qualsiasi a un punto qualsiasi;
2. di prolungare con continuità un segmento in linea retta;
3. di descrivere una circonferenza con centro e raggio qualsiasi;
4. che tutti gli angoli retti siano uguali tra loro;
5. che, se una retta che cade su due rette forma dalla stessa parte angoli interni minori di due angoli retti, le due rette, prolungate all'infinito, si incontrano dalla parte in cui gli angoli sono minori di due angoli retti.

Le nozioni comuni sono regole generali sulle grandezze. La prima dice che cose uguali alla stessa che cosa sono anche uguali tra loro. L'ultima dice che il tutto è maggiore della parte.

Euclide dimostra poi 48 proposizioni nel Libro I, e ogni dimostrazione cita i postulati, le nozioni comuni e le proposizioni precedenti. Questa forma, un breve elenco di enunciati iniziali e una catena di dimostrazioni a partire da essi, è il metodo assiomatico. Promette che ogni teorema segua dagli enunciati iniziali per sola logica, così che la figura non serva mai.

## La lacuna nella prima dimostrazione

La Proposizione I.1 costruisce un triangolo equilatero su un segmento dato $AB$ (@fig:hax-opening). Il Postulato 3 dà la circonferenza con centro $A$ passante per $B$ e la circonferenza con centro $B$ passante per $A$. Sia $C$ un punto in cui esse si intersecano. Allora $AC = AB$, poiché entrambi sono raggi della prima circonferenza, e $BC = AB$ per la seconda circonferenza. Per la prima nozione comune $AC = BC$, quindi il triangolo $ABC$ ha tre lati uguali.

Nulla nell'elenco dice che le circonferenze si intersecano. Per vedere che questa è una lacuna reale, e non una questione di gusto, ci serve un mondo in cui valgono tutti e cinque i postulati e le circonferenze non si intersecano.

::: example ex:hax-rational-plane (Il piano razionale)
Siano i punti le coppie $(x, y)$ di numeri razionali. Sia una retta l'insieme delle soluzioni razionali di un'equazione $ax + by = c$, con $a$, $b$, $c$ razionali e $(a, b) \ne (0, 0)$. Sia una circonferenza l'insieme dei punti razionali a una data distanza da un centro razionale. Le lunghezze e gli angoli si misurano come in $\mathbb{R}^2$.

I postulati valgono in questo mondo. Due punti razionali stanno su una retta a coefficienti razionali, quindi il Postulato 1 vale, e una retta ha punti razionali lontani quanto si vuole, quindi il Postulato 2 vale. Il Postulato 3 vale, poiché possiamo prendere qualsiasi centro razionale e qualsiasi punto razionale sulla circonferenza. Il Postulato 4 vale perché gli angoli si misurano come in $\mathbb{R}^2$. Per il Postulato 5, due rette a coefficienti razionali non parallele si incontrano nella soluzione di due equazioni lineari a coefficienti razionali, e per la regola di Cramer tale soluzione è razionale.

Ora sia $A = (0, 0)$ e $B = (1, 0)$. Un punto $(x, y)$ su entrambe le circonferenze soddisfa $x^2 + y^2 = 1$ e $(x - 1)^2 + y^2 = 1$. Sottraendo le equazioni si ottiene $2x - 1 = 0$, quindi $x = 1/2$ e $y^2 = 3/4$. Nessun $y$ razionale ha $y^2 = 3/4$, poiché $\sqrt{3}$ è irrazionale. Quindi le circonferenze non hanno alcun punto comune, e la Proposizione I.1 non vale.
:::

Le figure di Euclide nascondono altre lacune. Molte dimostrazioni dicono che un punto sta «dentro» un triangolo o «dalla stessa parte» rispetto a una retta, e nessun postulato dà un significato a queste parole. La dimostrazione della Proposizione I.4, il criterio di congruenza LAL, sovrappone un triangolo a un altro, e nessun postulato dice che una figura possa essere spostata senza cambiare forma. La risposta di Hilbert, nelle sezioni seguenti, aggiunge gli assiomi dell'ordine per le parole «fra», «dentro» e «parte», e prende il LAL stesso come assioma.

## L'assioma di Playfair

Due rette sono parallele quando non hanno alcun punto comune. Il quinto postulato parla di angoli, ma la maggior parte dei libri moderni usa una forma che parla solo di rette. John Playfair lo formulò nella sua edizione degli Elementi di Euclide del 1795 [@playfair1795].

::: definition def:hax-playfair (L'assioma di Playfair)
**L'assioma di Playfair** afferma: per ogni retta $\ell$ e ogni punto $P$ non su $\ell$, esiste al massimo una retta per $P$ parallela a $\ell$.
:::

::: lean def:hax-playfair
:::

L'assioma chiede al massimo una parallela. Euclide dimostra nella Proposizione I.31, senza il quinto postulato, che ne esiste almeno una. Noi lo dimostriamo a partire dagli assiomi di Hilbert nella @prop:hax-alternate-angles. Quindi nel piano di Euclide esiste esattamente una parallela per $P$. Nella @sec:hax-neutral dimostriamo che, quando valgono gli altri assiomi, l'assioma di Playfair è equivalente all'enunciato secondo cui la somma degli angoli di ogni triangolo è $180^\circ$. Il quinto postulato è equivalente all'assioma di Playfair nello stesso contesto [@hartshorne2000, Capitolo 2].

::: check chk:hax-euclid
1. Nel piano razionale dell'@ex:hax-rational-plane, la retta $y = x$ interseca la circonferenza con centro $(0, 0)$ passante per $(1, 0)$?
2. Scrivi la negazione dell'assioma di Playfair come enunciato che inizia con «Esiste una retta $\ell$».
3. Quale nozione comune usa la dimostrazione della Proposizione I.1, e dove?
:::
