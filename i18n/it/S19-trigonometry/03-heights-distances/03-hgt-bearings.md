---
title: "Azimut"
source: content/S19-trigonometry/03-heights-distances/03-hgt-bearings.md
source_hash: "0d4e5d27"
translator: agent
reviewed_by: ""
---

Su una mappa o in mare, una direzione è data da un angolo a partire dal nord. Marinai, piloti ed escursionisti con una bussola usano questo sistema, e porta a triangoli rettangoli con un lato verso nord e uno verso est.

## Direzioni come angoli dal nord

::: definition def:hgt-bearing (Azimut)
L'**azimut** di un punto $B$ da un punto $A$ è l'angolo dalla direzione nord in $A$ alla semiretta $AB$, misurato in senso orario. Si scrive con tre cifre, da $000^\circ$ fino a $360^\circ$ escluso.
:::

Quindi est ha azimut $090^\circ$, sud $180^\circ$ e ovest $270^\circ$. La @fig:hgt-bearing mostra gli azimut $060^\circ$ e $300^\circ$. Le tre cifre evitano errori quando un numero viene letto via radio: «zero sei zero» non può essere sentito come «seicento».

::: figure fig:hgt-bearing {fig=s19-hgt-bearing width=0.85}
(a) La semiretta $AB$ ruota di $60^\circ$ in senso orario dal nord: l'azimut di $B$ da $A$ è $060^\circ$. (b) L'azimut $300^\circ$ punta a nord-ovest, $60^\circ$ a ovest del nord.
:::

::: pitfall pit:hgt-clockwise (Azimut e angoli nel piano)
In matematica misuriamo gli angoli in senso antiorario dall'asse $x$ positivo, che punta a est. Un azimut si misura in senso orario dal nord. Quindi l'azimut $060^\circ$ corrisponde alla direzione a $30^\circ$ sopra l'asse $x$, non a $60^\circ$. Disegna sempre la retta del nord e segna l'angolo da essa.
:::

## Componenti est e nord di un tragitto

Sia $B$ alla distanza $d$ da $A$ secondo l'azimut $b$. Cala la perpendicolare da $B$ alla retta nord-sud per $A$. Si ottiene un triangolo rettangolo con ipotenusa $d$. I suoi cateti indicano quanto $B$ è a est o a ovest di $A$, e quanto è a nord o a sud.

::: proposition prop:hgt-components (Componenti est e nord)
Sia $B$ alla distanza $d$ da $A$ secondo l'azimut $b$ con $0^\circ < b < 90^\circ$. Allora $B$ è $d \sin b$ a est di $A$ e $d \cos b$ a nord di $A$.
:::

::: proof
Sia $K$ il piede della perpendicolare da $B$ alla retta del nord in $A$. Il triangolo $AKB$ ha l'angolo retto in $K$, l'ipotenusa $AB = d$ e l'angolo $b$ in $A$. Il cateto opposto a $b$ è $KB$, la distanza verso est, quindi $KB = d \sin b$. Il cateto adiacente è $AK$, la distanza verso nord, quindi $AK = d \cos b$.
:::

Per le altre direzioni, usa l'angolo acuto tra la semiretta $AB$ e la retta nord-sud:

| azimut $b$ | angolo acuto | est o ovest | nord o sud |
|---|---|---|---|
| $0^\circ < b < 90^\circ$ | $b$ | $d \sin b$ est | $d \cos b$ nord |
| $90^\circ < b < 180^\circ$ | $180^\circ - b$ | $d \sin(180^\circ - b)$ est | $d \cos(180^\circ - b)$ sud |
| $180^\circ < b < 270^\circ$ | $b - 180^\circ$ | $d \sin(b - 180^\circ)$ ovest | $d \cos(b - 180^\circ)$ sud |
| $270^\circ < b < 360^\circ$ | $360^\circ - b$ | $d \sin(360^\circ - b)$ ovest | $d \cos(360^\circ - b)$ nord |

Il Capitolo 5 definisce il seno e il coseno di ogni angolo. Allora una sola regola copre tutte e quattro le righe: $B$ è $d \sin b$ a est e $d \cos b$ a nord, dove un numero negativo significa ovest o sud.

## Il tragitto di ritorno

::: proposition prop:hgt-back (Azimut inverso)
Se l'azimut di $B$ da $A$ è $b$, allora l'azimut di $A$ da $B$ è $b + 180^\circ$ quando $b < 180^\circ$, e $b - 180^\circ$ quando $b \ge 180^\circ$.
:::

::: proof
Le componenti est e nord del tragitto da $B$ ad $A$ sono le componenti del tragitto da $A$ a $B$ con i segni cambiati: est diventa ovest e nord diventa sud. Nella tabella qui sopra, questo sposta una riga di due posti in basso o in alto, e l'angolo acuto resta invariato. Gli azimut nella nuova riga differiscono da $b$ di $180^\circ$.
:::

Per esempio, l'azimut di $A$ da $B$ nella @fig:hgt-bearing (a) è $240^\circ$.

## Un tragitto in due parti

Nella @fig:hgt-ship una nave cambia rotta una volta, e le due rotte formano un angolo retto.

::: figure fig:hgt-ship {fig=s19-hgt-ship width=0.55}
Una nave percorre 12 km da $S$ secondo l'azimut $060^\circ$ fino a $T$, poi 8 km secondo l'azimut $150^\circ$ fino a $E$. Le due rotte differiscono di $90^\circ$, quindi l'angolo in $T$ è retto.
:::

::: example ex:hgt-ship (Una virata di un angolo retto)
Una nave percorre 12 km secondo l'azimut $060^\circ$, poi 8 km secondo l'azimut $150^\circ$. A che distanza si trova dal punto di partenza, e secondo quale azimut deve navigare per tornare?

I due azimut differiscono di $90^\circ$, quindi in $T$ la rotta gira di un angolo retto (@fig:hgt-ship). Il teorema di Pitagora dà $SE = \sqrt{12^2 + 8^2} = \sqrt{208} \approx 14.42$ km. Nel triangolo rettangolo $STE$, $\tan \angle TSE = \frac{8}{12}$, quindi $\angle TSE \approx 33.69^\circ$. L'azimut di $E$ da $S$ è $60^\circ + 33.69^\circ \approx 093.7^\circ$. Per la @prop:hgt-back, la nave deve navigare secondo l'azimut $273.7^\circ$ per tornare.
:::

Quando la virata non è di un angolo retto, somma le componenti est e nord delle due rotte.

::: example ex:hgt-two-legs (Somma delle componenti)
Un escursionista percorre 10 km secondo l'azimut $030^\circ$ e poi 6 km secondo l'azimut $110^\circ$. Trova la distanza e l'azimut dal punto di partenza.

La prima tratta copre $10 \sin 30^\circ = 5$ km verso est e $10 \cos 30^\circ \approx 8.660$ km verso nord. La seconda tratta ha angolo acuto $180^\circ - 110^\circ = 70^\circ$ con la retta del sud. Copre $6 \sin 70^\circ \approx 5.638$ km verso est e $6 \cos 70^\circ \approx 2.052$ km verso sud. Nel complesso l'escursionista è $5 + 5.638 = 10.638$ km a est e $8.660 - 2.052 = 6.608$ km a nord del punto di partenza. Quindi la distanza è $\sqrt{10.638^2 + 6.608^2} \approx 12.52$ km. L'azimut $b$ soddisfa $\tan b = \frac{10.638}{6.608}$, quindi $b \approx 058.2^\circ$.
:::

Il Capitolo 4 risolve lo stesso problema con il teorema del coseno, in un solo triangolo.

::: check chk:hgt-bearings
1. Scrivi gli azimut di nord-est, sud-est e sud-ovest.
2. L'azimut di $Q$ da $P$ è $215^\circ$. Qual è l'azimut di $P$ da $Q$?
3. Un aereo percorre 300 km secondo l'azimut $250^\circ$. Quanto si trova a ovest e quanto a sud del punto di partenza?
:::
