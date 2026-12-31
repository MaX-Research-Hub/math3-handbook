---
title: I gruppi
source: content/G9-differential-topology/08-cobordism/02-cobd-groups.md
source_hash: "0b40e6e7"
translator: agent
reviewed_by: ""
---

In questo capitolo una varietà chiusa è compatta senza bordo. Può avere un numero finito di componenti, tutte della stessa dimensione, e può essere vuota. L'insieme vuoto è una varietà di ogni dimensione, e ha un'orientazione.

## La definizione

::: definition def:cobd-cobordism (Cobordismo) {lean="none: Mathlib has only SingularManifold for the objects of a bordism theory, and no cobordism relation"}
Siano $M$ e $M'$ varietà chiuse di dimensione $n$. Un **cobordismo** da $M$ a $M'$ è una $(n+1)$-varietà compatta $W$ con un diffeomorfismo $\partial W \cong M \sqcup M'$. Se esiste un cobordismo di questo tipo, $M$ e $M'$ sono *cobordanti*.

Siano $M$ e $M'$ orientate. Un *cobordismo orientato* da $M$ a $M'$ è una $(n+1)$-varietà compatta orientata $W$ con un diffeomorfismo $\partial W \cong (-M) \sqcup M'$ che conserva l'orientazione, dove $\partial W$ ha l'[[boundary-orientation|orientazione del bordo]]. Scrivi $\partial W = M' - M$. Se esiste un cobordismo di questo tipo, $M$ e $M'$ sono *cobordanti con orientazione*.
:::

Una varietà *è bordo* se è cobordante alla varietà vuota, cioè se è il bordo di una varietà compatta. Con le orientazioni chiediamo una $W$ compatta orientata con $\partial W = M$.

Il primo esempio è il cilindro $W = [0, 1] \times M$. Il versore uscente è $\partial_t$ in $t = 1$ e $-\partial_t$ in $t = 0$, e viene per primo. Quindi $\partial W = \{1\} \times M - \{0\} \times M$, come nel Capitolo 4, e $W$ è un cobordismo orientato da $M$ a $M$. La stessa varietà $W$ è anche un cobordismo da $M \sqcup M$ a $\emptyset$. *Ogni varietà è bordo insieme a una seconda copia di se stessa.* Con le orientazioni è $M \sqcup (-M)$ quella che è bordo. Quale estremità si chiama inizio è una questione di nomi, ma il segno segue la scelta.

::: pitfall pit:cobd-coarse (Cobordante non è quasi uguale)
Due varietà cobordanti non hanno per forza la stessa omologia, lo stesso tipo di omotopia né lo stesso numero di componenti. Inoltre, la relazione richiede una $W$ compatta. Ogni $M$ chiusa è il bordo della varietà non compatta $[0, 1) \times M$, quindi senza questa parola tutte le varietà sarebbero cobordanti.
:::

## Somma e prodotto

::: theorem thm:cobd-group (Gruppi e anelli del cobordismo) {lean="none: Mathlib has no cobordism relation"}
1. Essere cobordanti è una relazione di equivalenza sulle varietà chiuse di dimensione $n$, ed essere cobordanti con orientazione è una relazione di equivalenza sulle varietà chiuse orientate di dimensione $n$. Le varietà diffeomorfe sono cobordanti, e con le orientazioni vale lo stesso se il diffeomorfismo le conserva. Le classi formano un insieme in ogni caso. L'insieme delle classi $[M]$ senza orientazione è $\mathfrak{N}_n$, e con l'orientazione è $\Omega_n$.
2. Ponendo $[M] + [N] = [M \sqcup N]$ tutti e due gli insiemi sono gruppi abeliani. Lo zero è $[\emptyset]$, la classe di tutte le varietà che sono bordo. In $\Omega_n$ si ha $-[M] = [-M]$. In $\mathfrak{N}_n$ si ha $2[M] = 0$ per ogni $M$.
3. Ponendo $[M] \cdot [N] = [M \times N]$ le somme dirette $\mathfrak{N}_* = \bigoplus_n \mathfrak{N}_n$ e $\Omega_* = \bigoplus_n \Omega_n$ sono anelli graduati associativi, e il punto è l'unità. $\mathfrak{N}_*$ è commutativo. In $\Omega_*$ si ha $xy = (-1)^{mn} yx$ per $x \in \Omega_m$ e $y \in \Omega_n$.
:::

Chiamiamo $\mathfrak{N}_n$ e $\Omega_n$ l'$n$-esimo **gruppo di cobordismo** senza e con orientazione, e $\mathfrak{N}_*$ e $\Omega_*$ l'**anello di cobordismo** senza e con orientazione.

::: proof
*Punto 1.* Scriviamo il caso orientato; per l'altro basta omettere i segni. Sia $\varphi \colon M \to M'$ un diffeomorfismo che conserva l'orientazione. Allora $[0, 1] \times M$, con l'identità in $0$ e $\varphi$ in $1$, è un cobordismo da $M$ a $M'$. Per $\varphi = \mathrm{id}$ questo dà la riflessività. Se $\partial W = M' - M$, allora $\partial(-W) = M - M'$, quindi la relazione è simmetrica. Siano $\partial W = M' - M$ e $\partial W' = M'' - M'$. Incolla $W$ e $W'$ lungo $M'$ (@prop:tubn-gluing). In $\partial W$ questa parte ha l'orientazione di $M'$, e in $\partial W'$ quella opposta. Quindi l'applicazione di incollaggio inverte le orientazioni del bordo, e la parte 4 di quella proposizione dà un'orientazione di $W \cup W'$ che le prolunga tutte e due. Il bordo è $M'' - M$.

Per il @thm:msrd-whitney ogni $n$-varietà chiusa è diffeomorfa a una sottovarietà di $\mathbb{R}^{2n+1}$. Quindi ogni classe contiene una sottovarietà di $\mathbb{R}^{2n+1}$, con un'orientazione nel caso orientato. Queste formano un insieme, e anche le classi formano un insieme.

*Punto 2.* Se $\partial W = M' - M$ e $\partial V = N' - N$, allora $\partial(W \sqcup V) = M' \sqcup N' - M \sqcup N$. Quindi la somma è ben definita. È associativa e commutativa con zero $[\emptyset]$, poiché lo è l'unione disgiunta, a meno di un diffeomorfismo. $[M] = 0$ significa esattamente che $M$ è bordo. Il cilindro ha bordo $M \sqcup (-M)$, e senza orientazioni $M \sqcup M$. Questo dimostra le ultime due affermazioni.

*Punto 3.* Sia $\partial W = M' - M$ e sia $N$ chiusa. I versori uscenti di $W \times N$ sono quelli di $W$, e vengono per primi, quindi $\partial(W \times N) = \partial W \times N = M' \times N - M \times N$. Sia $\partial V = N' - N$. Un punto del bordo di $M \times V$ ha una base positiva della forma (base di $TM$, versore uscente, base di $T\partial V$). Per portare il versore uscente in testa servono $m = \dim M$ scambi. Quindi $\partial(M \times V) = (-1)^m M \times \partial V$, e $(-1)^m (M \times V)$ è un cobordismo orientato da $M \times N$ a $M \times N'$. Quindi il prodotto è ben definito. È distributivo e associativo perché queste leggi valgono per gli insiemi, e il punto con segno $+1$ è l'unità. Lo scambio $M \times N \to N \times M$ è un diffeomorfismo che moltiplica l'orientazione per $(-1)^{mn}$.
:::

La somma connessa non dà nulla di nuovo. $M \mathbin{\#} N$ si ottiene da $M \sqcup N$ con una chirurgia su due punti (@def:tubn-connected-sum, @def:hndl-surgery), con embedding di dischi compatibili con le orientazioni. La chirurgia inserisce un tubo $[-1, 1] \times S^{n-1}$ tra le due parti. Questo tubo è un collare, quindi il risultato è diffeomorfo all'incollaggio diretto. Per la @prop:hndl-trace la traccia di questa chirurgia è un cobordismo orientato. Quindi per varietà connesse orientate di dimensione $n \geq 2$
$$ [M \mathbin{\#} N] = [M] + [N] \quad \text{in } \Omega_n , $$ {#eq:cobd-sum}
e senza orientazioni vale lo stesso in $\mathfrak{N}_n$, per ogni scelta dei dischi.

## Dimensioni 0, 1 e 2

::: proposition prop:cobd-low (I gruppi in basse dimensioni) {lean="none: Mathlib has no cobordism relation and no classification of surfaces"}
1. $\Omega_0 \cong \mathbb{Z}$ con la somma dei segni dei punti, e $\mathfrak{N}_0 \cong \mathbb{Z}/2$ con il numero dei punti.
2. $\Omega_1 = 0$ e $\mathfrak{N}_1 = 0$.
3. $\Omega_2 = 0$, e $\mathfrak{N}_2 \cong \mathbb{Z}/2$ con generatore $[\mathbb{R}P^2]$.
:::

::: proof
*Punto 1.* Una 0-varietà chiusa orientata è un insieme finito di punti con segni. La somma dei segni del bordo di una 1-varietà compatta orientata è $0$ (@eq:oint-sum-zero). Quindi la somma dei segni è un omomorfismo $s \colon \Omega_0 \to \mathbb{Z}$, ed è suriettivo. Se $s = 0$, raggruppa i punti a coppie di segni opposti. Ogni coppia è il bordo di un intervallo, quindi la classe è $0$. Senza segni, un insieme finito è bordo esattamente quando il suo numero di punti è pari, per la @prop:pou-one-manifolds.

*Punto 2.* Per la @prop:pou-one-manifolds una 1-varietà chiusa è un'unione finita di circonferenze. Ogni circonferenza è bordo di un disco, e con l'orientazione giusta del disco questo vale per tutte e due le orientazioni della circonferenza.

*Punto 3.* La sfera $S^2$ è bordo della palla, e il toro $T^2 = S^1 \times S^1$ è bordo di $D^2 \times S^1$, con ogni orientazione. Per il @thm:hndl-surfaces una superficie connessa chiusa orientata è $S^2$ o $\#^g \, T^2$, e l'@eq:cobd-sum dà $[\#^g \, T^2] = g [T^2] = 0$. Quindi $\Omega_2 = 0$. Una superficie connessa chiusa senza orientazione è $\#^h \, \mathbb{R}P^2$, e la sua classe è $h [\mathbb{R}P^2]$ in $\mathfrak{N}_2$. Poiché $2[\mathbb{R}P^2] = 0$, il gruppo $\mathfrak{N}_2$ ha al più i due elementi $0$ e $[\mathbb{R}P^2]$. I due sono distinti, perché $\chi(\mathbb{R}P^2) = 1$ è dispari e la caratteristica di Eulero di un bordo è pari (@eq:hndl-euler-boundary).
:::

La dimostrazione mostra anche come leggere la classe di una superficie chiusa in $\mathfrak{N}_2$: è $\chi$ modulo $2$.

::: example ex:cobd-klein (La bottiglia di Klein è bordo)
Per l'@ex:tubn-rp2-sum la bottiglia di Klein è $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$. Quindi la sua classe è $2[\mathbb{R}P^2] = 0$. Possiamo anche vedere una 3-varietà con questo bordo. Prendi $[0, 1] \times D^2$ e incolla le due estremità con una riflessione del disco. Il bordo di questa *bottiglia di Klein solida* è $[0, 1] \times S^1$ con le estremità incollate con una riflessione della circonferenza, e questa è la bottiglia di Klein. È bordo solo senza orientazione, poiché lei stessa non ha un'orientazione.
:::

::: example ex:cobd-rp3 (Lo spazio proiettivo di dimensione 3 è bordo)
Sia $E = \{ (x, v) \in S^2 \times \mathbb{R}^3 : x \cdot v = 0 \}$ il fibrato tangente della sfera, e sia $D(E)$ la parte con $|v| \leq 1$. Questa è una 4-varietà compatta, poiché $1$ è un valore regolare di $|v|^2$ su $E$. Il suo bordo è l'insieme delle coppie di versori ortogonali. L'applicazione $(x, v) \mapsto (x, v, x \times v)$ è un diffeomorfismo da questo insieme a $SO(3)$, dove i tre vettori sono le colonne. Per il @thm:lgp-su2-so3 si ha $SO(3) \cong \mathbb{R}P^3$. Quindi $\mathbb{R}P^3$ è lo spazio totale di un fibrato a circonferenze su $S^2$, ed è bordo del fibrato in dischi. $E$ è orientabile come varietà: una base positiva di $T_xS^2$ ne dà una di $T_xS^2 \oplus E_x$, e le due scelte danno la stessa orientazione. Quindi $[\mathbb{R}P^3] = 0$ anche in $\Omega_3$.
:::

Il piano proiettivo è diverso. Vedremo nella Sezione 8.6 che nessun $\mathbb{R}P^{2k}$ con $k \geq 0$ è bordo.

## I cobordismi come frecce

Possiamo usare un cobordismo come freccia da $M$ a $M'$, e incollare frecce una dopo l'altra. Due cobordismi orientati da $M$ a $M'$ danno la stessa freccia se un diffeomorfismo tra essi è l'identità sul bordo. Per la parte 3 della @prop:tubn-gluing la varietà incollata non dipende dai collari, quindi la composizione è ben definita. È associativa, e il cilindro è l'identità. Gli oggetti e le frecce con una composizione di questo tipo formano una *categoria*. Qui gli oggetti sono le $n$-varietà chiuse orientate, e l'unione disgiunta mette oggetti e frecce uno accanto all'altro.

Atiyah [@atiyah1988] descrisse una *teoria di campo topologica* con assomi di questo tipo. Con le nostre parole è una regola $Z$ che associa a ogni oggetto uno spazio vettoriale complesso di dimensione finita e a ogni freccia un'applicazione lineare. Rispetta le composizioni e le identità, trasforma le unioni disgiunte in prodotti tensoriali, e $Z(\emptyset) = \mathbb{C}$. Una $Z$ di questo tipo associa a ogni $(n+1)$-varietà chiusa un numero, poiché una varietà chiusa è una freccia da $\emptyset$ a $\emptyset$.

Per $n = 1$ tutti gli oggetti sono unioni di circonferenze. Sia $A = Z(S^1)$. Il pantalone, letto da due circonferenze a una, dà un'applicazione lineare $m \colon A \otimes A \to A$. Il disco, letto come freccia da $\emptyset$ a $S^1$, dà un elemento $1 \in A$. Incolla il disco a una delle due aperture del pantalone, e il risultato è un cilindro. Quindi $1$ è un'unità per il prodotto $m$. Incolla due pantaloni nei due modi possibili. Tutti e due i risultati sono una sfera privata di quattro dischi, e la classificazione delle superfici dà un diffeomorfismo tra essi che rispetta le quattro circonferenze. Quindi $m$ è associativa, e nello stesso modo è commutativa. Il disco nell'altra direzione dà un'applicazione lineare $\varepsilon \colon A \to \mathbb{C}$. Il cilindro, letto da due circonferenze a $\emptyset$, dà la forma $(a, b) \mapsto \varepsilon(ab)$, e questa forma è non degenere. Quindi una teoria in dimensione 2 dà un'algebra commutativa $A$ di dimensione finita con un'applicazione $\varepsilon$ di questo tipo, e le leggi algebriche sono disegni di superfici.

Non usiamo più questo linguaggio. I gruppi $\mathfrak{N}_n$ e $\Omega_n$ pongono una domanda più semplice: non quante frecce ci sono, ma se ce n'è una.

::: check chk:cobd-groups
1. Sia $M$ una varietà chiusa orientata con un diffeomorfismo $M \to M$ che inverte l'orientazione. Dimostra che $2[M] = 0$ in $\Omega_n$.
2. In $\Omega_*$, che cosa dice la regola per $xy$ e $yx$ su $x^2$ se $x$ ha grado dispari?
3. Calcola la classe in $\mathfrak{N}_2$ di $T^2 \mathbin{\#} \mathbb{R}P^2$ e dell'unione disgiunta di tre bottiglie di Klein e cinque piani proiettivi.
:::
