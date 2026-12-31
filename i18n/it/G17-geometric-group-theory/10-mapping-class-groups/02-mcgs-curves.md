---
title: Curve su una superficie
source: content/G17-geometric-group-theory/10-mapping-class-groups/02-mcgs-curves.md
source_hash: "1ed2d560"
translator: agent
reviewed_by: ""
---

In questo capitolo $S$ è una superficie compatta, connessa e orientata, forse con bordo, insieme a un insieme finito $P$ di punti marcati nel suo interno. $S_g$ è la superficie chiusa di genere $g$ senza punti marcati, e $S_{g,n}$ è la stessa superficie con $n$ punti marcati.

Una *curva* è l'immagine di un'applicazione continua iniettiva $S^1 \to S'$, dove $S'$ è $S$ privato di $\partial S$ e $P$. Non ha direzione, a meno che non la chiamiamo orientata. Una curva è *banale* se delimita un disco in $S$ con al più un punto marcato. È *periferica* se delimita un anello senza punti marcati insieme a una circonferenza di $\partial S$. Tutte le altre curve sono *essenziali*. Una curva è *separante* se taglia $S$ in due pezzi (@fig:mcgs-curves).

::: figure fig:mcgs-curves {fig=g17-mcgs-curves width=0.95}
Curve sulla superficie di genere $2$. La curva $s$ separa, con un toro con un buco da ogni parte. Le altre curve non separano, e le curve disgiunte $b_1, b_2, c_1$ tagliano la superficie in due sfere con tre buchi.
:::

::: definition def:mcgs-isotopy (Isotopia di curve)
Un'**isotopia di curve** da $a$ a $a'$ è una famiglia continua di curve $a_s$, $0 \leq s \leq 1$, in $S'$ con $a_0 = a$ e $a_1 = a'$. Se esiste, $a$ e $a'$ sono *isotope*. Un'*isotopia della superficie* è una famiglia continua di omeomorfismi $f_s \colon S \to S$ che fissa ogni punto di $\partial S$ e $P$.
:::

Un'omotopia può permettere a una curva di intersecare se stessa nel percorso. Su una superficie questo non fa differenza, ma non diamo le dimostrazioni, che sono lunghe.

::: theorem thm:mcgs-homotopy-isotopy (Omotopia e isotopia, enunciati) {lean="none: not in Mathlib"}
1. Due curve non banali che sono omotope in $S'$ sono isotope. Lo stesso vale per due archi incorporati con gli stessi estremi in $\partial S$ e con l'interno in $S'$, se gli estremi restano fissi.
2. Una curva omotopa a un punto in $S'$ delimita un disco senza punti marcati. Due curve non banali e disgiunte che sono isotope delimitano un anello senza punti marcati.
3. Per un'isotopia $a_s$ di curve, o di archi con estremi fissi, esiste un'isotopia $f_s$ della superficie con $f_0 = \mathrm{id}$ e $f_s(a_0) = a_s$.
:::

I primi due fatti sono dovuti a Baer [@baer1928], ed Epstein li ha dimostrati senza ipotesi di regolarità [@epstein1966; @farbmargalit2012].

## Il numero di intersezioni

Due curve sono *trasversali* se si incontrano in un numero finito di punti e in ognuno si attraversano. Una piccola isotopia rende due curve qualsiasi trasversali.

::: definition def:mcgs-intersection (Numero di intersezione geometrico)
Il **numero di intersezione geometrico** $i(a, b)$ di due curve è il numero minimo di intersezioni di curve trasversali $a'$ e $b'$ isotope a $a$ e $b$.
:::

Per la parte 3 del teorema basta muovere $a$. Una copia parallela di $a$ mostra che $i(a, a) = 0$. Un *bigono* di $a$ e $b$ è un disco chiuso in $S$ senza punti marcati, delimitato da un arco di $a$ e un arco di $b$ che si incontrano solo nei loro estremi (@fig:mcgs-bigon). Chiamiamo $a$ e $b$ *strette* se sono trasversali e non hanno bigoni.

::: figure fig:mcgs-bigon {fig=g17-mcgs-bigon width=0.95}
(a) Le curve $a$ e $b$ si incontrano in quattro punti, e il disco in ombra è un bigono. (b) Qui $a$ è spinta attraverso il bigono, e restano due intersezioni. (c) Il disco tra i due archi contiene un punto marcato, quindi non è un bigono.
:::

::: theorem thm:mcgs-bigon (Criterio del bigono) {lean="none: not in Mathlib"}
Curve trasversali $a$ e $b$ hanno $i(a, b)$ intersezioni se e solo se sono strette. In questo caso ogni curva chiusa omotopa ad $a$ in $S'$, anche se incontra se stessa, incontra $b$ almeno $i(a, b)$ volte.
:::

La dimostrazione di questo **criterio del bigono** usa il rivestimento universale di $S'$, che è un piano se $S'$ non è una sfera. Una curva non banale ha ordine infinito in $\pi_1(S')$. Quindi i suoi sollevamenti sono rette disgiunte, e ognuna divide il piano in due parti.

::: proof
*Traccia.* Un bigono può essere rimosso. Per il viceversa dimostriamo che i sollevamenti di curve strette si incontrano al più una volta, e contiamo in un anello.

*Se c'è un bigono*, scegli uno, $D$, che non contiene altri più piccoli. Un arco di $a$ o $b$ nell'interno di $D$ taglierebbe via un bigono più piccolo. Quindi possiamo spingere il lato di $D$ su $a$ attraverso $D$. Questo rimuove due intersezioni e non ne crea di nuove.

*Se $a$ o $b$ è banale, diciamo $a$, e sono strette*, le curve sono disgiunte. Altrimenti archi di $b$ tagliano il disco di $a$ in pezzi, e almeno due pezzi sono delimitati da un arco di ognuna delle due curve. Uno di questi non ha punti marcati, quindi è un bigono.

*I sollevamenti di curve non banali strette si incontrano al più una volta.* Supponi che un sollevamento di $a$ e un sollevamento di $b$ si incontrino due volte. Allora esiste un disco $D$ nel piano delimitato da un arco $\alpha$ di un sollevamento di $a$ e da un arco $\beta$ di un sollevamento di $b$. Scegli $D$ con il minor numero possibile di intersezioni di sollevamenti al suo interno. Come prima, nessun sollevamento incontra il suo interno o attraversa un lato tra gli angoli. Dimostriamo che l'applicazione di rivestimento $p$ è iniettiva su $D$. Allora $p(D)$ è un bigono, una contraddizione.

Sia $g \neq 1$ una trasformazione di rivestimento. Gli interni di $D$ e $gD$ sono pezzi del piano tagliati lungo tutti i sollevamenti, quindi sono uguali o disgiunti. Se sono uguali, $g$ ha un punto fisso in $D$ per il @thm:fgrp-brouwer, ma non ne ha nessuno. Quindi sono disgiunti. Ora siano $x$ e $gx$ in $\alpha$. Allora $g$ conserva la retta che contiene $\alpha$ e ne muove tutti i punti nella stessa direzione. Quindi un angolo di $D$ o $gD$ sta dentro $g\alpha$ o $\alpha$, oppure $g$ manda un angolo di $D$ nell'altro. Il primo caso è impossibile, perché lì nessun sollevamento attraversa il lato. Anche il secondo è impossibile: se diamo una direzione ad $a$ e $b$, le intersezioni nei due angoli hanno segni opposti, e $g$ conserva i segni. Lo stesso vale per $\beta$. Se $x \in \alpha$ e $gx \in \beta$, tutti e due sono angoli, e questo è già escluso. Quindi $p$ è iniettiva su $D$.

*Conteggio.* Sia $A_a \to S'$ il rivestimento corrispondente al sottogruppo di $\pi_1(S')$ generato da $a$. È un anello aperto, e $a$ si solleva alla sua circonferenza centrale $\hat a$. Nel piano la controimmagine di $\hat a$ è una retta $\tilde a$. Una componente $\hat b$ della controimmagine di $b$ si solleva a una retta che incontra $\tilde a$ al più una volta. Se $\hat b$ è chiusa, una traslazione conserva questa retta e $\tilde a$, quindi un'intersezione ne darebbe infinite, e non ce n'è nessuna. Se $\hat b$ è una retta che incontra $\hat a$, la incontra una volta sola, quindi unisce le estremità di $A_a$. Le intersezioni di $a$ e $b$ corrispondono a quelle su $\hat a$. Quindi $|a \cap b|$ componenti uniscono le due estremità. Se $a'$ è omotopa ad $a$, l'omotopia si solleva, e $a'$ ha un sollevamento chiuso omotopo a $\hat a$. Incontra ognuna di queste componenti. Quindi $|a' \cap b| \geq |a \cap b|$.
:::

::: lemma lem:mcgs-tight-family (Famiglie strette) {lean="none: not in Mathlib"}
Un numero finito di curve si può muovere con isotopie in modo che ogni coppia sia stretta. Se all'inizio alcune curve sono già strette a due a due, non serve muoverle.
:::

::: proof
Rendi le curve trasversali, senza punti comuni a tre di loro. Se ci sono bigoni, sia $D$ uno che non ne contiene altri. Una terza curva attraversa $D$ in archi da un lato all'altro, poiché altri archi taglierebbero via bigoni più piccoli. Spingi un lato di $D$ che può muoversi attraverso $D$. Allora le due curve di $D$ perdono due intersezioni, e i numeri di intersezioni con le altre curve non cambiano. Quindi il processo termina.
:::

Sia $X$ un pezzo di $S$ tagliato lungo una curva non banale $c$. Due curve che sono strette in $X$ sono strette anche in $S$, poiché un bigono non contiene la curva non banale $c$.

## Curve sul toro

Sia $\mathbb{T} = \mathbb{R}^2/\mathbb{Z}^2$. Scriviamo i punti come colonne $\binom uv$ e disegniamo $u$ verso l'alto e $v$ verso destra. Sia $a$ la curva orientata che va verso l'alto, e $b$ quella che va verso destra. In $H_1(\mathbb{T}) = \mathbb{Z}^2$ abbiamo $a = \binom10$ e $b = \binom01$. Per $\gcd(p, q) = 1$ una retta con direzione $\binom pq$ dà una curva in $\mathbb{T}$ di *pendenza* $\frac pq$: sale di $p$ mentre va verso destra di $q$. Quindi $a$ ha pendenza $\frac10$ e $b$ ha pendenza $\frac01$.

Il *numero di intersezione algebrico* $x \cdot y$ di due curve trasversali orientate conta ogni intersezione con $+1$ se $y$ attraversa $x$ da destra a sinistra, e con $-1$ altrimenti. Dipende solo dalle classi di omologia, ed è bilineare con $y \cdot x = -x \cdot y$. Quindi $b \cdot a = 1$ e
$$ \binom pq \cdot \binom rs = qr - ps . $$ {#eq:mcgs-algebraic}
Gli angoli di un bigono hanno segni opposti. Quindi curve trasversali le cui intersezioni hanno tutte lo stesso segno sono strette.

::: proposition prop:mcgs-torus-curves (Curve sul toro) {lean="none: not in Mathlib"}
Sia $S$ il toro $\mathbb{T}$, senza punti marcati o con il punto marcato $0$. Ogni curva non banale è isotopa a una curva di pendenza $\frac pq$ per un'unica coppia $\pm\binom pq$ con $\gcd(p, q) = 1$. Per le pendenze $\frac pq$ e $\frac rs$ abbiamo $i = |ps - qr|$.
:::

::: proof
*Senza punti marcati.* Sia $c$ non banale. Se $c$ separasse $\mathbb{T}$, un pezzo avrebbe genere $0$ e una sola circonferenza di bordo, quindi sarebbe un disco. Quindi qualche curva incontra $c$ una volta, e la classe $\binom pq$ di $c$ ha $\gcd(p, q) = 1$. Sia $c'$ la curva di pendenza $\frac pq$, stretta con $c$. Supponi che si incontrino. Poiché $c \cdot c' = 0$, due intersezioni consecutive lungo $c$ hanno segni opposti. L'arco di $c$ tra loro lascia $c'$ e torna dallo stesso lato. Ma $\mathbb{T}$ tagliato lungo $c'$ è un anello, e lì un arco così taglia via un disco. Questo è un bigono, una contraddizione. Quindi $c$ sta in questo anello e non è banale, e $c$ e $c'$ sono isotope.

*Con il punto marcato.* Una curva non banale $c$ non è banale nemmeno in $\mathbb{T}$. Sia $f_t$ un'isotopia di $\mathbb{T}$ che porta $c$ in una curva retta. Allora $f_t(x) - f_t(0)$ definisce un'isotopia che fissa $0$, e porta $c$ in una curva retta parallela. Due curve rette parallele che evitano $0$ sono isotope dalla parte dove non sta $0$.

*Intersezioni.* Tutte le intersezioni di due curve rette hanno lo stesso segno. Quindi queste curve sono strette, e il loro numero di intersezioni è il valore assoluto dell'@eq:mcgs-algebraic.
:::

::: example ex:mcgs-slopes (Tre pendenze)
Le pendenze $\frac10$ e $\frac21$ danno $i = 1$. Per $\frac10$ e $\frac35$ otteniamo $5$, e per $\frac21$ e $\frac35$ otteniamo $|2 \cdot 5 - 1 \cdot 3| = 7$ (@fig:mcgs-torus).
:::

::: figure fig:mcgs-torus {fig=g17-mcgs-torus width=0.9}
Il toro come quadrato con lati opposti incollati. (a) Le curve $a$ e $b$. (b) Le curve di pendenza $\frac21$ e $\frac35$ con le loro $7$ intersezioni, tutte con lo stesso segno.
:::

::: check chk:mcgs-curves
1. Quante intersezioni ha almeno una curva di pendenza $\frac{3}{2}$ con $a$, e con $b$?
2. Quali curve sulla sfera con tre punti marcati sono essenziali?
:::
