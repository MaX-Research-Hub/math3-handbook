---
title: Soluzioni
source: content/D1-discrete-mathematics/11-trees/solutions.md
source_hash: "4cf0ead1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tree-forests
1. Per la @prop:tree-forest-edges una foresta con $n$ vertici e $c$ componenti ha $n - c$ archi. Quindi $c = 50 - 42 = 8$ alberi.
2. No. Il grafo ha $m = 5 = n - 1$ archi, ma $\{1, 2, 3\}$ è un triangolo e $\{4, 5, 6\}$ è una seconda componente. Quindi tutti e sei gli enunciati sono falsi, come devono essere, dato che sono equivalenti. Non c'è un cammino da 1 a 4 e ce ne sono due da 1 a 2. Gli enunciati 3 e 4 sono falsi benché $m = n - 1$, e gli archi del triangolo non sono ponti.
3. Scegli un vertice $r$ e metti $v$ nel lato che corrisponde alla parità di $d(r, v)$. Se due vertici adiacenti $u$ e $v$ avessero distanze della stessa parità, i cammini da $r$ a $u$ e a $v$ con l'arco $uv$ conterrebbero un ciclo di lunghezza dispari. Un albero non ha cicli, quindi ogni arco unisce i due lati.
:::

::: answer chk:tree-leaves
1. Per la formula delle foglie il numero di foglie è $2 + 3 \cdot (3 - 2) + 2 \cdot (4 - 2) = 9$. L'albero ha $3 + 2 + 9 = 14$ vertici. Verifica: i gradi hanno somma $9 + 8 + 9 = 26 = 2 \cdot 13$.
2. Al più $n - 1$, poiché un albero con $n \ge 3$ vertici ha un vertice che non è una foglia: se tutti gli $n$ vertici fossero foglie, gli archi formerebbero un accoppiamento, che non è connesso. Un albero con $n - 1$ foglie ha un vertice adiacente a tutti gli altri, quindi è la stella $K_{1,n-1}$.
3. Il centro ha grado $n - 1 \ge 2$, e gli altri $n - 1$ vertici hanno grado 1.
:::

::: answer chk:tree-spanning
1. $K_{1,n}$ è un albero, quindi ne ha 1. Per due triangoli con un vertice in comune, un albero ricoprente toglie esattamente un arco da ciascun triangolo, quindi ci sono $3 \cdot 3 = 9$.
2. Un albero ricoprente ha 9 archi, quindi $14 - 9 = 5$ archi vanno tolti.
3. Scrivi i vertici di $Q_3$ come parole di tre bit, con $s = 000$. Con i vicini in ordine crescente, l'albero della visita in ampiezza ha gli archi $\{000, 001\}$, $\{000, 010\}$, $\{000, 100\}$, $\{001, 011\}$, $\{001, 101\}$, $\{010, 110\}$ e $\{011, 111\}$. L'arco $e$ tra $010$ e $011$ non vi appartiene. Chiude il ciclo $(010, 000, 001, 011, 010)$, e $f$ può essere uno qualsiasi dei tre archi dell'albero in questo ciclo.
:::

::: answer chk:tree-mst
1. Gli archi più leggeri nei singoli vertici sono $ad$ in $a$ e in $d$, $ab$ in $b$, $cf$ in $c$ e in $f$, ed $eg$ in $e$ e in $g$. Ciascuno è il solo arco più leggero del proprio taglio, quindi appartiene a ogni albero ricoprente di peso minimo. Infatti tutti e sei gli archi dell'albero dell'algoritmo di Kruskal appartengono a ogni albero ricoprente di peso minimo, per la parte 3.
2. Da $g$: $eg$ (1), $de$ (4), $ad$ (3), $ab$ (5), $ac$ (7), $cf$ (2). Il totale è di nuovo 22.
3. Se tutti i pesi sono distinti, ogni taglio ha un solo arco più leggero. Siano $T$ e $T'$ alberi ricoprenti di peso minimo con $T \ne T'$, e sia $e = uv$ un arco di $T$ non in $T'$. Se si toglie $e$, si spezza $T$ in due pezzi; sia $S$ il pezzo di $u$. La dimostrazione del @thm:cut-property mostra che il solo arco più leggero del taglio di $S$ appartiene a ogni albero ricoprente di peso minimo. Se questo arco non fosse $e$, sarebbe più leggero di $e$, e $T - e$ più questo arco sarebbe un albero ricoprente più leggero. Quindi è $e$, ed $e \in T'$, una contraddizione.
:::

::: answer chk:tree-rooted
1. I vertici $011$, $101$ e $110$, le parole con due lettere 1. L'altezza è 3, per il vertice $111$.
2. La radice ha due figli; oppure la radice ha un figlio, a sinistra o a destra, e questo figlio ha un figlio, a sinistra o a destra. Questo dà $1 + 4 = 5$ alberi.
3. Per la @prop:tree-binary-height l'altezza $h$ soddisfa $2^{h+1} - 1 \ge 100$, quindi $h \ge 6$. L'altezza 6 è possibile: riempi i livelli $0, \dots, 5$ con 63 vertici, e poni altri 37 vertici in profondità 6.
:::

::: answer chk:tree-pruefer
1. Il cammino dà $(2, 3, 4)$: le foglie 1, 2, 3 compaiono in questo ordine. La stella con centro 5 dà $(5, 5, 5)$.
2. Il codice $(5, 5, 5, 5)$ appartiene alla stella con centro 5. Il codice $(2, 3, 4, 5)$ appartiene al cammino $(1, 2, 3, 4, 5, 6)$.
3. Per la @prop:tree-code-degree il vertice 1 è una foglia esattamente quando non compare nel codice. Ci sono $(n-1)^{n-2}$ parole di questo tipo.
:::

::: answer chk:tree-matrix-tree
1. $L = \begin{bmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{bmatrix}$, e $L_2$ è la matrice identità di ordine 2, con determinante $1$.
2. Per il centro, $L_v$ è la matrice identità di ordine 3. Per una foglia, $L_v$ ha le righe $(3, -1, -1)$, $(-1, 1, 0)$, $(-1, 0, 1)$, e $\det L_v = 3 - 1 - 1 = 1$. Entrambi sono coerenti con $\tau = 1$.
3. Il grafo ha 9 alberi ricoprenti, quindi $\det L_v = 9$ per ogni $v$.
:::

## Esercizi

::: solution exr:tree-check-examples
1. Un albero: 7 vertici, 6 archi, ed è connesso attraverso 1.
2. Nessuno dei due: $\{1, 2, 3\}$ è un triangolo.
3. Un albero: è il cammino $(4, 3, 2, 1, 8, 7, 6, 5)$.
4. Una foresta con $9 - 6 = 3$ componenti: $\{1, 2\}$, $\{3, 4, 5\}$ e $\{6, 7, 8, 9\}$.
:::

::: solution exr:tree-forest-count
1. $40 - 33 = 7$ componenti, per la @prop:tree-forest-edges.
2. Ogni componente è un albero con almeno 2 vertici, quindi ha almeno 2 foglie per la @prop:tree-two-leaves. Una foglia di una componente è una foglia della foresta, quindi ci sono almeno $2c$ foglie.
3. Un grafo connesso con 12 vertici e 11 archi è un albero per il @thm:tree-characterizations, e un albero non ha cicli.
:::

::: solution exr:tree-mst-change
1. Kruskal prende $eg$ (1), $cf$ (2), $ad$ (3), $de$ (4) e $ab$ (5), scarta $bd$ (6), e prende $cd$ (8), che unisce $\{c, f\}$ al resto. Gli archi $be$, $df$, $fg$ e $ac$ chiudono cicli. L'albero ha peso $1 + 2 + 3 + 4 + 5 + 8 = 23$.
2. Il taglio di $S = \{c, f\}$ ha gli archi $ac$, $cd$ (8), $df$ (10) e $fg$ (11). Se $w(ac) < 8$, allora $ac$ è il solo arco più leggero del taglio, e appartiene a ogni albero ricoprente di peso minimo. Se $w(ac) > 8$, allora $ac$ è l'arco più pesante del ciclo $(a, c, d)$, e non appartiene a nessun albero ricoprente di peso minimo per l'@exr:tree-cycle-property. Per $w(ac) = 8$ ci sono due alberi ricoprenti di peso minimo, uno con $ac$ e uno con $cd$.
:::

::: solution exr:tree-pruefer-hand
1. Le foglie 2 e 3 compaiono per prime e scrivono 1, 1. Poi 1 è una foglia e scrive 4, e poi 5 scrive 4. Il codice è $(1, 1, 4, 4)$, e resta l'arco $46$.
2. Gli archi sono $31$, $41$, $12$, $52$ e $26$.
3. In entrambi gli alberi due vertici hanno grado 3 e compaiono due volte nel codice, e le foglie non compaiono.
:::

::: solution exr:tree-degree-k
1. Sia $v$ un vertice di grado $k$. Togliere $v$ lascia $k$ componenti, una per ogni vicino, poiché due vicini nella stessa componente chiuderebbero un ciclo con $v$. Una componente con un solo vertice è una foglia di $T$. Una componente con almeno 2 vertici è un albero con almeno 2 foglie, e al più una di esse, il vicino di $v$, aumenta il proprio grado in $T$. Quindi ogni componente contiene una foglia di $T$.
2. La stella $K_{1,k}$ ha esattamente $k$ foglie, e così ogni albero formato da $k$ cammini che partono da un vertice.
3. Per la formula delle foglie, il numero di foglie è $2 + \sum (\deg v - 2)$ sui vertici di grado almeno 3. Il vertice di grado $\Delta$ contribuisce con $\Delta - 2$, e ciascuno degli altri $n_3 - 1$ vertici di questo tipo contribuisce con almeno 1. Quindi ci sono almeno $2 + (\Delta - 2) + (n_3 - 1) = \Delta + n_3 - 1$ foglie.
:::

::: solution exr:tree-cycles-count
1. Una foresta ricoprente $F$ ha $n - c$ archi: un albero ricoprente in ogni componente. Ciascuno degli altri $m - n + c$ archi $e = uv$ ha $u$ e $v$ in una stessa componente, ed $e$ insieme al cammino da $u$ a $v$ in $F$ forma un ciclo $C_e$. Il ciclo $C_e$ contiene $e$ e nessun altro arco esterno a $F$, quindi i cicli $C_e$ sono distinti.
2. Per $K_4$, $m - n + c = 6 - 4 + 1 = 3$. Ma $K_4$ ha 4 triangoli e 3 cicli di lunghezza 4.
3. Usa l'induzione sul numero di cicli. Senza cicli, $G$ è una foresta e $m = n - c$. Altrimenti prendi un arco $e$ di un ciclo $C$. Togliere $e$ non cambia il numero di componenti, e distrugge $C$ e nessun altro ciclo, poiché nessun altro ciclo contiene $e$. Quindi entrambi i membri diminuiscono di 1.
:::

::: solution exr:tree-centre
1. Sia $v$ un vertice di $T'$. Un vertice $u$ alla distanza massima da $v$ è una foglia: altrimenti $u$ ha un vicino che non si trova sul cammino da $v$ e questo vicino è più lontano. Il cammino in $T$ tra due vertici di $T'$ non contiene foglie, quindi le distanze in $T'$ sono quelle di $T$. Il vicino della foglia più lontana appartiene a $T'$, poiché $T$ ha almeno 3 vertici. Quindi l'eccentricità di $v$ in $T'$ è la sua eccentricità in $T$ meno 1. Una foglia $\ell$ di $T$ con vicino $x$ ha eccentricità una in più di $x$, poiché ogni cammino da $\ell$ passa per $x$, quindi nessuna foglia è nel centro di $T$. Quindi i centri coincidono.
2. Togli le foglie più volte. Ogni passo mantiene il centro e l'albero diventa più piccolo, finché resta un vertice o un arco. Il centro è formato da tutti i suoi vertici.
3. Il triangolo $K_3 = C_3$. Tutti e tre i vertici hanno eccentricità 1, quindi il centro ha tre vertici. Nessun altro ciclo funziona: tutti i vertici di $C_n$ hanno la stessa eccentricità, quindi il centro di $C_n$ ha $n$ vertici.
:::

::: solution exr:tree-dyck
1. Il cammino verso sinistra di tre vertici dà $UUUDDD$, e la radice con un figlio sinistro che ha un figlio destro dà $UUDUDD$. La radice con due figli dà $UUDDUD$. La radice con un figlio destro che ha un figlio sinistro dà $UDUUDD$, e il cammino verso destra dà $UDUDUD$. Queste sono le cinque parole di lunghezza 6.
2. L'albero vuoto dà la parola vuota. Se $L$ ha $k$ vertici e $R$ ne ha $n - 1 - k$, allora per induzione $U \, w(L) \, D \, w(R)$ ha $1 + k + (n - 1 - k) = n$ lettere di ciascun tipo. Un prefisso interno a $U \, w(L)$ ha una $U$ in più rispetto a un prefisso di $w(L)$. Un prefisso che si estende in $w(R)$ è $U \, w(L) \, D$, con tante $U$ quante $D$, seguito da un prefisso di $w(R)$. In entrambi i casi ci sono almeno tante $U$ quante $D$.
3. Sia $x$ una parola non vuota con le due proprietà, e sia $2j$ la prima lunghezza in cui un prefisso di $x$ ha tante $D$ quante $U$. Allora $x = U a D b$, dove $a$ ha lunghezza $2j - 2$. La parola $a$ ha le due proprietà, poiché un prefisso di $a$ con più $D$ che $U$ darebbe un prefisso equilibrato di $x$ più corto, e così anche $b$. Ogni albero $T$ con $w(T) = x$ deve avere $w(L) = a$ e $w(R) = b$, poiché $U \, w(L) \, D$ è il più breve prefisso equilibrato di $w(T)$. Per induzione esiste esattamente un albero per $a$ e uno per $b$, quindi esiste esattamente un albero per $x$.
:::

::: solution exr:tree-degree-sequence
1. Per la @prop:tree-code-degree gli alberi con $\deg i = d_i$ corrispondono alle parole di lunghezza $n - 2$ in cui ogni $i$ compare $d_i - 1$ volte. Il numero di queste parole è il coefficiente multinomiale della formula.
2. $n = 6$ e $(d_i) = (3, 3, 1, 1, 1, 1)$, quindi $4! / (2! \, 2!) = 6$.
3. Il vertice 1 compare $k - 1$ volte nel codice. Scegli le sue posizioni, $\binom{n-2}{k-1}$ modi, e riempi le altre $n - 1 - k$ posizioni con gli altri $n - 1$ vertici. Questo dà $\binom{n-2}{k-1} (n-1)^{n-1-k}$.
:::

::: solution exr:tree-k2n
1. Un albero ricoprente ha $n + 1$ archi, e ogni arco ha un estremo dal lato dei $n$ vertici. Ciascuno dei $n$ vertici ha grado almeno 1, poiché l'albero è connesso, e i loro gradi hanno somma $n + 1$. Quindi esattamente uno ha grado 2.
2. Scegli il vertice $x$ di grado 2, $n$ modi; è adiacente ad $a$ e a $b$. Ciascuno degli altri $n - 1$ vertici è adiacente ad $a$ oppure a $b$, $2^{n-1}$ modi. Ogni scelta dà un grafo connesso con $n + 2$ vertici e $n + 1$ archi, che è un albero. Quindi $\tau(K_{2,n}) = n \, 2^{n-1}$.
:::

::: solution exr:tree-union-height
1. Nel giro $j = 1, \dots, k$, unisci gli alberi a coppie: l'albero di $0, \dots, 2^{j-1} - 1$ con l'albero di $2^{j-1}, \dots, 2^j - 1$, e così via. Ogni giro unisce alberi di pari dimensione e altezza, quindi l'altezza cresce di 1. Dopo $2^{k-1} + \dots + 2 + 1 = 2^k - 1$ unioni c'è un solo albero di altezza $k$.
2. Un albero di altezza $h$ ha almeno $2^h$ elementi, e ce ne sono solo $2^k$, quindi $h \le k$.
3. Un `Find` su $x$ rende ogni vertice sul cammino da $x$ un figlio della radice. Dopo un `Find` su ogni elemento, ogni elemento che non è la radice è un figlio della radice.
:::

::: solution exr:tree-kruskal-prim-compute
1. I totali coincidono a meno di errori di arrotondamento di circa $10^{-15}$, poiché le somme sono fatte in ordini diversi.
2. In un'esecuzione le medie sono state $1.223$, $1.219$, $1.211$ e $1.208$ per $n = 50, 100, 200, 400$. Frieze ha dimostrato che il totale atteso tende a $\zeta(3) = 1 + 1/2^3 + 1/3^3 + \dots \approx 1.202$ [@frieze1985].
3. Pesi reali casuali sono distinti con probabilità 1, e allora l'albero ricoprente di peso minimo è unico, quindi entrambe le funzioni danno gli stessi archi. Con pesi uguali le due funzioni possono dare alberi diversi con lo stesso totale.
:::

::: solution exr:tree-cycle-property
1. Sia $e = uv$ l'arco più pesante di un ciclo $C$, e supponi che un albero ricoprente di peso minimo $T$ contenga $e$. Se si toglie $e$, si spezza $T$ in due pezzi; sia $S$ il pezzo di $u$. Il cammino $C - e$ va da $u$ a $v$, quindi ha un arco $f$ nel taglio di $S$, con $w(f) < w(e)$. Allora $T - e + f$ è un albero ricoprente più leggero di $T$, una contraddizione.
2. Sia $T$ l'albero ricoprente di peso minimo. Mostriamo che l'algoritmo non cancella mai un arco $e$ di $T$. Supponi che lo faccia, e sia $H$ il grafo in quel momento; per induzione $T \subseteq H$. Se si toglie $e$, si spezza $T$ in due pezzi, e $H - e$ è connesso, quindi ha un arco $f$ tra i due pezzi. Se $w(f) < w(e)$, allora $T - e + f$ è più leggero di $T$. Se $w(f) > w(e)$, allora $f$ è stato mantenuto prima perché era un ponte, ed è ancora un ponte di $H$. Ma $f$ e il cammino di $T$ tra i suoi estremi formano un ciclo in $H$. Entrambi i casi sono impossibili. Alla fine ogni arco rimanente è un ponte, quindi il risultato è un albero, e contiene $T$, quindi è $T$.
3. Sia $T$ un albero ricoprente di peso minimo ed $e$ un arco fuori da $T$. Se un qualche arco $f$ del ciclo di $T + e$ fosse più pesante di $e$, allora $T + e - f$ sarebbe più leggero di $T$. Quindi $e$ è l'arco più pesante di questo ciclo, e per la parte 1 non appartiene a nessun albero ricoprente di peso minimo. Quindi ogni albero ricoprente di peso minimo è contenuto in $T$, e coincide con $T$, poiché tutti gli alberi ricoprenti hanno $n - 1$ archi.
:::

::: solution exr:tree-bottleneck
1. Sia $P$ il cammino in $T$ ed $e$ il suo arco più pesante, e supponi che un cammino $P'$ da $u$ a $v$ in $G$ abbia $\max P' < w(e)$. Se si toglie $e$, si spezza $T$ in un pezzo con $u$ e uno con $v$, quindi $P'$ ha un arco $f$ tra i due pezzi, con $w(f) < w(e)$. Allora $T - e + f$ è più leggero di $T$, una contraddizione.
2. Sia $T$ un albero ricoprente di peso minimo con arco più pesante $e$, e sia $B$ un albero ricoprente. Se si toglie $e$, si spezza $T$ in due pezzi, e $B$ ha un arco $f$ tra i due pezzi. Se $w(f) < w(e)$, allora $T - e + f$ sarebbe più leggero di $T$. Quindi l'arco più pesante di $B$ pesa almeno $w(e)$, e $T$ è un albero ricoprente a collo di bottiglia minimo. Come esempio, prendi il triangolo con pesi $w(ab) = 1$ e $w(bc) = w(ca) = 2$. L'albero $\{bc, ca\}$ ha collo di bottiglia 2, lo stesso di ogni albero ricoprente di peso minimo, ma peso 4 invece di 3.
:::

::: solution exr:tree-rooted-labelled
1. Ciascuno degli $n^{n-2}$ alberi ha $n$ scelte per la radice, quindi ci sono $n \cdot n^{n-2} = n^{n-1}$ alberi con radice.
2. L'applicazione inversa cancella il vertice 0 e rende i suoi vicini le radici. Quindi le foreste con radice su $\{1, \dots, n\}$ corrispondono agli alberi su $\{0, \dots, n\}$, e ce ne sono $(n+1)^{n-1}$ per il @thm:cayley-formula.
3. Una foresta con $k$ componenti dà un albero in cui 0 ha grado $k$. La parte 3 dell'@exr:tree-degree-sequence con $n + 1$ vertici dà $\binom{n-1}{k-1} n^{n-k}$.
:::

::: solution exr:tree-pruefer-compute
1. Si riottengono sempre le parole di partenza, come afferma la dimostrazione del @thm:cayley-formula.
2. In un'esecuzione con 2000 alberi le medie sono state $4.31$, $37.47$ e $368.24$ per $n = 10, 100, 1000$.
3. Un vertice $v$ è una foglia esattamente quando è assente dal codice. Ciascuna posizione di una parola casuale è diversa da $v$ con probabilità $1 - 1/n$, indipendentemente, quindi $v$ è una foglia con probabilità $(1 - 1/n)^{n-2}$. Per linearità il numero atteso di foglie è $n (1 - 1/n)^{n-2}$: $4.30$, $37.35$ e $368.43$. Poiché $(1 - 1/n)^{n} \to 1/e$, circa $n/e$ dei vertici sono foglie, il che dà $3.68$, $36.79$ e $367.88$.
:::

::: solution exr:tree-kirchhoff-cayley
1. In $K_n$ ogni vertice ha grado $n - 1$ e ogni coppia di vertici è adiacente. Togliendo una riga e la stessa colonna, la matrice di ordine $n - 1$ ha $n - 1$ sulla diagonale e $-1$ altrove, che è $n I - J$.
2. La matrice $J$ di ordine $n - 1$ ha rango 1. Ha autovalore $n - 1$ sul vettore di tutti uni, e autovalore 0 sugli $n - 2$ vettori indipendenti con somma 0. Quindi $n I - J$ ha autovalore 1 una volta e autovalore $n$ con molteplicità $n - 2$, e il suo determinante è il prodotto $n^{n-2}$.
3. Cancella l'arco $12$ e usa la riga e la colonna del vertice $n$. La matrice è $M = n I - J - x x^{\mathsf T}$ con $x = e_1 - e_2$. Il vettore $x$ ha somma 0, quindi $M x = (n - 2) x$. Il vettore di tutti uni $\mathbf 1$ è ortogonale a $x$, quindi $M \mathbf 1 = \mathbf 1$. Sui vettori ortogonali a entrambi, $M$ agisce come $n I$. Quindi $\det M = (n - 2) \cdot 1 \cdot n^{n-3}$. Per $n = 4$ questo dà $8$, come nell'@ex:tree-count-small.
:::
