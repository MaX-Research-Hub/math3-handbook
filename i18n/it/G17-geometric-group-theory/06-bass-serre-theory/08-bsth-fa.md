---
title: "Gruppi che fissano un vertice di ogni albero"
source: content/G17-geometric-group-theory/06-bass-serre-theory/08-bsth-fa.md
source_hash: "0864110d"
translator: agent
reviewed_by: ""
---

Alcuni gruppi infiniti fissano un vertice di ogni albero, come fanno i gruppi finiti. Questi gruppi non possono spezzarsi.

::: definition def:bsth-fa (Proprietà FA)
Un gruppo $G$ ha la **proprietà FA** se ogni azione di $G$ senza inversioni su un albero ha un vertice fissato da $G$.
:::

::: theorem thm:bsth-fa (Che cosa significa la proprietà FA) {lean="none: Mathlib has no actions on trees"}
Un gruppo numerabile $G$ ha la proprietà FA esattamente quando valgono le tre condizioni seguenti.

1. $G$ è finitamente generato.
2. Non esiste un omomorfismo suriettivo da $G$ a $\mathbb{Z}$.
3. $G$ non è un amalgama $A *_C B$ con $C \neq A$ e $C \neq B$.

Se $G$ non è numerabile, allora la condizione 1 cambia: $G$ non è l'unione di una successione strettamente crescente di sottogruppi [@serre1980].
:::

::: proof
*La proprietà FA dà le condizioni.* Con un'applicazione suriettiva su $\mathbb{Z}$ il gruppo $G$ agisce sulla retta con traslazioni, senza un vertice fisso. Se $G = A *_C B$ fissa un vertice del suo albero, allora $G$ è un coniugato di $A$ oppure di $B$. Quindi, per esempio, $G = A$ e $C = A \cap B = B$.

Supponi che $G$ non sia finitamente generato. Poiché $G$ è numerabile, è l'unione di gruppi $G_0 \subsetneq G_1 \subsetneq G_2 \subsetneq \cdots$. I vertici di $T$ siano le classi laterali $gG_n$ per ogni $n \geq 0$, con un lato da $gG_n$ a $gG_{n+1}$. Se $g^{-1}h \in G_k$, allora $gG_k = hG_k$, quindi $T$ è connesso. Da ogni vertice parte esattamente un lato. Quindi un cammino chiuso di lunghezza positiva arriva a un vertice con $n$ minimo e lo lascia per lo stesso lato. I suoi lati non sono distinti e $T$ è un albero. Se $G$ fissasse il vertice $gG_n$, allora $G = G_n$, il che è falso.

*Le condizioni danno la proprietà FA.* Supponi che $G$ agisca senza inversioni su $T$. Per il @thm:bsth-structure, $G$ è il gruppo fondamentale di un grafo di gruppi su $Y = G \backslash T$. Se mandiamo tutti i gruppi dei vertici in $1$, otteniamo il gruppo libero sui lati esterni a un albero massimale. Per la condizione 2 non esistono questi lati. Quindi gli stabilizzatori dei vertici di $T_0$ generano $G$, e ne basta un numero finito. Sia $T_1 \subseteq T_0$ un sottoalbero finito che contiene i loro vertici. Se $g$ fissa un vertice di $T_1$, allora $T_1$ e $gT_1$ si incontrano. Quindi l'unione di tutti i $gT_1$ è un sottoalbero che $G$ conserva, con un numero finito di orbite di lati.

Fra tutti questi sottoalberi scegli $T'$ con il minor numero di orbite di lati. Se non ha lati, allora $T'$ è un solo vertice e $G$ lo fissa. Altrimenti scegli un lato $e$ di $T'$ e contrai tutti i lati esterni all'orbita $Ge$. Per la condizione 2 il nuovo grafo quoziente non è un laccio, quindi $G = A *_C B$, dove $A$ e $B$ sono gli stabilizzatori degli estremi di $e$ nel nuovo albero. Per la condizione 3, $G = B$ oppure $G = A$. Quindi $G$ conserva una delle componenti che abbiamo contratto. È un sottoalbero con meno orbite di lati, il che contraddice la scelta di $T'$.
:::

Per esempio, un gruppo finitamente generato in cui ogni elemento ha ordine finito ha la proprietà FA. Infatti in un amalgama come nella condizione 3 un prodotto $ab$ con $a \in A \setminus C$ e $b \in B \setminus C$ ha ordine infinito. Nel Capitolo 3 c'è un gruppo infinito di questo tipo. Per il @thm:bsth-stallings un gruppo numerabile con la proprietà FA ha al più un'estremità.

## Un elemento e più elementi

Per dimostrare la proprietà FA di un gruppo, studiamo i vertici fissi dei suoi generatori. Se un gruppo fissa due vertici, allora fissa il cammino ridotto tra loro. Quindi i vertici fissi formano un sottoalbero, se esistono.

::: lemma lem:bsth-axis (L'asse) {lean="none: Mathlib has no actions on trees"}
Sia $g$ un elemento che agisce su un albero $T$ senza inversioni e senza un vertice fisso. Allora esiste esattamente una retta in $T$ che $g$ conserva, l'*asse* di $g$, e $g$ sposta i suoi punti con una traslazione di lunghezza $\ell \geq 1$.
:::

::: proof
Scegli un vertice $v$ per cui $\ell = d(v, gv)$ è il più piccolo possibile. I cammini $[v, gv]$ e $[gv, g^2v]$ formano insieme un cammino ridotto. Dimostriamolo. Sia $x$ il vertice prima di $gv$ sul primo cammino, e $x'$ il vertice dopo $v$. Il secondo cammino inizia con il lato da $gv$ a $gx'$. Se il cammino torna indietro in $gv$, allora $gx' = x$. Per $\ell = 1$ questo significa che $g$ inverte un lato. Per $\ell \geq 2$ significa che $d(x', gx') = d(x', x) = \ell - 2$, il che contraddice la scelta di $v$. Quindi i cammini $g^k[v, gv]$ per $k \in \mathbb{Z}$ formano una linea che non torna mai indietro. Per il @lem:bsth-local è una retta in $T$. Per un vertice $p$ a distanza $r$ da questa retta il cammino da $p$ a $gp$ va fino alla retta, la segue e poi va a $gp$. Quindi $d(p, gp) = 2r + \ell$. Anche su una seconda retta che $g$ conserva, $g$ è una traslazione, quindi $r$ è costante. Ma le distanze dei vertici vicini dalla retta sono diverse se uno di loro non sta sulla retta. Quindi $r = 0$ e le rette coincidono.
:::

::: lemma lem:bsth-bridge (Due elementi con vertici fissi) {lean="none: Mathlib has no actions on trees"}
Siano $a$ e $b$ elementi che fissano vertici di $T$, ma nessun vertice in comune. Sia $k$ la distanza tra i sottoalberi che fissano. Allora $ab$ ha un asse, con $\ell = 2k$.
:::

::: proof
Sia $[p, q]$ il cammino più breve tra i due sottoalberi, il *ponte* nella @fig:bsth-fixed, dove $a$ fissa $p$ e $b$ fissa $q$. I cammini $[q, p]$ e $a[p, q]$ formano un cammino da $q$ a $aq = abq$. Non torna indietro in $p$, poiché $a$ sposta il primo lato di $[p, q]$. La parte successiva è $ab[q, p]$. Il cammino non torna indietro nemmeno in $aq$, poiché $b$ sposta il primo lato di $[q, p]$. Quindi le immagini del cammino da $q$ ad $abq$ con le potenze di $ab$ formano una retta, e $ab$ la sposta di $2k$.
:::

::: figure fig:bsth-fixed {fig=g17-bsth-fixed width=0.9}
I sottoalberi fissati da $a$ e $b$ (spessi), e il ponte $[p, q]$ tra i due, qui con $k = 2$. La linea tratteggiata è una parte dell'asse di $ab$.
:::

::: lemma lem:bsth-helly (Sottoalberi che si incontrano a coppie) {lean="none: no statement in Mathlib"}
Siano $T_1, \dots, T_n$ sottoalberi di un albero tali che due qualsiasi abbiano un vertice in comune. Allora c'è un vertice comune a tutti.
:::

::: proof
Sia $n = 3$, e siano $x \in T_1 \cap T_2$, $y \in T_2 \cap T_3$ e $z \in T_1 \cap T_3$. Sia $m$ l'ultimo vertice comune dei cammini $[x, y]$ e $[x, z]$. Allora $[y, m]$ e $[m, z]$ formano un cammino ridotto, quindi $m \in [y, z]$. I tre cammini stanno in $T_2$, $T_1$ e $T_3$, quindi $m$ appartiene a tutti e tre i sottoalberi. Per $n > 3$ i sottoalberi $T_i \cap T_n$ con $i < n$ si incontrano a coppie per il caso di tre. Per induzione hanno un vertice in comune.
:::

Quindi sia $G$ generato da $a_1, \dots, a_n$, e siano tutti gli $a_i$ e tutti i prodotti $a_ia_j$ di ordine finito. Per la @prop:bsth-finite tutti questi elementi fissano vertici, per il @lem:bsth-bridge due qualsiasi degli $a_i$ fissano un vertice comune, e per il @lem:bsth-helly esiste un vertice che $G$ fissa. Quindi $G$ ha la proprietà FA. Un esempio è il gruppo $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ delle rotazioni e traslazioni del piano. Le sue traslazioni formano un sottogruppo $\mathbb{Z}^2$ di indice finito, che non ha la proprietà FA.

## Il gruppo SL(3, Z)

Per $i \neq j$ sia $e_{ij} \in SL(3, \mathbb{Z})$ la matrice con $1$ sulla diagonale e nella posizione $(i, j)$, e $0$ altrove. Le operazioni elementari sulle righe con interi portano ogni matrice di $SL(3, \mathbb{Z})$ a $I$, prima nella prima colonna con l'algoritmo euclideo, e poi nelle altre. Quindi queste sei matrici generano il gruppo. Le scriviamo su un esagono nell'ordine $e_{12}$, $e_{13}$, $e_{23}$, $e_{21}$, $e_{31}$, $e_{32}$. I vicini commutano, e ogni matrice è il commutatore dei suoi due vicini in un ordine opportuno (@fig:bsth-sl3). Per esempio $[e_{12}, e_{23}] = e_{13}$, $[e_{23}, e_{31}] = e_{21}$ e $[e_{31}, e_{12}] = e_{32}$.

::: figure fig:bsth-sl3 {fig=g17-bsth-sl3 width=0.7}
Le sei matrici elementari. Le linee uniscono matrici che commutano. I tre punti pieni generano il gruppo.
:::

::: theorem thm:bsth-sl3 (SL(3, Z) ha la proprietà FA) {lean="none: Mathlib has no actions on trees"}
$SL(3, \mathbb{Z})$ ha la proprietà FA.
:::

::: proof
Supponi che $SL(3, \mathbb{Z})$ agisca senza inversioni su un albero.

*Ogni $e_{ij}$ fissa un vertice.* Sia $c = [x, y]$ una delle sei matrici, dove $x$ e $y$ sono le sue vicine. Allora $c$ commuta con $x$ e $y$. Supponi che $c$ abbia un asse $L$. Allora $xL$ è l'asse di $xcx^{-1} = c$, quindi $xL = L$. Se $x$ invertisse la direzione di $L$, allora $xcx^{-1}$ sposterebbe $L$ nella direzione di $c^{-1}$. Quindi $x$ sposta $L$ con una traslazione, e allo stesso modo $y$. Le traslazioni di una retta commutano, quindi $c = [x, y]$ fissa tutti i punti di $L$, una contraddizione.

*Due su tre.* Siano $x, y$ due delle matrici $e_{12}, e_{23}, e_{31}$, e sia $c$ la matrice tra loro. Sia $T_c$ il sottoalbero che $c$ fissa. Poiché $x$ commuta con $c$, conserva $T_c$. Fissa anche un vertice $p$ di $T$, quindi fissa il vertice di $T_c$ più vicino a $p$. Sia $T_{c,x} \subseteq T_c$ il sottoalbero dei vertici fissati da $x$. Su $T_c$ gli elementi $x$ e $y$ commutano, poiché $c$ vi agisce come $1$. Quindi $y$ conserva $T_{c,x}$, e come prima ne fissa un vertice.

*Tutte e tre.* Per il @lem:bsth-helly esiste un vertice che $e_{12}$, $e_{23}$ e $e_{31}$ fissano. Generano il gruppo, poiché i loro commutatori sono le altre tre matrici.
:::

Quindi $SL(3, \mathbb{Z})$ non si spezza su nessun sottogruppo, mentre $SL(2, \mathbb{Z})$ si spezza su $\{ \pm I \}$.

::: check chk:bsth-fa
1. Quale delle tre condizioni del @thm:bsth-fa non vale per $\mathbb{Q}$, per $\mathbb{Z}^2$ e per $SL(2, \mathbb{Z})$?
2. $D_\infty$ agisce su una retta. Trova $a$ e $b$ come nel @lem:bsth-bridge. Quanto vale $\ell$?
3. Trova tre sottografi connessi di una circonferenza che si incontrano a coppie e non hanno un vertice comune.
:::
