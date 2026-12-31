---
title: Poligoni e triangolazioni
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/04-cgeo-triangulations.md
source_hash: "d52ce75b"
translator: agent
reviewed_by: ""
---

Un poligono è un cammino chiuso di segmenti, i suoi lati, in cui due lati si incontrano solo quando sono consecutivi, e allora solo nel loro vertice comune. Per il teorema di Jordan per i poligoni (@thm:col-jordan), un poligono ha un interno e un esterno. Una **diagonale** di un poligono è un segmento tra due vertici che sta all'interno del poligono, tranne i suoi due estremi. I poligoni convessi sono il caso facile: lì ogni segmento tra due vertici non vicini è una diagonale. In generale molti di questi segmenti escono dal poligono.

## Ogni poligono ha una diagonale

::: lemma lem:cgeo-diagonal (Esiste una diagonale)
Ogni poligono con $n \ge 4$ vertici ha una diagonale.
:::

::: proof
Sia $v$ il vertice con la minima coordinata $x$ e, tra quelli, con la minima coordinata $y$. L'intero poligono si trova alla destra della verticale per $v$ oppure su di essa, quindi l'angolo del poligono in $v$ è minore di $180°$. Siano $u$ e $w$ i vicini di $v$. Presso $v$, il triangolo $uvw$ sta all'interno del poligono.

Se nessun vertice diverso da $u$, $v$, $w$ sta nel triangolo $uvw$, allora nessun lato può entrare nel triangolo senza terminare in esso, e $uw$ è una diagonale. Altrimenti, tra i vertici nel triangolo scegli un vertice $x$ il più lontano possibile dalla retta $uw$. La retta per $x$ parallela a $uw$ taglia vicino a $v$ un triangolo più piccolo, e nessun vertice sta strettamente al suo interno. Un lato che incontrasse il segmento $vx$ in un punto diverso da $x$ dovrebbe entrare in questo piccolo triangolo attraverso la parallela e finire in un vertice strettamente interno. Un tale vertice non esiste. Quindi $vx$ non incontra alcun lato, parte verso l'interno in $v$ ed è una diagonale.
:::

La @fig:cgeo-diagonal mostra entrambi i casi. Osserva che $uw$ non è una diagonale nel secondo caso, quindi la scelta di $x$ conta.

::: figure fig:cgeo-diagonal {fig=d11-cgeo-diagonal}
In entrambi i poligoni $v$ è il vertice più a sinistra e $u$, $w$ sono i suoi vicini. Primo riquadro: il triangolo $uvw$ non contiene altri vertici, e $uw$ è una diagonale. Secondo riquadro: quattro vertici stanno nel triangolo $uvw$, e il segmento $uw$ esce dal poligono. Il vertice $x$ è quello più lontano dalla retta $uw$, e $vx$ è una diagonale.
:::

Una **triangolazione** di un poligono è un insieme di diagonali, che a due a due si incontrano al più negli estremi e suddividono il poligono in triangoli.

::: theorem thm:cgeo-triangulation (Triangolazioni)
Ogni poligono con $n \ge 3$ vertici ha una triangolazione. Ogni sua triangolazione usa $n - 3$ diagonali e ha $n - 2$ triangoli.
:::

::: proof
Usiamo l'induzione su $n$. Un triangolo non ha bisogno di diagonali. Per $n \ge 4$, una diagonale del @lem:cgeo-diagonal suddivide il poligono in due poligoni con $n_1$ e $n_2$ vertici, dove $n_1, n_2 < n$ e $n_1 + n_2 = n + 2$, poiché i due estremi della diagonale appartengono a entrambi. Per ipotesi induttiva entrambe le parti hanno una triangolazione.

Per i conteggi, prendi una qualsiasi triangolazione con $n \ge 4$: ha almeno una diagonale, e questa diagonale la divide in triangolazioni delle due parti. Per induzione il numero delle diagonali è $(n_1 - 3) + (n_2 - 3) + 1 = n - 3$, e quello dei triangoli è $(n_1 - 2) + (n_2 - 2) = n - 2$.
:::

Gli angoli degli $n - 2$ triangoli riempiono gli angoli del poligono, quindi la somma degli angoli di un poligono con $n$ vertici è $(n - 2) \cdot 180°$.

## Tre colori e la galleria d'arte

Nel 1973 V. Klee chiese quante guardie servissero a sorvegliare una galleria d'arte il cui pavimento è un poligono con $n$ vertici. Una guardia sta in un punto e vede ogni punto che raggiunge senza uscire dal poligono. Chvátal rispose alla domanda due anni dopo [@chvatal1975], e Fisk trovò la dimostrazione qui sotto [@fisk1978].

::: lemma lem:cgeo-three-colours (Tre colori per una triangolazione)
I vertici di un poligono triangolato si possono colorare con tre colori in modo che ogni triangolo abbia un vertice di ciascun colore.
:::

::: proof
Usiamo l'induzione sul numero dei vertici. Per un triangolo, dai ai suoi vertici tre colori. Altrimenti prendi una diagonale della triangolazione. Questa suddivide il poligono in due poligoni triangolati con meno vertici. Colora ogni parte per ipotesi induttiva. In ogni parte i due estremi della diagonale hanno colori diversi, poiché stanno in un triangolo comune. Rinomina i colori della seconda parte in modo che i due estremi prendano gli stessi colori della prima parte. Allora le colorazioni coincidono sui vertici comuni, e ogni triangolo ha tre colori.
:::

::: theorem thm:cgeo-art-gallery (Il teorema della galleria d'arte)
Ogni poligono con $n \ge 3$ vertici può essere sorvegliato da $\lfloor n/3 \rfloor$ guardie. Per ogni $n \ge 3$ esiste un poligono con $n$ vertici che richiede $\lfloor n/3 \rfloor$ guardie.
:::

::: proof
Triangola il poligono con il @thm:cgeo-triangulation, e colora i suoi vertici con il @lem:cgeo-three-colours. Le tre classi di colore hanno in tutto $n$ vertici, quindi la classe più piccola ha al più $\lfloor n/3 \rfloor$ vertici. Metti una guardia in ciascun vertice di questa classe. Ogni triangolo ha un vertice di questo colore, e una guardia in un vertice di un triangolo vede tutto il triangolo, poiché il triangolo è convesso. I triangoli ricoprono il poligono, quindi le guardie lo vedono tutto.

Per il secondo enunciato sia $k = \lfloor n/3 \rfloor$ e prendi il pettine della @fig:cgeo-gallery con $k$ denti e $3k$ vertici. La sua base è una striscia sottile. Un punto che vede la punta di un dente sta in quel dente o nella parte della striscia subito sotto di esso. Per una striscia abbastanza sottile queste parti sono disgiunte per denti diversi. Quindi ogni dente richiede una propria guardia. Per $n = 3k + 1$ o $3k + 2$, piega il lato inferiore del pettine un poco in uno o due punti per ottenere $n$ vertici.
:::

::: figure fig:cgeo-gallery {fig=d11-cgeo-gallery}
Primo riquadro: un poligono con 11 vertici, suddiviso in 9 triangoli da 8 diagonali. I vertici portano tre colori, e ogni triangolo ha un vertice di ciascun colore. La classe di colore più piccola ha 3 vertici, cerchiati, e le guardie lì sorvegliano tutto il poligono. Secondo riquadro: un pettine con 4 denti e 12 vertici, che richiede 4 guardie.
:::

La dimostrazione applica il principio dei cassetti a una colorazione, come nel Capitolo 5 e nel Capitolo 8: tre classi condividono $n$ vertici, quindi una classe ne ha al più un terzo. La colorazione fa il lavoro geometrico.

## Il 2006-gono

::: example ex:cgeo-imo2006 (IMO 2006, Problema 2)
Sia $P$ un 2006-gono regolare. Una diagonale di $P$ si dice *buona* se i suoi estremi dividono il bordo di $P$ in due parti, ciascuna composta da un numero dispari di lati di $P$. Anche i lati di $P$ si dicono *buoni*. Supponi che $P$ sia stato suddiviso in triangoli da 2003 diagonali che a due a due non hanno punti comuni nell'interno di $P$. Trova il numero massimo di triangoli isosceli con due lati buoni che possono comparire in una configurazione di questo tipo.

È il Problema 2 delle Olimpiadi tenutesi a Lubiana [@imo2006]. La risposta è 1003. Risolviamo il problema per un poligono regolare con $2m$ vertici, dove la risposta è $m$.
:::

I vertici di un $2m$-gono regolare stanno su una circonferenza. Prendi un triangolo della suddivisione; i suoi vertici sono vertici del poligono. I suoi tre lati tagliano il bordo, e per ogni lato contiamo i lati del poligono nella parte di bordo che non contiene il terzo vertice. Chiamiamo questi tre numeri gli **archi** $a$, $b$, $c$ del triangolo; allora $a + b + c = 2m$.

Un lato con arco $a$ divide il bordo in parti con $a$ e $2m - a$ lati, che hanno la stessa parità. Quindi il lato è buono esattamente quando $a$ è dispari. Due lati del triangolo sono uguali esattamente quando i loro archi sono uguali, poiché le corde di una circonferenza sono uguali quando i loro archi sono uguali, e $a = 2m - b$ imporrebbe $c = 0$. Poiché $a + b + c$ è pari, o nessun arco o esattamente due archi sono dispari. Quindi un triangolo è isoscele con due lati buoni, che chiamiamo **iso-buono**, esattamente quando due dei suoi archi sono uguali e dispari. Allora il terzo arco è pari.

::: lemma lem:cgeo-iso-region (La stima per una regione)
Sia $AB$ un lato o una diagonale della suddivisione, e sia $L$ una delle due parti del bordo tra $A$ e $B$, con $s$ lati, dove $s \le m$. Allora al più $s/2$ triangoli iso-buoni della suddivisione stanno nella regione tra $AB$ e $L$.
:::

::: proof
Usiamo l'induzione su $s$. Se $s = 1$, allora $AB$ è un lato e la regione non contiene triangoli. Sia $s \ge 2$. Il triangolo della suddivisione con lato $AB$ dentro la regione ha il suo terzo vertice $C$ su $L$. Siano $a$ e $b$ i numeri dei lati di $L$ da $A$ a $C$ e da $C$ a $B$, quindi $a + b = s$ e $a, b \ge 1$. Gli altri triangoli nella regione stanno nelle regioni di $AC$ e di $CB$, e per ipotesi induttiva queste contengono al più $\lfloor a/2 \rfloor$ e $\lfloor b/2 \rfloor$ triangoli iso-buoni.

Gli archi di $ABC$ sono $a$, $b$ e $2m - s$, e $2m - s \ge m \ge s > a, b$. Se $ABC$ è iso-buono, i suoi due archi dispari uguali devono essere $a$ e $b$. Allora il totale è al più $\frac{a-1}{2} + \frac{b-1}{2} + 1 = \frac{s}{2}$. Se $ABC$ non è iso-buono, il totale è al più $\frac{a}{2} + \frac{b}{2} = \frac{s}{2}$.
:::

::: proposition prop:cgeo-isosceles (Il 2006-gono)
In ogni suddivisione di un $2m$-gono regolare in triangoli con $2m - 3$ diagonali che non si intersecano, al più $m$ triangoli sono iso-buoni, e qualche suddivisione ne ha esattamente $m$.
:::

::: proof
Sia $O$ il centro del poligono. Se $O$ sta su una diagonale della suddivisione, questa diagonale divide il bordo in due parti con $m$ lati ciascuna, e il @lem:cgeo-iso-region dà al più $\frac{m}{2} + \frac{m}{2} = m$ triangoli iso-buoni.

Altrimenti $O$ sta all'interno di un triangolo $ABC$ della suddivisione con archi $a$, $b$, $c$. Un triangolo inscritto in una circonferenza contiene il centro solo quando ciascuno dei suoi archi è minore della metà della circonferenza, quindi $a, b, c < m$. Il lemma si applica alle tre regioni oltre i lati di $ABC$. Se $ABC$ è iso-buono, diciamo con $a = b$ dispari e $c$ pari, il totale è al più $\frac{a-1}{2} + \frac{b-1}{2} + \frac{c}{2} + 1 = m$. Altrimenti è al più $\frac{a + b + c}{2} = m$.

Per l'esempio, numera i vertici $P_0, P_1, \dots, P_{2m-1}$ attorno al poligono. Le $m$ diagonali $P_{2i} P_{2i+2}$, con indici modulo $2m$, tagliano via gli $m$ triangoli $P_{2i} P_{2i+1} P_{2i+2}$ con archi 1, 1 e $2m - 2$; ciascuno è iso-buono. Resta l'$m$-gono $P_0 P_2 \dots P_{2m-2}$, che si triangola con altre $m - 3$ diagonali. Questo usa in tutto $2m - 3$ diagonali, come richiede il problema, e la @fig:cgeo-2006 lo mostra per $m = 6$.
:::

::: figure fig:cgeo-2006 {fig=d11-cgeo-2006}
Primo riquadro: un 12-gono regolare suddiviso da 9 diagonali. I sei triangoli ombreggiati sono iso-buoni, quindi la stima $m = 6$ è raggiunta. Secondo riquadro: il passo del @lem:cgeo-iso-region. La diagonale $AB$ taglia via una parte con 6 lati, e il triangolo $ABC$ ha archi $a = b = 3$ su questa parte, quindi $AC = CB$ ed entrambi sono buoni.
:::

Lo script della figura verifica anche la stima al calcolatore: per $m = 2, \dots, 9$ un calcolo di programmazione dinamica su tutte le suddivisioni del $2m$-gono regolare trova il numero massimo di triangoli iso-buoni, ed è $m$ ogni volta.

::: check chk:cgeo-triangulations
1. Quante diagonali e quanti triangoli ha una triangolazione di un poligono con 10 vertici?
2. Quante triangolazioni ha un pentagono convesso?
3. Un esagono convesso $v_1 \dots v_6$ è triangolato dalle diagonali $v_1 v_3$, $v_1 v_4$ e $v_1 v_5$. Coloralo con il @lem:cgeo-three-colours. Quanti vertici hanno le tre classi, e dove dovrebbe stare la guardia?
4. In un 12-gono regolare, quali dei triangoli con archi $3, 3, 6$, con archi $2, 2, 8$ e con archi $1, 5, 6$ sono iso-buoni?
:::
