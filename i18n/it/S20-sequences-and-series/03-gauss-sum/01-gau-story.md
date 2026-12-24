---
title: "La storia e il trucco"
source: content/S20-sequences-and-series/03-gauss-sum/01-gau-story.md
source_hash: "356b8765"
translator: agent
reviewed_by: ""
---

Carl Friedrich Gauss nacque il 30 aprile 1777 a Braunschweig, nel nord della Germania. Divenne un matematico famoso e si occupò di numeri, di astronomia e della forma della Terra [@oconnor1996b]. La storia della sua somma è raccontata in molte forme. Cominciamo dalla più antica che abbiamo.

## Il racconto più antico

Gauss morì a Göttingen nel 1855. L'anno seguente Wolfgang Sartorius von Waltershausen, che lo conobbe a Göttingen, pubblicò un breve libro in sua memoria [@sartorius1856, pp. 12 e 13]. Vi si racconta che Gauss entrò nella scuola di un maestro di nome Büttner nel 1784, dopo il suo settimo compleanno. Un centinaio di bambini sedeva in un'unica stanza bassa, e il maestro camminava tra loro con una frusta in mano.

Dopo due anni Gauss entrò nella classe di aritmetica. Büttner aveva appena dato da sommare una progressione aritmetica, quando Gauss mise sul banco la sua lavagnetta e disse, nel dialetto di Braunschweig, «Ligget se'»: è lì. Sulla sua lavagnetta c'era un solo numero, ed era corretto. Molte delle altre risposte erano sbagliate. Il libro dice che Gauss raccontava spesso questa storia, con piacere, quando era vecchio.

Il libro non dice quali numeri dovesse sommare la classe, né come Gauss trovò la somma. I libri successivi riempiono questi dettagli. Molti di essi dicono che i numeri erano da 1 a 100 e che Gauss li sommò in 50 coppie di 101 [@oconnor1996b]. Brian Hayes raccolse molte versioni della storia [@hayes2006]. I numeri, l'età di Gauss e il metodo cambiano da una versione all'altra, quindi non possiamo sapere che cosa accadde in quella stanza. La @fig:gau-timeline mette le date in ordine.

::: figure fig:gau-timeline {fig=s20-gau-timeline width=1}
Le date della storia. Gauss nasce nel 1777, entra nella scuola di Büttner nel 1784 e passa nella classe di aritmetica circa due anni dopo. Muore nel 1855, e nel 1856 il libro di Sartorius von Waltershausen racconta la storia. Nel 2006 Hayes ne confronta le versioni.
:::

## Il trucco delle coppie

Il trucco della storia vale per qualsiasi numero pari di termini. La @fig:gau-pairs (a) lo mostra per i numeri da 1 a 10. Il primo e l'ultimo danno $1 + 10 = 11$. Quando da ogni estremo ci si sposta di un passo verso l'interno, il numero a sinistra aumenta di 1 e quello a destra diminuisce di 1, quindi la coppia dà comunque 11. I 10 numeri formano 5 coppie, e la somma è $5 \cdot 11 = 55$.

::: figure fig:gau-pairs {fig=s20-gau-pairs width=1}
(a) I numeri da 1 a 10 formano 5 coppie, e ogni coppia dà 11. (b) I numeri da 1 a 9 formano 4 coppie di 10, e il numero centrale 5 non ha un compagno.
:::

Per un numero dispari di termini, un numero resta in mezzo. La @fig:gau-pairs (b) mostra i numeri da 1 a 9: quattro coppie di 10 e il numero centrale 5, quindi la somma è $4 \cdot 10 + 5 = 45$. Questo funziona, ma dobbiamo trattare i due casi in modi diversi. Un trucco migliore li tratta allo stesso modo.

## Il trucco delle due righe

Scriviamo la somma due volte, una volta in ordine crescente e una volta in ordine decrescente, come nella @fig:gau-rows. Ogni colonna contiene un numero e il suo compagno, quindi ogni colonna dà la stessa somma.

::: figure fig:gau-rows {fig=s20-gau-rows width=1}
La somma $1 + 2 + \dots + 9$ scritta in ordine crescente e in ordine decrescente. Ognuna delle 9 colonne dà 10, quindi le due righe contengono $9 \cdot 10 = 90$, e una riga contiene 45.
:::

::: proposition prop:gau-first-n (La somma dei primi $n$ numeri interi)
Per ogni numero intero $n \ge 1$,
$$ 1 + 2 + 3 + \dots + n = \frac{n(n + 1)}{2}. $$
:::

::: proof
Chiamiamo $S$ la somma. Scriviamola in ordine crescente e in ordine decrescente:
$$ S = 1 + 2 + \dots + (n - 1) + n, \qquad S = n + (n - 1) + \dots + 2 + 1. $$
Sommiamo le due righe colonna per colonna. Nella colonna $k$ il numero in alto è $k$ e quello in basso è $n + 1 - k$, quindi la colonna dà $n + 1$. Ci sono $n$ colonne, quindi $2S = n(n + 1)$. Dividiamo per 2.
:::

La dimostrazione non chiede se $n$ sia pari o dispari. Il prodotto $n(n + 1)$ è sempre pari, poiché uno tra due numeri consecutivi è pari, quindi la formula dà sempre un numero intero.

::: example ex:gau-thousand (Somme più grandi)
Per $n = 100$ la formula dà $\frac{100 \cdot 101}{2} = 5050$, il numero della storia. Per $n = 1000$ dà $\frac{1000 \cdot 1001}{2} = 500\,500$.

La somma $51 + 52 + \dots + 100$ è la somma fino a 100 meno la somma fino a 50: $5050 - \frac{50 \cdot 51}{2} = 5050 - 1275 = 3775$. Anche le due righe danno questo risultato. Ci sono 50 numeri, e ogni colonna dà $51 + 100 = 151$, quindi la somma è $\frac{50 \cdot 151}{2} = 3775$.
:::

::: pitfall pit:gau-odd-pairs (Un numero dispari di termini a coppie)
Tom somma $1 + 2 + \dots + 99$ a coppie: «Ogni coppia dà 100, e 99 numeri formano 50 coppie, quindi la somma è 5000.» Ma 99 numeri formano 49 coppie e un numero centrale, 50. La somma è $49 \cdot 100 + 50 = 4950$. La formula dà $\frac{99 \cdot 100}{2} = 4950$ senza bisogno di contare alcuna coppia.
:::

::: check chk:gau-story
1. Che cosa dice il racconto più antico della storia sui numeri che la classe doveva sommare?
2. Calcola $1 + 2 + \dots + 60$.
3. Calcola $101 + 102 + \dots + 200$ in due modi.
4. Nella dimostrazione della @prop:gau-first-n, quali due numeri stanno nella colonna 7 quando $n = 20$?
:::
