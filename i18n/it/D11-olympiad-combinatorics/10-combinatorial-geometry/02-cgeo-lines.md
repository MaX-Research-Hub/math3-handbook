---
title: Rette e regioni
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/02-cgeo-lines.md
source_hash: "a008389d"
translator: agent
reviewed_by: ""
---

Le rette del piano sono in posizione generale quando sono a due a due non parallele e a tre a tre non passano per uno stesso punto. D1 ha contato le regioni determinate da queste rette: $n$ rette in posizione generale dividono il piano in $1 + \frac{n(n+1)}{2}$ regioni (@prop:lines-regions). Alcune regioni sono limitate e altre si estendono all'infinito. Ogni regione è l'insieme dei punti che stanno, per ogni retta, da una parte fissata, quindi è un'intersezione di semipiani aperti ed è convessa.

## Regioni limitate

::: proposition prop:cgeo-bounded (Regioni limitate)
Sia $n \ge 2$. Allora $n$ rette in posizione generale dividono il piano in esattamente $2n$ regioni illimitate e $\binom{n-1}{2}$ regioni limitate.
:::

::: proof
Disegna una circonferenza così grande che tutti i $\binom{n}{2}$ punti d'intersezione delle rette stiano al suo interno, come nella @fig:cgeo-regions. Ogni retta incontra la circonferenza in due punti e questi $2n$ punti sono distinti, poiché due rette si incontrano solo all'interno della circonferenza. Dividono la circonferenza in $2n$ archi.

Due rette si incontrano all'interno della circonferenza, quindi gli estremi di una separano su di essa gli estremi dell'altra. Perciò la circonferenza incontra gli estremi nell'ordine $e_1, e_2, \dots, e_n, e_1', e_2', \dots, e_n'$, dove $e_i$ ed $e_i'$ sono gli estremi della stessa retta.

All'esterno della circonferenza le rette danno $2n$ semirette che non si incontrano. Dividono l'esterno in $2n$ parti, una oltre ciascun arco, e ogni parte sta in una regione. Una regione limitata è un poligono convesso i cui vertici sono punti d'intersezione, quindi sta all'interno della circonferenza e non contiene alcuna parte. Una regione illimitata non entra tutta nella circonferenza, quindi contiene almeno una parte.

Due parti distinte $A$ e $B$ stanno in regioni diverse. Gli estremi delle rette si dividono fra quelli sull'arco da $A$ a $B$ e quelli sull'arco da $B$ ad $A$, ed entrambi gli insiemi sono non vuoti. Supponi che ogni retta avesse entrambi gli estremi su uno dei due archi. Allora una retta con entrambi gli estremi sul primo arco e una retta con entrambi gli estremi sul secondo arco non si incontrerebbero all'interno della circonferenza. Quindi qualche retta ha un estremo su ciascun arco. Questa retta separa $A$ da $B$.

Ci sono quindi esattamente $2n$ regioni illimitate, una per ciascuna parte, e il numero delle regioni limitate è
$$1 + \frac{n(n+1)}{2} - 2n = \frac{n^2 - 3n + 2}{2} = \binom{n-1}{2}.$$
:::

::: figure fig:cgeo-regions {fig=d11-cgeo-regions}
Quattro rette in posizione generale. Determinano 11 regioni, e le tre limitate sono ombreggiate. Una circonferenza grande attorno ai sei punti d'intersezione incontra le rette in 8 punti e ciascuna delle 8 regioni illimitate contiene un arco della circonferenza fra due di questi punti.
:::

## Punti rossi e blu

Il problema seguente riguarda rette che separano due colori. Un insieme di rette è **buono** per un insieme di punti colorati quando nessuna retta passa per un punto e nessuna regione delle rette contiene punti di entrambi i colori.

::: example ex:cgeo-imo2013 (IMO 2013, Problema 2)
Una configurazione di 4027 punti del piano si dice colombiana se consta di 2013 punti rossi e 2014 punti blu e nessuna terna di punti della configurazione è allineata. Tracciando alcune rette, il piano viene diviso in diverse regioni. Un sistema di rette è buono per una configurazione colombiana se sono soddisfatte le due condizioni seguenti: nessuna retta passa per un punto della configurazione e nessuna regione contiene punti di entrambi i colori. Trova il valore minimo di $k$ tale che per ogni configurazione colombiana di 4027 punti esista un sistema buono di $k$ rette.

È il Problema 2 delle Olimpiadi tenutesi a Santa Marta, Colombia [@imo2013]. La risposta è $k = 2013$. Dimostriamo l'enunciato per $n$ punti rossi e $n + 1$ punti blu; il problema è il caso $n = 2013$.
:::

La stima dall'alto usa un piccolo lemma: due rette possono isolare due punti di un dato colore.

::: lemma lem:cgeo-strip (Una striscia per due punti)
Siano $A$ e $B$ due punti di un insieme finito in posizione generale. Esistono due rette parallele ad $AB$, una per parte, tali che $A$ e $B$ stiano fra loro e che ogni altro punto dell'insieme stia fuori dalla striscia tra le due rette.
:::

::: proof
Nessun altro punto sta sulla retta $AB$, quindi ogni altro punto ha distanza positiva da questa retta. Sia $\varepsilon$ minore di tutte queste distanze e prendi le due rette parallele ad $AB$ a distanza $\varepsilon$ da essa.
:::

::: proposition prop:cgeo-colombian (Separare due colori)
Sia $n \ge 1$. Per ogni insieme di $n$ punti rossi e $n + 1$ punti blu in posizione generale esiste un insieme buono di $n$ rette. Per alcuni di questi insiemi non esiste un insieme buono di $n - 1$ rette.
:::

::: proof
Troviamo prima $n$ rette. Basta assicurarci che ogni punto rosso sia separato da ogni punto blu da almeno una retta. Se due punti rossi $A$ e $B$ ricevono le due rette del @lem:cgeo-strip, allora $A$ e $B$ stanno nella striscia e ogni punto blu sta fuori di essa. Quindi una delle due rette separa $A$ e $B$ da ogni punto blu. Lo stesso vale con i colori scambiati.

Se $n$ è pari, dividi i punti rossi in $\frac{n}{2}$ coppie e dai a ciascuna coppia la sua striscia. Si usano $n$ rette. Se $n$ è dispari, guarda i vertici dell'inviluppo convesso. Ce ne sono almeno tre, poiché i $2n + 1 \ge 3$ punti non stanno su una retta.

- Un vertice $C$ è rosso. Qualche retta per $C$ ha tutti gli altri punti da una parte; spostala un poco verso di essi. Ora essa separa $C$ da tutti gli altri punti. Dividi gli altri $n - 1$ punti rossi in coppie e dai a ciascuna coppia la sua striscia. Si usano $1 + (n - 1) = n$ rette.
- Tutti i vertici sono blu. Prendi due vertici vicini $B_1$ e $B_2$ dell'inviluppo convesso. Tutti gli altri punti stanno da una parte della retta $B_1 B_2$; spostala un poco verso di essi, in modo che separi $B_1$ e $B_2$ dal resto. Dividi gli altri $n - 1$ punti blu in coppie e dai a ciascuna coppia la sua striscia. Anche così si usano $n$ rette.

In ogni caso ogni punto rosso è separato da ogni punto blu, quindi le $n$ rette sono buone.

Ora disponi i $2n + 1$ punti su una circonferenza, con i colori alternati tranne in un punto, dove due punti blu sono vicini. La @fig:cgeo-colombian mostra il caso $n = 3$. Percorrendo la circonferenza, il colore cambia $2n$ volte. Siano $x$ e $y$ due punti vicini sulla circonferenza di colori diversi. Qualche retta di un insieme buono li separa, quindi incontra il segmento $xy$. Il segmento e l'arco da $x$ a $y$ delimitano una regione priva di altri punti; la retta entra in questa regione per il segmento e deve uscirne per l'arco. Quindi ciascuno dei $2n$ archi fra punti vicini di colori diversi incontra una retta. Una retta incontra la circonferenza al massimo due volte, quindi sono necessarie almeno $n$ rette.
:::

::: figure fig:cgeo-colombian {fig=d11-cgeo-colombian}
I punti rossi sono punti pieni e i punti blu sono punti vuoti. Primo riquadro: tre punti rossi e quattro punti blu su una circonferenza. Il colore cambia sei volte percorrendo la circonferenza e ogni retta incontra al massimo due dei sei archi, quindi sono necessarie tre rette; tre rette, ciascuna delle quali isola un punto rosso, bastano. Secondo riquadro: la striscia del @lem:cgeo-strip per due punti rossi $A$ e $B$.
:::

Le due metà della dimostrazione hanno forme diverse. La stima dal basso è un conteggio: la configurazione sulla circonferenza ha $2n$ posti che richiedono una retta e ogni retta ne serve al massimo due. La stima dall'alto è una costruzione e per $n$ dispari l'inviluppo convesso dà un punto o una coppia che una retta può isolare.

::: check chk:cgeo-lines
1. In quante regioni 5 rette in posizione generale dividono il piano? Quante di esse sono limitate?
2. Tre rette distinte passano per un punto. Quante regioni ci sono e quante sono limitate?
3. Due punti rossi e tre punti blu stanno su una circonferenza e i colori si alternano, tranne in un punto. Di quante rette ha bisogno un insieme buono?
4. Nella dimostrazione del @lem:cgeo-strip, che cosa succede se $\varepsilon$ è maggiore della distanza di qualche altro punto dalla retta $AB$?
:::
