---
title: Coomologia
source: content/G5-algebraic-topology/09-cohomology/04-coh-cohomology.md
source_hash: "bdd3e688"
translator: agent
reviewed_by: ""
---

Questa sezione applica le cocatene della Sezione 9.1 alle catene singolari di uno spazio. Ogni strumento dei Capitoli 6 e 7 ha una forma duale, data da $\operatorname{Hom}(\cdot, G)$.

## Complessi di cocatene

::: definition def:coh-cochain (Complesso di cocatene)
Un **complesso di cocatene di gruppi abeliani** $C$ è una famiglia di gruppi abeliani $C^n$, uno per ogni $n \in \mathbb{Z}$, con omomorfismi $\delta^n \colon C^n \to C^{n+1}$ tali che $\delta^{n+1} \circ \delta^n = 0$ per ogni $n$. Gli elementi di $Z^n(C) = \ker \delta^n$ sono gli $n$-cocicli, e gli elementi di $B^n(C) = \operatorname{im} \delta^{n-1}$ sono gli $n$-cobordi. Il **gruppo di coomologia** di grado $n$ è il quoziente
$$ H^n(C) = Z^n(C) / B^n(C) . $$ {#eq:coh-cohomology}
:::

Questo è un complesso di catene (@def:shom-chain-complex) con i gradi che salgono, quindi l'algebra dei Capitoli 6 e 7 vale anche qui. Un'*applicazione di cocatene* $f \colon C \to C'$ è una famiglia di applicazioni $f^n \colon C^n \to C'^n$ con $\delta f = f \delta$, e induce applicazioni $f^* \colon H^n(C) \to H^n(C')$. Un'*omotopia di cocatene* tra due applicazioni di cocatene $f$ e $g$ è una famiglia di applicazioni $s \colon C^n \to C'^{n-1}$ con $\delta s + s \delta = f - g$. Come per le catene (@prop:shom-chain-homotopy), le applicazioni di cocatene omotope inducono le stesse applicazioni sulla coomologia. Una successione esatta breve $0 \to A \to B \to C \to 0$ di complessi di cocatene dà una successione esatta lunga
$$ \cdots \to H^n(A) \to H^n(B) \to H^n(C) \xrightarrow{\delta} H^{n+1}(A) \to H^{n+1}(B) \to \cdots $$ {#eq:coh-long-exact}
per il @thm:exc-long-exact, ed è naturale. L'applicazione di connessione manda la classe di un cociclo $c \in C^n$ nella classe dell'elemento di $A^{n+1}$ che va in $\delta b$, dove $b \in B^n$ va in $c$.

La fonte principale di complessi di cocatene è il duale di un complesso di catene. Sia $C$ un complesso di catene e $G$ un gruppo abeliano. Poni
$$ \operatorname{Hom}(C, G)^n = \operatorname{Hom}(C_n, G) , \qquad \delta \varphi = \varphi \circ \partial_{n+1} . $$ {#eq:coh-dual}
Allora $\delta \delta \varphi = \varphi \circ \partial \circ \partial = 0$, quindi questo è un complesso di cocatene. Scrivi $H^n(C; G)$ per la sua coomologia. Un'applicazione di catene $f \colon C \to C'$ dà un'applicazione di cocatene $f^\sharp \colon \operatorname{Hom}(C', G) \to \operatorname{Hom}(C, G)$ con $f^\sharp \varphi = \varphi \circ f$.

::: lemma lem:coh-dual (Duali di applicazioni di catene e di successioni) {lean="none: this library has not stated it yet"}
Sia $G$ un gruppo abeliano.

1. Se $s$ è un'omotopia di catene tra le applicazioni di catene $f, g \colon C \to C'$, allora $s^\sharp$, con $s^\sharp \varphi = \varphi \circ s$, è un'omotopia di cocatene tra $f^\sharp$ e $g^\sharp$. Quindi un'equivalenza omotopica di catene $f$ induce isomorfismi $f^* \colon H^n(C'; G) \to H^n(C; G)$.
2. Sia $0 \to A \xrightarrow{i} B \xrightarrow{j} C \to 0$ una successione esatta breve di complessi di catene, e sia ogni $C_n$ libero. Allora $0 \to \operatorname{Hom}(C, G) \xrightarrow{j^\sharp} \operatorname{Hom}(B, G) \xrightarrow{i^\sharp} \operatorname{Hom}(A, G) \to 0$ è una successione esatta breve di complessi di cocatene.
:::

::: proof
1. Da $\partial s + s \partial = f - g$ ottieni, per $\varphi \in \operatorname{Hom}(C'_n, G)$,
$$ (\delta s^\sharp + s^\sharp \delta) \varphi = \varphi \circ s \circ \partial + \varphi \circ \partial \circ s = \varphi \circ (f - g) = f^\sharp \varphi - g^\sharp \varphi . $$
Se $gf$ e $fg$ sono omotope alle identità, allora con le cocatene lo sono anche $f^\sharp g^\sharp$ e $g^\sharp f^\sharp$. Quindi $f^*$ e $g^*$ sono isomorfismi inversi.
2. Poiché $C_n$ è libero, la successione $0 \to A_n \to B_n \to C_n \to 0$ si spezza (@prop:modh-free-splits). Quindi $B_n \cong A_n \oplus C_n$, con $i$ e $j$ l'inclusione e la proiezione. Con l'isomorfismo $\operatorname{Hom}(A_n \oplus C_n, G) \cong \operatorname{Hom}(A_n, G) \oplus \operatorname{Hom}(C_n, G)$, le applicazioni $j^\sharp$ e $i^\sharp$ sono l'inclusione e la proiezione, quindi la successione duale è esatta. Le applicazioni $j^\sharp$ e $i^\sharp$ commutano con $\delta$, poiché $i$ e $j$ commutano con $\partial$.
:::

## Coomologia singolare

::: definition def:coh-cohomology (Coomologia singolare) {lean="none: Mathlib has singular homology, but not singular cohomology"}
Sia $X$ uno spazio, $A \subseteq X$ un sottospazio e $G$ un gruppo abeliano. Il gruppo delle $n$-cocatene singolari è $C^n(X; G) = \operatorname{Hom}(C_n(X), G)$, il gruppo delle funzioni dagli $n$-simplessi singolari di $X$ a $G$. La **coomologia singolare** di $X$ con coefficienti in $G$ è
$$ H^n(X; G) = H^n(\operatorname{Hom}(C_\bullet(X), G)) . $$
Con $C^n(X, A; G) = \operatorname{Hom}(C_n(X, A), G)$ il gruppo relativo è $H^n(X, A; G)$. Scrivi $H^n(X) = H^n(X; \mathbb{Z})$.
:::

Una cocatena di $C^n(X, A; G)$ è una cocatena su $X$ che si annulla sui simplessi di $A$, poiché $C_n(X, A)$ è libero sui simplessi di $X$ che non appartengono ad $A$. Un'applicazione $f \colon X \to Y$ induce l'applicazione di cocatene $f^\sharp \varphi = \varphi \circ f_\sharp$ e le applicazioni $f^* \colon H^n(Y; G) \to H^n(X; G)$. Vale $(g f)^* = f^* g^*$. In grado $0$ una cocatena è una funzione dai punti di $X$ a $G$, e $H^0(X; G)$ è il gruppo delle funzioni dall'insieme delle componenti per archi di $X$ a $G$ (@exr:coh-h0).

::: theorem thm:coh-cohomology-axioms (Proprietà della coomologia singolare) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $G$ un gruppo abeliano.

1. *Omotopia.* Se $f, g \colon X \to Y$ sono omotope, allora $f^* = g^* \colon H^n(Y; G) \to H^n(X; G)$.
2. *Coppie.* Per $A \subseteq X$ con le inclusioni $i \colon A \to X$ e $j \colon (X, \emptyset) \to (X, A)$, esiste una successione esatta lunga, naturale rispetto alle applicazioni di coppie,
$$ \cdots \to H^n(X, A; G) \xrightarrow{j^*} H^n(X; G) \xrightarrow{i^*} H^n(A; G) \xrightarrow{\delta} H^{n+1}(X, A; G) \to \cdots . $$
3. *Escissione.* Se $Z \subseteq A \subseteq X$ e la chiusura di $Z$ sta nell'interno di $A$, allora l'inclusione induce isomorfismi $H^n(X, A; G) \to H^n(X \setminus Z, A \setminus Z; G)$.
4. *Mayer-Vietoris.* Se $A, B \subseteq X$ e i loro interni ricoprono $X$, esiste una successione esatta lunga
$$ \cdots \to H^n(X; G) \to H^n(A; G) \oplus H^n(B; G) \to H^n(A \cap B; G) \xrightarrow{\delta} H^{n+1}(X; G) \to \cdots . $$
5. *Punto.* Per uno spazio con un punto $P$, $H^0(P; G) \cong G$ e $H^n(P; G) = 0$ per $n \ne 0$.
:::

::: proof
1. Un'omotopia da $f$ a $g$ dà un'omotopia di catene $P$ da $f_\sharp$ a $g_\sharp$ per la @prop:shom-prism. Per la parte 1 del @lem:coh-dual, $f^\sharp$ e $g^\sharp$ sono omotope come applicazioni di cocatene, quindi $f^* = g^*$.
2. La successione $0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$ è esatta e $C_n(X, A)$ è libero. Per la parte 2 del @lem:coh-dual il suo duale è una successione esatta breve di complessi di cocatene. La sua successione esatta lunga @eq:coh-long-exact è la successione della coppia. La naturalità viene dalla naturalità del @thm:exc-long-exact.
3. Sia $B = X \setminus Z$ e $\mathcal{U} = \{ A, B \}$. Gli interni di $A$ e $B$ ricoprono $X$. Sia $C^{\mathcal{U}}_\bullet(X)$ il gruppo delle catene che sono somme di simplessi in $A$ o in $B$. Le applicazioni della @prop:exc-small-chains mandano le catene di $A$ in catene di $A$, quindi passano ai quozienti per le catene di $A$. Così $\iota \colon C^{\mathcal{U}}_\bullet(X) / C_\bullet(A) \to C_\bullet(X, A)$ è un'equivalenza omotopica di catene. Inoltre $C^{\mathcal{U}}_n(X) / C_n(A) \cong C_n(B) / C_n(A \cap B)$, poiché tutti e due sono liberi sui simplessi di $B$ che non stanno in $A$. Questo isomorfismo commuta con $\partial$. Quindi l'inclusione $C_\bullet(B, A \cap B) \to C_\bullet(X, A)$ è un'equivalenza omotopica di catene. Per la parte 1 del @lem:coh-dual induce isomorfismi su $H^n(\cdot; G)$.
4. La successione $0 \to C_\bullet(A \cap B) \to C_\bullet(A) \oplus C_\bullet(B) \to C^{\mathcal{U}}_\bullet(X) \to 0$ della dimostrazione del @thm:exc-mayer-vietoris è esatta, con $x \mapsto (x, -x)$ e $(y, z) \mapsto y + z$. Il gruppo $C^{\mathcal{U}}_n(X)$ è libero sui simplessi in $A$ o in $B$. Per la parte 2 del @lem:coh-dual la successione duale è esatta, e l'@eq:coh-long-exact dà una successione esatta lunga. I suoi primi termini sono $H^n(\operatorname{Hom}(C^{\mathcal{U}}_\bullet(X), G))$. L'inclusione $\iota$ è un'equivalenza omotopica di catene per la @prop:exc-small-chains, quindi la parte 1 del @lem:coh-dual identifica questi gruppi con $H^n(X; G)$.
5. Nella dimostrazione del @thm:shom-point, $C_n(P) = \mathbb{Z} \sigma_n$, e $\partial \sigma_n$ è $\sigma_{n-1}$ per $n \ge 2$ pari e $0$ per $n$ dispari. Con $\operatorname{Hom}(\mathbb{Z} \sigma_n, G) = G$ il complesso duale è $G \xrightarrow{0} G \xrightarrow{1} G \xrightarrow{0} G \xrightarrow{1} \cdots$, con coomologia $G$ in grado $0$ e $0$ negli altri gradi.
:::

Le equivalenze omotopiche inducono isomorfismi in coomologia e uno spazio contraibile ha la coomologia di un punto. Per le sfere, il duale dell'induzione del @thm:exc-spheres dà
$$ H^n(S^k; G) \cong G \quad \text{per } n = 0, k , \qquad H^n(S^k; G) = 0 \quad \text{altrimenti} , $$ {#eq:coh-spheres}
per $k \ge 1$.

## Coomologia simpliciale e cellulare

Per un complesso Delta $X$, le catene simpliciali $C^\Delta_\bullet(X)$ sono libere sui simplessi di $X$. Il loro duale dà la coomologia simpliciale $H^n_\Delta(X; G)$. Per un complesso finito, la matrice di $\delta^n$ è la trasposta di quella di $\partial_{n+1}$ (@alg:coh-coboundary).

Per un complesso CW $X$, il Capitolo 8 costruisce il complesso di catene cellulare $C^{\mathrm{CW}}_\bullet(X)$ (@def:cell-cellular-complex). È libero sulle $n$-celle, e il suo duale dà la coomologia cellulare $H^n_{\mathrm{CW}}(X; G)$.

::: proposition prop:coh-cellular (Coomologia simpliciale e cellulare) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $G$ un gruppo abeliano.

1. Per un complesso Delta $X$, l'applicazione $\theta$ del @thm:shom-simplicial-singular induce isomorfismi $\theta^* \colon H^n(|X|; G) \to H^n_\Delta(X; G)$.
2. Per un complesso CW $X$, $H^n_{\mathrm{CW}}(X; G) \cong H^n(X; G)$ per ogni $n$. Così come è costruito qui, questo isomorfismo non è naturale, poiché viene da uno spezzamento che non è naturale.
:::

::: proof
1. L'applicazione $\theta \colon C^\Delta_\bullet(X) \to C_\bullet(|X|)$ è un'applicazione di catene tra complessi liberi, e induce isomorfismi in omologia per il @thm:shom-simplicial-singular. Per il @cor:coh-quasi-iso della Sezione 9.5 induce isomorfismi in coomologia con coefficienti in $G$. Quella dimostrazione usa solo l'algebra.
2. Per il @thm:cell-cellular-singular, $H_n(C^{\mathrm{CW}}_\bullet(X)) \cong H_n(X)$ per ogni $n$. Sia $C^{\mathrm{CW}}_\bullet(X)$ sia $C_\bullet(X)$ sono liberi. Per il @thm:coh-uct, la coomologia di un complesso di catene libero è determinata, a meno di isomorfismi, dai suoi gruppi di omologia. Quindi i gruppi di coomologia coincidono.
:::

## Il piano proiettivo

Prendi il complesso Delta di $\mathbb{R}P^2$ con i bordi @eq:coh-rp2-boundary. Scrivi $v^*, w^*, a^*, \ldots$ per la base duale: $a^*$ vale $1$ su $a$ e $0$ sugli altri lati. Il duale di $\partial \sigma = b - a + c$ e $\partial \tau = a - b + c$ dà
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* - \tau^* , \qquad \delta c^* = \sigma^* + \tau^* , $$ {#eq:coh-rp2-delta}
e $\delta v^* = - a^* - b^*$, $\delta w^* = a^* + b^*$.

* *Grado $0$.* I cocicli sono i multipli di $v^* + w^*$, le funzioni costanti. Quindi $H^0(\mathbb{R}P^2) \cong \mathbb{Z}$.
* *Grado $1$.* La cocatena $x a^* + y b^* + z c^*$ ha cobordo $(-x + y + z) \sigma^* + (x - y + z) \tau^*$. È un cociclo quando $z = x - y$ e $z = y - x$, quindi quando $z = 0$ e $x = y$. I cocicli sono i multipli di $a^* + b^* = \delta w^*$, quindi $H^1(\mathbb{R}P^2) = 0$.
* *Grado $2$.* I cobordi sono generati da $\tau^* - \sigma^*$ e $\sigma^* + \tau^*$. Contengono $2 \sigma^*$, e la matrice con queste due righe ha determinante $-2$. Quindi $H^2(\mathbb{R}P^2) \cong \mathbb{Z}/2$, generato dalla classe di $\sigma^*$.

Modulo $2$ tutti e tre i lati hanno cobordo $\sigma^* + \tau^*$, e $\delta v^* = \delta w^* = a^* + b^*$. Quindi $a^* + c^*$ è un cociclo che non è un cobordo, e $H^n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per $n = 0, 1, 2$.

Quindi i gruppi integrali sono $\mathbb{Z}, 0, \mathbb{Z}/2$ (@fig:coh-rp2-cells), mentre i gruppi di omologia sono $\mathbb{Z}, \mathbb{Z}/2, 0$ (@prop:shom-rp2). Con coefficienti in $\mathbb{Z}/2$ i gruppi coincidono con l'omologia della @prop:coh-rp2. La Sezione 9.5 spiega tutti e due i fatti.

::: figure fig:coh-rp2-cells {fig=g5-coh-rp2-cells width=0.9}
Il complesso Delta di $\mathbb{R}P^2$, un quadrato con i lati $a$, $b$, $c$ e i triangoli $\sigma$ e $\tau$. (a) Coefficienti interi: il cobordo di $c^*$ è $\sigma^* + \tau^*$, e i cobordi dei lati danno $2 \sigma^*$, quindi $\sigma^*$ ha ordine $2$ in $H^2$. (b) Coefficienti in $\mathbb{Z}/2$: il cociclo $a^* + c^*$ non è un cobordo, e genera $H^1$.
:::

::: check chk:coh-cohomology
1. Calcola $H^n(S^1)$ dal complesso Delta con un vertice e un lato.
2. Sia $X$ uno spazio con due componenti per archi. Quanto vale $H^0(X; \mathbb{Z}/3)$?
3. Nell'@eq:coh-rp2-delta, $a^* + c^*$ è un cociclo con coefficienti interi? È un cociclo con coefficienti in $\mathbb{Z}/2$?
:::
