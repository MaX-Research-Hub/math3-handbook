---
title: Quale dimostrazione è migliore? Uno sguardo retrospettivo
source: content/S16-euclidean-geometry/12-coordinate-proofs/06-cop-compare.md
source_hash: "5ef18645"
translator: agent
reviewed_by: ""
---

Ora abbiamo due modi per dimostrare un teorema di geometria piana. Una dimostrazione sintetica lavora con la figura: triangoli congruenti, triangoli simili, rette parallele e circonferenze. Una dimostrazione con le coordinate colloca la figura su un sistema di assi e calcola. Entrambe si basano sugli stessi assiomi, quindi entrambe danno teoremi veri. La domanda è quale sia più breve e più chiara per un dato teorema.

## Quando le coordinate sono il miglior strumento

Le coordinate funzionano bene quando l'enunciato riguarda punti medi, rapporti su una retta, rette parallele, rette perpendicolari e lunghezze. Questi fatti diventano formule brevi: il punto medio è una media, le rette parallele hanno pendenze uguali, e le pendenze di rette perpendicolari hanno prodotto $-1$. Le dimostrazioni del teorema della corda dei punti medi (@ex:cop-midpoint-theorem), del teorema di Varignon (@thm:cop-varignon) e del teorema di Apollonio (@thm:cop-apollonius) sono poche righe ciascuna.

Le coordinate eliminano anche i casi. Una dimostrazione sintetica spesso dipende dall'ordine dei punti su una retta o rispetto ai lati di una retta, e allora deve esaminare ogni caso. La dimostrazione della retta di Eulero nel Capitolo 9 aveva bisogno di un argomento separato quando $O$ sta su una mediana, e la dimostrazione del teorema di Varignon nel Capitolo 5 valeva solo per quadrilateri convessi. Le dimostrazioni con le coordinate (@thm:cop-euler-line e @thm:cop-varignon) valgono per tutti i casi insieme.

Le coordinate forniscono un metodo, e il metodo non richiede un'idea nuova per ogni problema. Per trovare l'ortocentro non abbiamo bisogno del grande triangolo del Capitolo 9; abbiamo scritto due equazioni e le abbiamo risolte.

## Quando una dimostrazione sintetica è il miglior strumento

Una dimostrazione sintetica funziona bene quando l'enunciato riguarda gli angoli. Il teorema dell'angolo alla circonferenza (@thm:cir-inscribed) dice che tutti gli angoli alla circonferenza su un arco sono uguali. Con le coordinate, un angolo è difficile da esprimere: in questo libro possiamo solo dire se è un angolo retto. La dimostrazione sintetica del Capitolo 8 usa i triangoli isosceli e la somma degli angoli, ed è breve.

Le radici quadrate rendono i calcoli lunghi. L'incentro di un triangolo si trova sulle bisettrici degli angoli. Le sue coordinate contengono le lunghezze dei lati, che sono radici quadrate (@exr:cop-incentre). La dimostrazione di @thm:ctr-incentre nel Capitolo 9 usa solo triangoli congruenti.

Una dimostrazione sintetica spesso mostra perché un teorema è vero. La dimostrazione della retta di Eulero nel Capitolo 9 mostra i triangoli $GAH$ e $GDO$ con rapporto 2, e questo spiega il numero 2 in $GH = 2\,OG$. La dimostrazione con le coordinate mostra che il numero 2 è corretto, ma l'algebra non mostra da dove provenga.

La scelta sbagliata degli assi in @pit:cop-special-position è un rischio del metodo. Una dimostrazione sintetica ha il suo rischio: una figura che mostra solo un caso, per esempio un triangolo acutangolo quando il teorema vale anche per quelli ottusangoli.

::: remark rem:cop-both (Usare entrambi)
Molte buone dimostrazioni usano entrambi gli strumenti. Si scelgono gli assi con un'idea sintetica, per esempio l'altezza da $A$ come asse $y$ in @sec:cop-centres. Oppure si trova un fatto con un calcolo e poi si cerca una breve ragione sintetica. Un risultato trovato con le coordinate spesso suggerisce la dimostrazione sintetica, e una figura spesso suggerisce i buoni assi.
:::

## Le coordinate e gli assiomi

In @sec:cop-axes abbiamo costruito gli assi a partire dagli assiomi dei Capitoli 1-3. Ogni punto ha ricevuto una coppia di numeri (@thm:cop-coordinates), e la distanza tra due punti è data dalla formula della distanza (@eq:cop-distance). Quindi un piano che soddisfa i nostri assiomi è una copia dell'insieme di tutte le coppie di numeri reali, con la formula della distanza come distanza.

L'inverso vale anch'esso. Prendi le coppie di numeri reali come punti, gliinsiemi delle soluzioni delle equazioni $px + qy = r$ come rette, e la formula della distanza come distanza. Con un po' di lavoro, che non facciamo qui, si può verificare che questo modello soddisfa tutti e otto gli assiomi di questo libro. Hilbert usò un modello simile per mostrare che i suoi assiomi di geometria non si contraddicono a vicenda, purché i numeri reali non si contraddicano [@hilbert1902]. Quindi gli assiomi descrivono esattamente un piano, a meno della scelta degli assi, e il piano delle coordinate di S10 è quel piano.

## Uno sguardo retrospettivo

Questo libro è iniziato con otto assiomi. Il Capitolo 1 ha dato i punti e le rette, il righello, i due lati di una retta e il goniometro. Il Capitolo 2 ha aggiunto l'assioma LAL e ha dimostrato i criteri ALA e LLL. Il Capitolo 3 ha aggiunto l'assioma delle parallele, e con esso la somma degli angoli di un triangolo. Da questi, il Capitolo 4 ha dimostrato i fatti sui triangoli isosceli, l'asse del segmento e la disuguaglianza triangolare, e il Capitolo 5 le proprietà e i criteri del parallelogramma e il teorema della corda dei punti medi.

Il Capitolo 6 ha usato il teorema di Talete per dimostrare i criteri di similitudine dei triangoli, e il Capitolo 7 ha dimostrato il teorema di Pitagora in tre modi, con la formula della distanza come conseguenza. Il Capitolo 8 ha dimostrato i teoremi sulle circonferenze, e il Capitolo 9 ha trovato i quattro centri di un triangolo e la retta di Eulero. Il Capitolo 10 ha dato all'area il proprio assioma e ha dimostrato le formule per l'area. Il Capitolo 11 ha aggiunto l'assioma che due circonferenze si intersecano, e si è chiesto quali figure una riga e un compasso possono tracciare. Questo capitolo ha trasformato gli assiomi in coordinate, e così ha collegato la geometria di questo libro all'algebra di S14 e S15.

Ogni teorema di questo libro è un anello di una catena che risale agli assiomi. I fatti sulle figure che i volumi precedenti avevano trovato per misura ora sono dimostrati.

## Dove portano le idee le prossime tappe

Le coordinate sono la base dei prossimi volumi. In S17 i grafici delle funzioni vivono nel piano delle coordinate. In S23 un punto diventa una freccia dall'origine, e il prodotto scalare di due frecce fornisce un breve criterio per rette perpendicolari che misura anche gli angoli. Questo risponde alla debolezza delle coordinate rispetto agli angoli. nell'analisi la tangente a una curva si trova dalla sua equazione, come abbiamo trovato la tangente a una circonferenza in @sec:cop-circles. nell'algebra lineare gli assi possono avere un numero qualsiasi di dimensioni.

::: check chk:cop-compare
1. Indica un teorema di questo libro per cui secondo te una dimostrazione con le coordinate è migliore, e uno per cui una dimostrazione sintetica è migliore. Indica un motivo per ciascuno.
2. Perché è difficile dimostrare il teorema dell'angolo alla circonferenza con gli strumenti di questo capitolo?
3. Quale capitolo ha aggiunto l'assioma delle parallele, e dove questo capitolo lo ha usato?
:::
