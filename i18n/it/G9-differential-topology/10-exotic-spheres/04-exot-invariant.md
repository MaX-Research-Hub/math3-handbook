---
title: Un numero modulo 7
source: content/G9-differential-topology/10-exotic-spheres/04-exot-invariant.md
source_hash: "93f8f868"
translator: agent
reviewed_by: ""
---

Il numero che cerchiamo deriva dal fibrato tangente della 8-varietà $W_{h,j}$. Ci servono due classi di un fibrato vettoriale che G11 costruisce. Enunciamo qui le loro proprietà e non usiamo altro.

## Fatti che usiamo

::: theorem thm:exot-pontryagin-facts (Classi di Pontryagin, enunciate) {lean="none: Mathlib has no characteristic classes of vector bundles"}
Ogni fibrato vettoriale reale $\xi$ su un complesso CW $B$ ha *classi di Pontryagin* $p_1(\xi) \in H^4(B; \mathbb{Z})$ e $p_2(\xi) \in H^8(B; \mathbb{Z})$ con queste proprietà.

1. Fibrati isomorfi hanno le stesse classi. Per un'applicazione $g$ si ha $p_i(g^*\xi) = g^* p_i(\xi)$. Se $\varepsilon$ è un fibrato banale, allora $p_i(\xi \oplus \varepsilon) = p_i(\xi)$.
2. Se $H^4(B; \mathbb{Z})$ non ha elementi di ordine $2$, allora $p_1(\xi \oplus \eta) = p_1(\xi) + p_1(\eta)$.
3. $p_1$ del fibrato tautologico $E_{1,0}$ su $S^4$ è $2$ volte un generatore di $H^4(S^4; \mathbb{Z})$.
4. Sia $N$ una 8-varietà chiusa orientata. Siano $p_1^2[N]$ e $p_2[N]$ i valori di $p_1(TN)^2$ e $p_2(TN)$ sulla classe $[N]$. Allora
$$ 45 \, \sigma(N) = 7 \, p_2[N] - p_1^2[N] . $$ {#eq:exot-signature-theorem}
:::

Le classi sono definite nella Sezione 15 del libro di Milnor e Stasheff [@milnorstasheff1974] a partire dalle classi di Chern di $\xi \otimes \mathbb{C}$. La parte 1 è il Lemma 15.2 lì, e la parte 2 segue dal Teorema 15.3. La parte 3 è il Lemma 20.9. La parte 4 è il teorema della segnatura di Hirzebruch in dimensione $8$, Teorema 19.4 lì, e lo abbiamo incontrato come @eq:cobd-l-genus. G11 le dimostra tutte.

Nella parte 4 la parola importante è *interi*. Il numero $p_2[N]$ è un intero. Quindi $45\sigma(N) + p_1^2[N]$ è divisibile per $7$ per ogni varietà liscia chiusa $N$. In questa forma non abbiamo bisogno di conoscere $p_2$.

## La classe del fibrato

I fatti non contengono la classe di $E_{h,j}$. Ma la determinano.

::: proposition prop:exot-p1-bundle (La prima classe di Pontryagin di $E_{h,j}$) {lean="none: Mathlib has no Pontryagin classes"}
Esiste un generatore $\iota$ di $H^4(S^4; \mathbb{Z})$ tale che $p_1(E_{h,j}) = 2(h - j) \, \iota$ per tutti gli interi $h$ e $j$.
:::

::: proof
Un'applicazione continua $c \colon S^3 \to GL_m(\mathbb{R})$ dà un fibrato $E_c$ su $S^4$. Incolliamo $D^4 \times \mathbb{R}^m$ e $D^4 \times \mathbb{R}^m$ lungo $S^3 \times \mathbb{R}^m$ con $(u, v) \sim (u, c(u)v)$. Per $c_{h,j}(u)v = u^hvu^j$ otteniamo $E_{h,j}$.

*Le applicazioni omotope danno fibrati isomorfi.* Sia $c_t$ un'omotopia. Allora $c_tc_0^{-1}$ è un'omotopia dall'applicazione costante $1$ a $d = c_1c_0^{-1}$. Così $D(su) = c_s(u)c_0(u)^{-1}$ per $0 \leq s \leq 1$ prolunga $d$ a un'applicazione continua $D \colon D^4 \to GL_m(\mathbb{R})$. Prendi l'identità sulla prima metà e $(u', v') \mapsto (u', D(u')v')$ sulla seconda metà. Sul bordo $D(u)c_0(u) = c_1(u)$. Così le due applicazioni si incollano e danno un isomorfismo da $E_{c_0}$ a $E_{c_1}$.

*I prodotti diventano somme.* Siano $f, g \colon S^3 \to GL_4(\mathbb{R})$. Sia $R_t$ la rotazione di $\mathbb{R}^4 \oplus \mathbb{R}^4$ di angolo $t$ che porta il primo addendo nel secondo. L'omotopia
$$ \begin{pmatrix} f & 0 \\ 0 & 1 \end{pmatrix} R_t \begin{pmatrix} 1 & 0 \\ 0 & g \end{pmatrix} R_t^{-1} , \qquad 0 \leq t \leq \tfrac{\pi}{2} , $$ {#eq:exot-rotation}
va dalla matrice a blocchi $f, g$ alla matrice a blocchi $fg, 1$. Quindi $E_f \oplus E_g \cong E_{fg} \oplus \varepsilon$ con un fibrato banale $\varepsilon$ di rango $4$. Per le parti 1 e 2 dei fatti si ha $p_1(E_{fg}) = p_1(E_f) + p_1(E_g)$.

*La formula.* Si ha $c_{h,j}c_{h',j'} = c_{h+h',\,j+j'}$. Quindi $p_1(E_{h,j})$ è additivo in $(h, j)$. Per un generatore fissato $\iota$ ha la forma $(rh + sj)\iota$ con interi $r$ e $s$. Per $|u| = 1$ il coniugato di $u^hvu^j$ è $u^{-j}\bar{v}u^{-h}$. Quindi $v \mapsto \bar{v}$ in tutte e due le metà è un isomorfismo $E_{h,j} \cong E_{-j,-h}$. Perciò $rh + sj = -rj - sh$ per tutti $h$ e $j$, e questo significa $s = -r$. Per la parte 3 dei fatti $r = \pm 2$. Scegli il generatore con $r = 2$.
:::

## Numeri di una varietà con bordo

Sia $W$ una 8-varietà compatta orientata il cui bordo è vuoto o ha l'omologia di $S^7$. Allora $H^3(\partial W) = H^4(\partial W) = 0$. Quindi la successione della coppia dà un isomorfismo
$$ J \colon H^4(W, \partial W) \to H^4(W) . $$ {#eq:exot-lift}
La forma di intersezione $Q_W$ dell'@eq:hndl-form sta a sinistra, e la classe $p_1(TW)$ sta a destra.

::: definition def:exot-pontryagin-number (Il numero $p_1^2[W]$) {lean="none: Mathlib has no Pontryagin classes"}
Sia $W$ come sopra, e sia $\hat{p} = J^{-1}(p_1(TW))$. Allora $p_1^2[W] = Q_W(\hat{p}, \hat{p})$. Questo è un intero.
:::

Per $\partial W = \emptyset$ questo è il numero del @thm:exot-pontryagin-facts. Gli elementi di ordine finito in $H^4(W)$ non creano problemi: $Q_W$ è definita sull'intero gruppo e ha valori in $\mathbb{Z}$. Per $-W$ sia la forma sia i numeri $\sigma$ e $p_1^2$ cambiano segno.

Se due varietà di questo tipo hanno lo stesso bordo, possiamo incollarle, come nella @fig:exot-closed. I numeri della varietà chiusa sono differenze.

::: lemma lem:exot-signature-gluing (Numeri di una varietà incollata) {lean="none: Mathlib has no signature of a manifold"}
Siano $W$ e $W'$ varietà compatte orientate di dimensione 8 con $\partial W = \partial W' = M$ come varietà orientate, e supponi che $M$ abbia l'omologia di $S^7$. Sia $N = W \cup_M (-W')$. Allora $N$ è una varietà liscia chiusa orientata di dimensione 8 con
$$ H^4(N) \cong H^4(W) \oplus H^4(W') , \qquad \sigma(N) = \sigma(W) - \sigma(W') , \qquad p_1^2[N] = p_1^2[W] - p_1^2[W'] . $$ {#eq:exot-gluing-numbers}
:::

::: proof
La struttura liscia e l'orientazione vengono dai collari, per la @prop:tubn-gluing. Con i collari possiamo ispessire leggermente $W$ e $W'$ senza cambiare il tipo omotopico. Quindi possiamo usare l'escissione e la successione di Mayer-Vietoris per loro.

*Il gruppo.* Le restrizioni danno un'applicazione $(r, r') \colon H^4(N) \to H^4(W) \oplus H^4(W')$. Nella successione di Mayer-Vietoris compare tra $H^3(M) = 0$ e $H^4(M) = 0$. Quindi è un isomorfismo.

*Prolungamento per zero.* Per escissione $H^4(W, M) \cong H^4(N, W')$. Sia $e \colon H^4(W, M) \to H^4(N)$ la composizione con l'applicazione $H^4(N, W') \to H^4(N)$, e definisci $e'$ su $H^4(W', M)$ nello stesso modo. Allora
$$ r \circ e = J_W , \qquad r' \circ e = 0 , \qquad r' \circ e' = J_{W'} , \qquad r \circ e' = 0 . $$ {#eq:exot-extension}
La prima equazione vale perché tutti e due i membri provengono dalle inclusioni $W \to N \to (N, W')$. La seconda vale perché la successione della coppia $(N, W')$ è esatta. Quindi $(r, r') \circ (e + e')$ è l'isomorfismo $J_W \oplus J_{W'}$. Perciò $e + e' \colon H^4(W, M) \oplus H^4(W', M) \to H^4(N)$ è un isomorfismo.

*La forma.* Siano $a, b \in H^4(W, M)$. Il prodotto di due classi di $(N, W')$ sta in $H^8(N, W')$. L'immagine di $[N]$ in $H_8(N, W') \cong H_8(W, M)$ è $[W]$. Quindi $Q_N(ea, eb) = Q_W(a, b)$. Dall'altra parte l'immagine di $[N]$ è $-[W']$, e $Q_N(e'a, e'b) = -Q_{W'}(a, b)$. Un prodotto misto $ea \cup e'b$ proviene da $H^8(N, W \cup W') = 0$. Quindi $Q_N$ è la somma ortogonale di $Q_W$ e $-Q_{W'}$. Questo dà la formula per la segnatura.

*La classe.* La restrizione di $TN$ a $W$ è $TW$. Quindi $r(p_1(TN)) = p_1(TW) = J_W(\hat{p})$, e nello stesso modo per $W'$. Per l'@eq:exot-extension la classe $e(\hat{p}) + e'(\hat{p}')$ ha le stesse restrizioni, quindi è $p_1(TN)$. La formula per $Q_N$ dà l'ultima equazione.
:::

La dimostrazione non richiede che $W$ o $W'$ sia connessa.

::: figure fig:exot-closed {fig=g9-exot-closed width=1.0}
Chiusura di una varietà con bordo. (a) Due 8-varietà compatte $W$ e $W'$ con lo stesso bordo $M$ danno una varietà liscia chiusa $N$. (b) Il caso $M \cong S^7$ con $W' = D^8$. Per $W = W_{2,-1}$ questa varietà avrebbe $45\sigma + p_1^2 = 81$, che non è un multiplo di $7$. Quindi il suo bordo non è diffeomorfo a $S^7$.
:::

## L'invariante di Milnor

::: theorem thm:exot-milnor-invariant (L'invariante di Milnor) {lean="none: it uses the signature theorem, which Mathlib does not have"}
Sia $M$ una 7-varietà chiusa orientata con l'omologia di $S^7$, e sia $M = \partial W$ per una 8-varietà compatta orientata $W$. Allora
$$ \ell(M) = 2 p_1^2[W] - \sigma(W) \bmod 7 $$ {#eq:exot-invariant}
non dipende da $W$. Ha queste proprietà.

1. Se $M$ e $M'$ sono diffeomorfe con un'applicazione che conserva l'orientazione, allora $\ell(M) = \ell(M')$.
2. $\ell(-M) = -\ell(M)$ e $\ell(S^7) = 0$.
3. $\ell(M \# M') = \ell(M) + \ell(M')$.
:::

Il numero $\ell(M) \in \mathbb{Z}/7$ è chiamato **invariante di Milnor**.

::: proof
Sia $M = \partial W$ e $M' = \partial W'$, e sia $g \colon M \to M'$ un diffeomorfismo che conserva l'orientazione. Usiamo $g$ per identificare i due bordi. La varietà $N$ del @lem:exot-signature-gluing è chiusa e liscia. Quindi per l'@eq:exot-signature-theorem il numero $45\sigma(N) + p_1^2[N]$ è divisibile per $7$. Moltiplicalo per $2$. Poiché $90 \equiv -1$ modulo $7$, otteniamo
$$ 0 \equiv 2p_1^2[N] - \sigma(N) = \bigl( 2p_1^2[W] - \sigma(W) \bigr) - \bigl( 2p_1^2[W'] - \sigma(W') \bigr) \pmod 7 . $$ {#eq:exot-well-defined}
Per $M = M'$ e $g = \mathrm{id}$ questo mostra che $\ell(M)$ non dipende da $W$. Per un $g$ generale è la parte 1.

*Parte 2.* Il bordo di $-W$ è $-M$, e tutti e due i numeri cambiano segno. La sfera $S^7$ è il bordo di $D^8$, e $H^4(D^8) = 0$.

*Parte 3.* Una componente di $W$ senza bordo è una varietà chiusa e aggiunge $0$ a $\ell(M)$, quindi possiamo rimuoverla. Siano $W$ e $W'$ connesse. La somma connessa sul bordo $V = W \natural W'$ della @sec:hndl-order è $W \sqcup W'$ con un 1-manico, e $\partial V = M \# M'$. Un 1-manico non cambia $H^4$. Quindi la restrizione dà $H^4(V) \cong H^4(W) \oplus H^4(W')$, e $p_1(TV)$ va in $(p_1(TW), p_1(TW'))$. Per l'@exr:hndl-boundary-sum la forma di $V$ è la somma ortogonale delle forme di $W$ e $W'$. Quindi tutti e due i numeri si sommano.
:::

Perché modulo $7$? L'@eq:exot-signature-theorem contiene il numero incognito $p_2$ moltiplicato per $7$. Tutti gli altri numeri in essa si possono calcolare a partire da $W$.

*Ogni $M$ è bordo?* Sì: il gruppo $\Omega_7$ delle [[cobordism-group|classi di cobordismo]] di 7-varietà orientate è $0$ [@milnorstasheff1974]. Quindi $\ell$ è definito per ogni 7-varietà chiusa orientata con l'omologia di $S^7$. In questa sezione non ci serve, perché le nostre varietà arrivano con un $W$. Lo usiamo una volta, nella @sec:exot-group.

## Sette sfere che non sono la sfera

::: theorem thm:exot-seven-spheres (Le sfere esotiche di Milnor) {lean="none: Mathlib has no example of an exotic sphere"}
Sia $k$ dispari, $h = (1 + k)/2$ e $j = (1 - k)/2$. Orienta $M_{h,j}$ come bordo di $W_{h,j}$ con l'orientazione per cui $\sigma(W_{h,j}) = 1$. Allora
$$ \ell(M_{h,j}) = k^2 - 1 \bmod 7 . $$ {#eq:exot-value}
Se $k^2 \not\equiv 1$ modulo $7$, allora $M_{h,j}$ è una sfera esotica: è omeomorfa a $S^7$ e non diffeomorfa a $S^7$.
:::

::: proof
Sia $W = W_{h,j}$ e sia $s \colon S^4 \to W$ la sezione nulla. È un'equivalenza omotopica. Quindi $H^4(W) = \mathbb{Z}x$, dove $s^*x$ è il generatore $\iota$ della @prop:exot-p1-bundle.

*La segnatura.* Sia $\hat{x} = J^{-1}(x)$. Per la @prop:hndl-radical la forma $Q_W$ è unimodulare su $H^4(W, M) = \mathbb{Z}\hat{x}$. Quindi $Q_W(\hat{x}, \hat{x}) = \pm 1$. Scegli l'orientazione di $W$ per cui questo numero è $1$. Allora $\sigma(W) = 1$.

*La classe.* Lungo la sezione nulla $TW$ è la somma di $TS^4$ e del fibrato normale, e il fibrato normale è $E_{h,j}$. Il fibrato $TS^4 \oplus \varepsilon^1$ è banale per l'@exr:vbd-tsn-sum, quindi $p_1(TS^4) = 0$. Perciò
$$ s^* p_1(TW) = p_1(TS^4) + p_1(E_{h,j}) = 2k \, \iota , \qquad p_1(TW) = 2k\,x , \qquad p_1^2[W] = 4k^2 . $$ {#eq:exot-p1-w}
Ora $\ell(M_{h,j}) = 8k^2 - 1 \equiv k^2 - 1$ modulo $7$.

*La conclusione.* Per il @thm:exot-topological-sphere $M_{h,j}$ è omeomorfa a $S^7$. Supponi che esista un diffeomorfismo da $M_{h,j}$ a $S^7$. Conserva o inverte l'orientazione. Nel primo caso $\ell(M_{h,j}) = \ell(S^7) = 0$. Nel secondo caso $-\ell(M_{h,j}) = 0$. Tutte e due le cose contraddicono $k^2 \not\equiv 1$.
:::

::: example ex:exot-first-sphere (Il numero $81/7$)
Sia $h = 2$ e $j = -1$. Allora $k = 3$ e $\ell(M_{2,-1}) = 8 \equiv 1$. Esaminiamo questo caso senza il teorema generale, come nella parte (b) della @fig:exot-closed. Vale $\sigma(W) = 1$ e $p_1^2[W] = 4 \cdot 9 = 36$. Supponi che $M_{2,-1}$ sia diffeomorfa a $S^7$. Chiudiamo allora $W$ con un disco $D^8$ in una varietà liscia $N$. La sua orientazione è quella di $W$. Il disco non aggiunge niente a $H^4$. Quindi $\sigma(N) = 1$, $p_1^2[N] = 36$ e
$$ p_2[N] = \frac{45 \cdot 1 + 36}{7} = \frac{81}{7} . $$ {#eq:exot-eighty-one}
Questo non è un intero. Quindi il disco non combacia.

Per $h = 1$ lo stesso calcolo dà $p_2 = (45 + 4)/7 = 7$, e qui il disco combacia: $N$ è il piano proiettivo quaternionico, con $\sigma = 1$, $p_1^2 = 4$ e $p_2 = 7$, come nell'@eq:cobd-hp2.
:::

Se incolliamo il disco con un omeomorfismo, $N$ è comunque una varietà topologica chiusa. Il calcolo mostra che $N$ non ha una struttura liscia compatibile con quella su $W$.

*Quali valori assumono?* Il quadrato di $k$ modulo $7$ è $0$, $1$, $4$ oppure $2$ per $k \equiv 0, \pm 1, \pm 2, \pm 3$. Quindi
$$ k^2 - 1 \bmod 7 \in \{ 6, 0, 3, 1 \} \quad \text{per} \quad k \equiv 0, \ \pm 1, \ \pm 2, \ \pm 3 . $$ {#eq:exot-values}
Tutti e quattro i valori si realizzano per $k$ dispari, poiché $k$ e $k + 7$ hanno parità diversa. Quindi le $M_{h,j}$ contengono almeno tre sfere esotiche diverse come varietà orientate. I valori $1$ e $6 = -1$ possono appartenere a una sola varietà con le sue due orientazioni. Quindi senza orientazioni il numero $\ell$ ne mostra solo due. Se $\ell(M) = 0$, non sappiamo niente: il numero non è abbastanza forte da riconoscere la sfera standard. Un numero più fine si trova nella @sec:exot-table.

::: check chk:exot-invariant
1. $M_{3,-2}$ è esotica? $M_{4,-3}$ è esotica?
2. Dove nella dimostrazione del @thm:exot-milnor-invariant usiamo che il diffeomorfismo $g$ è liscio?
3. La varietà $W_{h,j}$ con l'orientazione opposta ha $\sigma = -1$. Calcola $\ell(-M_{2,-1})$ dalla definizione.
4. Perché $p_1^2[W]$ richiede una condizione sul bordo di $W$?
:::
