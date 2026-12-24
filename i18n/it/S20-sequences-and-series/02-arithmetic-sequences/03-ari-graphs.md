---
title: "Progressioni aritmetiche e rette"
source: content/S20-sequences-and-series/02-arithmetic-sequences/03-ari-graphs.md
source_hash: "3d496a49"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 hai rappresentato una successione come punti: il termine $a_n$ è il punto $(n, a_n)$. La successione $8, 11, 14, 17, \dots$ con $a_n = 3n + 5$ dà i punti della @fig:ari-line. Stanno su una retta.

::: figure fig:ari-line {fig=s20-ari-line width=0.72}
I punti $(n, a_n)$ della successione $a_n = 3n + 5$. Stanno sulla retta $y = 3x + 5$. Ogni passo di 1 verso destra sale di 3, quindi la pendenza è la ragione 3. La retta incontra l'asse verticale in $a_1 - d = 5$.
:::

## I punti stanno su una retta

La regola generale $a_n = dn + (a_1 - d)$ della sezione precedente è un'espressione lineare in $n$. Il teorema seguente afferma che le progressioni aritmetiche sono esattamente le successioni con una regola lineare.

::: theorem thm:ari-linear (Le progressioni aritmetiche sono lineari)
Una successione $a_1, a_2, \dots$ è aritmetica se e solo se esistono numeri $p$ e $q$ tali che
$$ a_n = pn + q \quad \text{per ogni } n \ge 1. $$
In questo caso $p = d$, la ragione, e $q = a_1 - d$.
:::

::: proof
Supponiamo che la successione sia aritmetica con ragione $d$. Per la @prop:ari-nth, $a_n = a_1 + (n - 1)d = dn + (a_1 - d)$. Quindi $p = d$ e $q = a_1 - d$ vanno bene.

Supponiamo ora che $a_n = pn + q$ per ogni $n$. Allora
$$ a_{n+1} - a_n = p(n + 1) + q - (pn + q) = p $$
per ogni $n$. Quindi la successione è aritmetica, con ragione $p$. Infine, $a_1 = p + q$, quindi $q = a_1 - p = a_1 - d$.
:::

Quindi una progressione aritmetica è la [[linear-function|funzione lineare]] $f(x) = dx + (a_1 - d)$ di S14, usata solo nei numeri interi $x = 1, 2, 3, \dots$. I suoi punti stanno sul grafico di $f$, una retta con [[slope-of-line|pendenza]] $d$. Un passo di 1 verso destra è un passo orizzontale di 1, e il passo verticale è $a_{n+1} - a_n = d$.

::: pitfall pit:ari-dots (Una successione è fatta di punti, non è una retta)
La retta che passa per i punti ci aiuta a vedere la successione, ma la successione non ha alcun termine tra i punti. Nella @fig:ari-line la retta passa per $(2.5, 12.5)$, ma non esiste alcun termine $a_{2.5}$. Quando risolviamo un'equazione come $3n + 5 = 13$ e otteniamo $n = \frac83$, la risposta è «nessun termine», non «il termine numero $\frac83$».
:::

## In salita, in discesa o in piano

Il segno di $d$ ci dice come si muovono i punti, come nella @fig:ari-signs. Se $d > 0$, allora $a_{n+1} = a_n + d > a_n$, quindi ogni termine è maggiore del termine precedente. Se $d < 0$, ogni termine è minore del termine precedente. Se $d = 0$, tutti i termini sono uguali.

::: figure fig:ari-signs {fig=s20-ari-signs width=1}
Tre progressioni aritmetiche. (a) Con $d = 2$ i punti salgono. (b) Con $d = 0$ restano alla stessa altezza. (c) Con $d = -1.5$ scendono.
:::

Una progressione con $d > 0$ fa più che salire: supera ogni numero, per grande che sia.

::: proposition prop:ari-unbounded (Nessun limite superiore)
Sia $a_1, a_2, \dots$ una progressione aritmetica con $d > 0$ e sia $M$ un numero qualsiasi. Allora $a_n > M$ per ogni numero intero $n > 1 + \frac{M - a_1}{d}$.
:::

::: proof
Se $n > 1 + \frac{M - a_1}{d}$, allora $n - 1 > \frac{M - a_1}{d}$. Moltiplicando per $d > 0$, la disuguaglianza mantiene il verso: $(n - 1)d > M - a_1$. Quindi $a_n = a_1 + (n - 1)d > M$.
:::

Per esempio, i termini di $3, 7, 11, \dots$ superano un milione quando $n > 1 + \frac{1\,000\,000 - 3}{4} = 250\,000.25$, quindi da $n = 250\,001$ in poi. Allo stesso modo, una successione con $d < 0$ scende sotto ogni numero. Questo fatto ritorna nel Capitolo 10, dove sommiamo un numero infinito di termini.

## Quando due successioni si incontrano?

Due progressioni aritmetiche sono due rette di punti. Le loro rette si incontrano in un punto, a meno che non abbiano la stessa pendenza. Il punto dà la posizione di un termine solo quando la sua prima coordinata è un numero intero.

::: example ex:ari-meet (Lan e Minh risparmiano)
Lan ha 200 e risparmia 15 ogni settimana. Minh ha 90 e risparmia 35 ogni settimana. Dopo $n$ settimane Lan ha $L_n = 200 + 15n$ e Minh ha $M_n = 90 + 35n$. Quando Minh ha per la prima volta più di Lan?

Minh ne ha di più quando $90 + 35n > 200 + 15n$, cioè quando $20n > 110$, cioè $n > 5.5$. La prima settimana intera è $n = 6$, come mostra la @fig:ari-meet. Allora Minh ha 300 e Lan ne ha 290. Alla settimana 5 Lan ha ancora di più: 275 contro 265.
:::

::: figure fig:ari-meet {fig=s20-ari-meet width=0.72}
Il denaro di Lan (retta meno ripida) e di Minh (retta più ripida) dopo $n$ settimane. Le rette tratteggiate si incrociano in $n = 5.5$, che non è una settimana. Alla settimana 5 Lan è in vantaggio, e alla settimana 6 Minh è in vantaggio.
:::

::: check chk:ari-graphs
1. Scrivi $a_n = 7 + 4(n - 1)$ nella forma $pn + q$. Qual è la pendenza della retta che passa per i suoi punti?
2. Una successione ha $a_n = 12 - 0.5n$. È aritmetica? Cresce o decresce?
3. Quali termini di $5, 9, 13, \dots$ sono maggiori di 1000?
4. La successione $a_n = n^2 + 1$ è aritmetica? Usa il @thm:ari-linear oppure calcola le differenze.
:::
