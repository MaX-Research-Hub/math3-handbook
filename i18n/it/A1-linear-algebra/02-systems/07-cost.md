---
title: Costo ed esattezza
source: content/A1-linear-algebra/02-systems/07-cost.md
source_hash: "fbbfea64"
translator: agent
reviewed_by: ""
---

Con carta e matita si risolvono tre equazioni in pochi minuti. Un modello meteorologico, l'analisi di un ponte o l'addestramento di un modello statistico risolvono sistemi con migliaia o milioni di incognite, e sorgono due domande che con la matita non si incontrano mai. Quanto tempo ci vorrà? E quanto sarà sbagliata la risposta, se ogni numero è arrotondato a circa 16 cifre, quelle che un computer conserva? Per l'eliminazione, questa sezione risponde alla prima domanda e presenta i primi esempi della seconda.

## Conteggio delle operazioni

Misuriamo il lavoro di un algoritmo dal numero di operazioni aritmetiche che esegue: addizioni, sottrazioni, moltiplicazioni e divisioni tra numeri. Su un computer queste sono operazioni su numeri in virgola mobile, e una di esse è chiamata **flop**. Contare i flop ignora il tempo speso a spostare numeri nella memoria, che è molto importante sulle macchine reali, ma prevede come il tempo cresce con la dimensione del problema.

::: proposition prop:elimination-count (Il costo dell'eliminazione)
L'eliminazione in avanti su un sistema $n \times n$, incluso il termine noto, usa $(n - 1)n(4n + 7)/6$ operazioni aritmetiche quando nessun pivot è nullo, e la sostituzione all'indietro usa $n^2$.
:::

::: proof
Contiamo il lavoro per un pivot. Quando il pivot ha $j$ righe sotto di esso, si trova in una colonna con altre $j$ colonne della matrice alla sua destra, più quella del termine noto. Per ciascuna delle $j$ righe sotto, l'eliminazione calcola il moltiplicatore (una divisione). Poi sottrae la riga del pivot, moltiplicata per il moltiplicatore, dai $j$ elementi a destra del pivot (un prodotto e una differenza ciascuno, $2j$ operazioni) e dal termine noto (2 operazioni). L'elemento sotto il pivot diventa 0 per costruzione e non costa nulla. Quindi ogni riga costa $2j + 3$, e il pivot costa $j(2j + 3)$. I pivot hanno $j = n - 1, n - 2, \dots, 1, 0$ righe sotto di essi, e

$$ \sum_{j=1}^{n-1} j(2j + 3) = 2 \cdot \frac{(n - 1)n(2n - 1)}{6} + 3 \cdot \frac{(n - 1)n}{2} = \frac{(n - 1)n\,(4n + 7)}{6}, $$

per le formule delle somme dei primi $n - 1$ quadrati e dei primi $n - 1$ numeri. Nella sostituzione all'indietro, il passo 2 dell'@alg:back-substitution per la riga $i$ usa $n - i$ prodotti e $n - i$ differenze, e il passo 3 una divisione, in tutto $2(n - i) + 1$. La somma su $i = 1, \dots, n$ è $2(0 + 1 + \dots + (n - 1)) + n = (n - 1)n + n = n^2$.
:::

Lean definisce i due conti tramite le somme della dimostrazione e verifica le due formule:

::: lean prop:elimination-count
:::

Per l'esempio guida, $n = 3$, l'eliminazione usa $2 \cdot 3 \cdot 19/6 = 19$ operazioni e la sostituzione all'indietro 9; puoi contarle nell'@ex:elimination-three. Per $n$ grande il conto dell'eliminazione è vicino al suo termine principale $\frac{4}{6}n^3 = \frac{2}{3}n^3$, e la sostituzione all'indietro, $n^2$, è piccola rispetto ad esso. Il costo della risoluzione cresce come il cubo della dimensione: il doppio delle incognite costa circa otto volte tanto. Un sistema con 1000 incognite richiede circa 670 milioni di operazioni, e uno con un milione di incognite circa $7 \times 10^{17}$. I sistemi grandi in pratica hanno matrici composte in gran parte da zeri, e i metodi che saltano gli zeri sono l'oggetto di C3 Algebra lineare numerica.

La @fig:elimination-cost mette il conteggio accanto a una misura. Il pannello destro mostra il tempo che la funzione Go `Solve` degli esempi richiede per sistemi casuali $n \times n$, misurato su un solo core di un server che stava usando anche altri processi. Tra $n = 400$ e $n = 800$ il tempo passa da 0.12 a 1.07 secondi, un fattore di circa 9. Per $n = 800$ il conteggio è $3.4 \times 10^8$ operazioni, quindi la macchina ne ha eseguite circa $3 \times 10^8$ al secondo. Le routine delle librerie che organizzano il lavoro attorno alla memoria della macchina eseguono le stesse operazioni molto più in fretta; non cambiano però l'andamento cubico.

::: figure fig:elimination-cost {fig=a1-elimination-cost width=0.8}
Il costo della risoluzione di $n$ equazioni per eliminazione e sostituzione all'indietro, su scale logaritmiche. (a) Il numero esatto delle operazioni, $(n - 1)n(4n + 7)/6 + n^2$, nei punti, e $\frac{2}{3}n^3$, la curva. (b) Il tempo misurato della funzione Go `Solve` su un server condiviso, a confronto con una retta di pendenza 3: raddoppiare $n$ moltiplica il tempo per circa 8.
:::

## Aritmetica esatta

Ogni sistema in questo capitolo aveva coefficienti interi, e abbiamo calcolato con frazioni senza alcun errore. Anche un computer può farlo. La funzione Go `RREFRat` è l'@alg:gauss-jordan con i numeri del pacchetto `math/big`, frazioni esatte i cui numeratori e denominatori crescono secondo necessità. Poiché nessun elemento viene arrotondata, essa confronta gli elementi con zero in modo esatto e qualsiasi elemento non nulla può essere il pivot; a parte questo, il suo codice in `rref_rat.go` è il codice di `RREF` riga per riga.

L'aritmetica esatta ha un prezzo. Una frazione è composta da due interi, e nell'eliminazione le loro cifre possono crescere a ogni passo, quindi ogni operazione diventa più lenta man mano che il calcolo prosegue. Per la matrice di Hilbert, un caso di prova che vedremo più avanti, l'eliminazione esatta su un sistema $13 \times 13$ passa attraverso frazioni i cui numeratori o denominatori hanno 16 cifre, mentre gli elementi della matrice sono frazioni come $1/25$. L'eliminazione esatta è lo strumento giusto per i piccoli sistemi di algebra e per controllare le risposte, ed è così che i test di questo capitolo verificano il codice in virgola mobile. Per sistemi grandi con dati misurati, i cui elementi non sono esatti già in partenza, il calcolo in virgola mobile è lo strumento.

## Arrotondamento

Un numero `float64` conserva circa 16 cifre decimali significative. Il risultato di ogni operazione viene arrotondato al numero più vicino di questo tipo, e la differenza è un **errore di arrotondamento**. Un singolo arrotondamento è innocuo: un errore nella sedicesima cifra. Il pericolo è che l'eliminazione possa far crescere gli errori.

Ecco l'esempio più piccolo. Risolvi

$$ \begin{aligned} 10^{-20}\,x_1 + x_2 &= 1 \\ x_1 + x_2 &= 2 \end{aligned} $$

La soluzione esatta è vicina a $(1, 1)$: $x_1 = 1/(1 - 10^{-20})$ e $x_2 = (1 - 2 \cdot 10^{-20})/(1 - 10^{-20})$. L'eliminazione con il pivot piccolissimo $10^{-20}$ usa il moltiplicatore $10^{20}$ e produce la seconda riga $(0,\; 1 - 10^{20} \mid 2 - 10^{20})$. In `float64` sia $1 - 10^{20}$ sia $2 - 10^{20}$ vengono arrotondati a $-10^{20}$, quindi la sostituzione all'indietro dà $x_2 = 1$, e poi $10^{-20}x_1 = 1 - x_2 = 0$, quindi $x_1 = 0$. La risposta $(0, 1)$ è sbagliata nella suo primo elemento, in ogni cifra. L'1 e il 2 della seconda equazione sono andati persi quando sono stati sommati a un numero $10^{20}$ volte più grande.

Ora scambia prima le righe, in modo che il pivot sia 1. Il moltiplicatore è $10^{-20}$, la seconda riga diventa $(0,\; 1 - 10^{-20} \mid 1 - 2 \cdot 10^{-20})$, che viene arrotondata a $(0, 1 \mid 1)$, e la sostituzione all'indietro dà $x_2 = 1$ e $x_1 = 2 - 1 = 1$, corretto a tutte le 16 cifre. La regola alla base dello scambio è il **pivoting parziale**: in ogni colonna, scegli come pivot l'elemento di valore assoluto massimo tra quelli della riga corrente e quelli sotto, e sposta la sua riga in alto. Allora ogni moltiplicatore ha valore assoluto al massimo 1, e a nessuna riga si aggiunge un multiplo enorme di un'altra. Questa è la scelta che fa la regione `pivot` di `RREF`, e `Solve` la fa quando il suo argomento `pivoting` è vero. Il test del pacchetto esegue questo esempio in entrambi i modi e ottiene $(0, 1)$ e $(1, 1)$. Il pivoting parziale non è una garanzia, ma è stabile per le matrici che si incontrano in pratica, e le routine della libreria standard lo usano [@trefethenbau1997, Lezioni da 20 a 22].

Il pivoting non può salvare un problema che è sensibile per conto suo. Due rette quasi parallele si incontrano in un punto che si sposta molto quando una retta si sposta poco. Le rette $x + y = 2$ e $x + 1.2y = 2.2$ si incontrano in $(1, 1)$. Cambia il secondo termine noto in $2.25$, un errore del 2 percento, e si incontrano in $(0.75, 1.25)$, un errore del 25 percento. La @fig:roundoff mostra perché. Se ogni termine noto è conosciuto solo a meno di $0.1$, i punti che soddisfano entrambe le equazioni con quella precisione riempiono una regione lunga e stretta, da circa $(-0.1, 2)$ a $(2.1, 0)$. Ogni punto di essa è una risposta buona quanto $(1, 1)$, e nessun metodo, esatto o in virgola mobile, può distinguerli.

::: figure fig:roundoff {fig=a1-roundoff width=0.8}
Punti che soddisfano due equazioni con un errore di al più $0.1$ in ogni termine noto. (a) Per rette che si intersecano con un angolo ampio la regione è piccola e la soluzione $(1, 1)$ è ben determinata. (b) Per le rette quasi parallele $x + y = 2$ e $x + 1.2y = 2.2$ la regione si estende da circa $(-0.1, 2)$ a $(2.1, 0)$.
:::

Nei sistemi più grandi succede la stessa cosa senza un disegno che ci avverta. Hilbert studiò la matrice $H$ con elementi $h_{ij} = 1/(i + j - 1)$ nel 1894, in un articolo sui polinomi di Legendre [@hilbert1894], e da allora serve come caso di prova per i metodi numerici [@higham2002, Capitolo 28]. Le sue colonne sono quasi combinazioni l'una dell'altra, nel modo in cui le due rette nel pannello (b) della @fig:roundoff sono quasi parallele. La @fig:hilbert-digits risolve $H\mathbf{x} = \mathbf{b}$, con $\mathbf{b}$ scelto in modo che la soluzione esatta sia $(1, 1, \dots, 1)$, per eliminazione con pivoting parziale in `float64`, e conta le cifre corrette della risposta. Per $n = 2$ circa 15 cifre sono giuste; ogni aumento di 1 in $n$ fa perdere più di una cifra; per $n = 10$ ne restano tre, e per $n = 13$ nessuna. L'aritmetica esatta ottiene ogni cifra a ogni dimensione. Il Capitolo 13 misura quanto è sensibile un sistema tramite un numero chiamato numero di condizione, e C3 approfondisce l'argomento.

::: figure fig:hilbert-digits {fig=a1-hilbert-digits width=0.55}
Cifre decimali corrette nella soluzione di $H\mathbf{x} = \mathbf{b}$ per la matrice di Hilbert $n \times n$, calcolata in `float64` con pivoting parziale. La soluzione esatta è $(1, \dots, 1)$. L'aritmetica esatta ottiene tutte le cifre; il calcolo in virgola mobile perde circa una cifra ogni volta che $n$ aumenta di 1, e per $n = 13$ non ne resta nessuna.
:::

::: pitfall pit:tolerance
Nel calcolo in virgola mobile, un elemento che dovrebbe essere zero è spesso un numero piccolissimo come $10^{-17}$. Trattarla come pivot produce moltiplicatori vicini a $10^{17}$ e risultati assurdi. È per questo che `RREF` prende una tolleranza e considera nulli gli elementi piccoli, e perché un rango calcolato in virgola mobile dipende da quella tolleranza.
:::

::: pitfall pit:exact-is-not-true
L'aritmetica esatta dà la soluzione esatta del sistema che hai inserito. Se i coefficienti provengono da misure, quella soluzione può essere lontana da quella che volevi, come mostra il pannello (b) della @fig:roundoff. Nessun metodo recupera cifre che i dati non hanno mai avuto.
:::

::: check chk:cost
1. Quante operazioni usa l'eliminazione in avanti per $n = 2$? Contale su $ax + by = e$, $cx + dy = f$.
2. Risolvere un sistema di 500 equazioni richiede 0.1 secondi. Quanto tempo richiede, circa, un sistema di 2000 equazioni con lo stesso metodo?
3. Quale elemento sceglie il pivoting parziale come primo pivot di $\left[\begin{smallmatrix} 1 & 2 \\ -3 & 1 \end{smallmatrix}\right]$?
4. Le rette $x + y = 2$ e $x + 1.01y = 2.01$ si incontrano in $(1, 1)$. Dove si incontrano se il secondo termine noto è $2.02$?
:::
