---
title: Dualità di Poincaré
source: content/G5-algebraic-topology/11-poincare-duality/05-pdual-duality.md
source_hash: "8c538ee8"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra il teorema di dualità. Per una varietà chiusa orientata l'applicazione è $a \mapsto a \frown [M]$. La dimostrazione passa attraverso sottoinsiemi aperti, che non sono compatti, quindi serve la coomologia a supporto compatto, e per questa servono i limiti diretti.

## Limiti diretti

Sia $I$ un insieme [[directed-set|diretto]].

::: definition def:pdual-direct-limit (Limite diretto)
Un **sistema diretto** di gruppi abeliani su $I$ è una famiglia di gruppi $G_i$ e omomorfismi $f_{ij} \colon G_i \to G_j$ per $i \le j$, con $f_{ii} = \mathrm{id}$ e $f_{jk} f_{ij} = f_{ik}$. Il suo **limite diretto** $\varinjlim G_i$ è il quoziente di $\bigoplus_i G_i$ per il sottogruppo generato dagli elementi $a - f_{ij}(a)$. Siano $g_i \colon G_i \to \varinjlim G_i$ le applicazioni indotte.
:::

::: lemma lem:pdual-direct-limit (Limiti diretti) {lean="none: this library has not stated it yet"}
1. Ogni elemento di $\varinjlim G_i$ è della forma $g_i(a)$ per un $i$ e un $a \in G_i$, e $g_i(a) = 0$ esattamente quando $f_{ij}(a) = 0$ per un $j \ge i$.
2. Il limite diretto di successioni esatte $A_i \to B_i \to C_i$, con applicazioni che commutano con le $f_{ij}$, è esatto. Il limite diretto di isomorfismi è un isomorfismo.
3. Sia $u \colon J \to I$ un'applicazione monotona tra insiemi diretti la cui immagine è cofinale: per ogni $i$ c'è un $u(j) \ge i$. Allora l'applicazione indotta $\varinjlim_J G_{u(j)} \to \varinjlim_I G_i$ è un isomorfismo.
4. Sia $X$ l'unione degli aperti $U_1 \subseteq U_2 \subseteq \cdots$. Allora $\varinjlim H_k(U_m; R) \to H_k(X; R)$ è un isomorfismo.
:::

::: proof
1. Un elemento della somma diretta coinvolge solo un numero finito di indici. Scegli $j$ maggiore di tutti questi. Ogni $a \in G_i$ ha la stessa classe di $f_{ij}(a)$, quindi l'elemento ha la classe di un elemento di $G_j$. Ora supponi che $g_i(a) = 0$. Allora $a$ è una somma finita di elementi $b - f_{kl}(b)$. Scegli $j$ maggiore di $i$ e di tutti gli indici in questa somma, e applica l'applicazione $\sum_m f_{mj}$ a tutti e due i membri. Ogni $b - f_{kl}(b)$ va in $f_{kj}(b) - f_{lj} f_{kl}(b) = 0$, quindi $f_{ij}(a) = 0$.
2. Sia $g_i(b)$ un elemento che va in $0$. Per la parte 1, l'immagine di $b$ in $C_i$ va in $0$ in un $C_j$. Quindi $f_{ij}(b)$ va in $0$ in $C_j$, e viene da $A_j$. La seconda affermazione segue dalla parte 1 nello stesso modo.
3. Ogni $a \in G_i$ ha la classe di $f_{i, u(j)}(a)$, quindi l'applicazione è suriettiva. Se $a \in G_{u(j)}$ va in $0$, allora $f_{u(j), i}(a) = 0$ per un $i$. Scegli $j' \ge j$ con $u(j') \ge i$. Allora $a$ va in $0$ in $G_{u(j')}$.
4. Una catena in $X$ e una catena con dato bordo usano ognuna solo un numero finito di simplessi. Le loro immagini sono compatte, quindi stanno in un $U_m$, poiché gli $U_m$ crescono. Quindi l'applicazione è suriettiva e iniettiva per la parte 1.
:::

## Coomologia a supporto compatto

Sia $M$ una varietà di dimensione $n$. I suoi sottoinsiemi compatti, ordinati per inclusione, formano un insieme diretto, poiché l'unione di due insiemi compatti è compatta. Per $K \subseteq L$ l'inclusione $(M, M \setminus L) \to (M, M \setminus K)$ induce restrizioni $H^k(M \mid K; R) \to H^k(M \mid L; R)$.

::: definition def:pdual-compact-supports (Coomologia a supporto compatto) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
La **coomologia a supporto compatto** di $M$ è
$$ H^k_c(M; R) = \varinjlim_K H^k(M \mid K; R) , $$
il limite diretto sui compatti $K \subseteq M$.
:::

Se $M$ è compatta, allora $M$ è il più grande insieme compatto, e $H^k_c(M; R) = H^k(M; R)$ per la parte 3 del @lem:pdual-direct-limit. Per $M = \mathbb{R}^n$ le palle chiuse $\bar{D}_r$ centrate in $0$ sono cofinali. Per il @lem:pdual-convex, $H_\bullet(\mathbb{R}^n \mid \bar{D}_r)$ è $\mathbb{Z}$ in grado $n$ e $0$ altrove, e per il @thm:coh-uct vale lo stesso per $H^\bullet(\mathbb{R}^n \mid \bar{D}_r; R)$ con $R$ al posto di $\mathbb{Z}$. Le restrizioni sono isomorfismi, quindi
$$ H^n_c(\mathbb{R}^n; R) \cong R , \qquad H^k_c(\mathbb{R}^n; R) = 0 \quad (k \ne n) . $$ {#eq:pdual-hc-rn}
Quindi $H^\bullet_c$ non è un invariante omotopico: $\mathbb{R}^n$ e un punto sono diversi.

Per aperti $U \subseteq V$ e un compatto $K \subseteq U$, l'escissione dà $H^k(V \mid K; R) \cong H^k(U \mid K; R)$. L'inversa di questo isomorfismo, seguita da $g_K$, induce un'applicazione di estensione $H^k_c(U; R) \to H^k_c(V; R)$. Se $V$ è l'unione degli aperti $U_1 \subseteq U_2 \subseteq \cdots$, queste applicazioni danno un isomorfismo $\varinjlim H^k_c(U_m; R) \cong H^k_c(V; R)$. Infatti ogni compatto $K \subseteq V$ è contenuto in un $U_m$, e la parte 1 del @lem:pdual-direct-limit si applica come nella parte 4.

## L'applicazione di dualità

Sia $M$ orientata su $R$, con le classi $\mu_K \in H_n(M \mid K; R)$ della Sezione 11.3. Per l'@eq:pdual-cap-relative, $a \mapsto a \frown \mu_K$ manda $H^k(M \mid K; R)$ in $H_{n-k}(M; R)$. Per $K \subseteq L$ sia $a'$ la restrizione di $a$ a $L$. La classe $\mu_L$ si restringe a $\mu_K$, quindi $a' \frown \mu_L = a \frown \mu_K$ per naturalità (@prop:pdual-cap-cup) rispetto all'identità $(M, M \setminus L) \to (M, M \setminus K)$.

::: definition def:pdual-duality-map (Applicazione di dualità) {lean="none: the definition uses cohomology with compact supports, which Mathlib does not have"}
L'**applicazione di dualità di Poincaré** di una varietà $n$-dimensionale $M$ orientata su $R$ è l'omomorfismo
$$ D_M \colon H^k_c(M; R) \to H_{n-k}(M; R) , \qquad D_M(g_K(a)) = a \frown \mu_K . $$ {#eq:pdual-duality-map}
:::

Per un aperto $U \subseteq M$ con l'orientamento indotto, la classe $\mu_K$ di $U$ viene mandata nella classe $\mu_K$ di $M$ con escissione. Quindi la naturalità mostra che $D_M$ composta con l'applicazione di estensione è $D_U$ seguita dall'inclusione.

::: theorem thm:pdual-duality (Dualità di Poincaré) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale orientata su $R$. Allora $D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$ è un isomorfismo per ogni $k$.
:::

La dimostrazione costruisce $M$ a partire da pezzi convessi. Ha quattro passi.

1. *Aperti convessi* di $\mathbb{R}^n$, per un calcolo diretto.
2. *Unioni finite* di aperti convessi, per induzione con il @lem:pdual-mv.
3. *Aperti di $\mathbb{R}^n$*, come limiti diretti di unioni finite.
4. *Tutte le varietà*, come unioni di domini di carte, con il @lem:pdual-mv e di nuovo limiti diretti.

La sezione successiva dimostra il @lem:pdual-mv, e quella dopo svolge i quattro passi.

## Il passo di Mayer-Vietoris

::: lemma lem:pdual-mv (Dualità e Mayer-Vietoris) {lean="none: the statement uses cohomology with compact supports, which Mathlib does not have"}
Sia $M = U \cup V$ con $U$ e $V$ aperti. Esiste una successione esatta
$$ \cdots \to H^k_c(U \cap V) \to H^k_c(U) \oplus H^k_c(V) \to H^k_c(M) \to H^{k+1}_c(U \cap V) \to \cdots , $$ {#eq:pdual-hc-mv}
con coefficienti in $R$. Le applicazioni $D_{U \cap V}$, $(D_U, - D_V)$ e $D_M$ la mandano nella successione di Mayer-Vietoris del @thm:exc-mayer-vietoris nei gradi $n - k$, e i quadrati commutano a meno di segno. Quindi se $D_U$, $D_V$ e $D_{U \cap V}$ sono isomorfismi in tutti i gradi, lo è anche $D_M$.
:::

::: proof
1. *Dividere gli insiemi compatti.* Ogni punto di un compatto $C \subseteq M$ ha un intorno compatto dentro $U$ o dentro $V$, e un numero finito di questi ricopre $C$. Sia $K$ l'intersezione di $C$ con l'unione degli intorni dentro $U$, e $L$ lo stesso per $V$. Allora $C = K \cup L$ con $K \subseteq U$ e $L \subseteq V$ compatti. Quindi al variare delle coppie $(K, L)$ di insiemi compatti $K \subseteq U$ e $L \subseteq V$, gli insiemi $K \cup L$ sono cofinali in $M$, e gli insiemi $K \cap L$ sono cofinali in $U \cap V$.
2. *Una coppia.* Prendi la successione di coomologia del @lem:pdual-relative-mv per $K$ e $L$ in $M$, e usa l'escissione per sostituire $H^k(M \mid K \cap L)$, $H^k(M \mid K)$ e $H^k(M \mid L)$ con $H^k(U \cap V \mid K \cap L)$, $H^k(U \mid K)$ e $H^k(V \mid L)$. Mandala nella successione di omologia con i prodotti cap con $\mu_{K \cap L}$, con $(\mu_K, - \mu_L)$ e con $\mu_{K \cup L}$ (@fig:pdual-mv-induction). I primi due quadrati commutano per naturalità, poiché ogni classe $\mu$ si restringe a quelle degli insiemi più piccoli. Il passo 3 mostra che il terzo quadrato commuta a meno del segno $(-1)^{k+1}$.
3. *Le applicazioni di connessione.* Sia $\varphi$ un $k$-cociclo che si annulla sulle catene in $M \setminus (K \cup L)$. Sia $\varphi_K$ uguale a $\varphi$ sui simplessi che incontrano $K$ e a $0$ sugli altri, e sia $\varphi_L = \varphi_K - \varphi$. Allora $\varphi_L$ si annulla sulle catene in $M \setminus L$, e $\delta \varphi_K = \delta \varphi_L$ si annulla sulle catene in $M \setminus K$ e in $M \setminus L$. Quindi $\delta [\varphi] = [\delta \varphi_K]$. Suddividi (@prop:exc-small-chains) per rappresentare $\mu_{K \cup L}$ con $z = z_1 + z_2 + z_3$, con $z_1$ in $U \setminus L$, $z_2$ in $U \cap V$ e $z_3$ in $V \setminus K$. Questi tre aperti ricoprono $M$. Allora
$$ \varphi \frown z = x - y , \qquad x = \varphi_K \frown (z_1 + z_2) , \quad y = \varphi_L \frown (z_2 + z_3) , $$
poiché $\varphi_K \frown z_3 = 0$ e $\varphi_L \frown z_1 = 0$. Qui $x$ è una catena in $U$ e $y$ una catena in $V$, quindi $\partial [\varphi \frown z] = [\partial x]$. La catena $\partial(z_1 + z_2) = \partial z - \partial z_3$ sta in $M \setminus K$, e $\delta \varphi_K \frown z_1 = 0$, quindi l'@eq:pdual-cap-boundary dà
$$ \partial x = (-1)^{k+1} \, \delta \varphi_K \frown z_2 . $$
La catena $z_2$ sta in $U \cap V$, il suo bordo sta fuori da $K \cap L$, e $z - z_2$ sta in $M \setminus (K \cap L)$. Quindi $z_2$ rappresenta $\mu_{K \cap L}$ in $H_n(U \cap V \mid K \cap L)$, e $\partial D [\varphi] = (-1)^{k+1} D \delta [\varphi]$.
4. *Limiti.* Al crescere di $(K, L)$, le successioni del passo 2 e i prodotti cap sono compatibili. Per le parti 2 e 3 del @lem:pdual-direct-limit e il passo 1, il loro limite è la successione esatta @eq:pdual-hc-mv, mandata nella successione di omologia. Cambia il segno di $D$ in alcuni gradi, in modo che i quadrati commutino, e applica il lemma dei cinque (@prop:exc-five-lemma).
:::

::: figure fig:pdual-mv-induction {fig=g5-pdual-mv-induction width=0.85}
Il passo di Mayer-Vietoris. La varietà è l'unione degli aperti $U$ e $V$, con insiemi compatti $K \subseteq U$ e $L \subseteq V$. La classe fondamentale su $K \cup L$ si spezza in pezzi in $U \setminus L$, in $U \cap V$ e in $V \setminus K$. Il pezzo centrale è la classe su $K \cap L$.
:::

## La dimostrazione

::: proof (Dimostrazione del @thm:pdual-duality)
Fissa l'orientamento di $M$, e dai a ogni sottoinsieme aperto l'orientamento indotto.

1. *Aperti convessi.* Sia $U \subseteq \mathbb{R}^n$ aperto e convesso. L'inviluppo convesso di un compatto $K \subseteq U$ è compatto e sta in $U$, quindi i compatti convessi $C$ sono cofinali. Come per l'@eq:pdual-hc-rn, $H^k(U \mid C; R)$ è $0$ per $k \ne n$, e $H^n(U \mid C; R) \cong R$ per la valutazione sul generatore integrale $g$. Poiché $U$ è contraibile, $H_{n-k}(U; R)$ è $0$ per $k \ne n$ e $R$ per $k = n$, con l'aumentazione. La classe $\mu_C$ è $u \, g$ per un'unità $u$ di $R$. Se $\varphi(g) = 1$, allora $\varepsilon(\varphi \frown \mu_C) = u$ per l'@eq:pdual-cap-top. Quindi $D_U$ manda un generatore in un generatore.
2. *Unioni finite.* Sia $U = U_1 \cup \cdots \cup U_m$ con ogni $U_i$ aperto e convesso in $\mathbb{R}^n$. Usa l'induzione su $m$ e il @lem:pdual-mv con $U_1 \cup \cdots \cup U_{m-1}$ e $U_m$. La loro intersezione è l'unione degli $m - 1$ aperti convessi $U_i \cap U_m$ (@fig:pdual-convex-union).
3. *Aperti di $\mathbb{R}^n$.* Un aperto $U \subseteq \mathbb{R}^n$ è l'unione delle palle aperte, in quantità numerabile, $B_1, B_2, \ldots$ in $U$ con centri e raggi razionali. Sia $W_m = B_1 \cup \cdots \cup B_m$. Allora $D_{W_m}$ è un isomorfismo per il passo 2. Sia $H^k_c$ sia $H_{n-k}$ di $U$ sono i limiti diretti sui $W_m$, e le applicazioni $D$ commutano con le applicazioni del limite. Quindi $D_U$ è un isomorfismo per la parte 2 del @lem:pdual-direct-limit.
4. *Tutte le varietà.* Per la @def:ury-manifold, $M$ ha una base numerabile. Gli insiemi della base che stanno in domini di carte ricoprono $M$, quindi $M$ è l'unione di un numero numerabile di domini di carte $U_1, U_2, \ldots$. Ogni sottoinsieme aperto di $U_i$ è omeomorfo a un aperto di $\mathbb{R}^n$, quindi il passo 3 vale anche per questo. Sia $W_m = U_1 \cup \cdots \cup U_m$. Per induzione e per il @lem:pdual-mv con $W_{m-1}$, $U_m$ e $W_{m-1} \cap U_m$, ogni $D_{W_m}$ è un isomorfismo. Il limite su $m$, come nel passo 3, completa la dimostrazione.
:::

::: figure fig:pdual-convex-union {fig=g5-pdual-convex-union width=0.75}
Passo 2 della dimostrazione. Tre aperti convessi $U_1$, $U_2$, $U_3$ nel piano. L'intersezione di $U_1 \cup U_2$ con $U_3$ è l'unione dei due convessi $U_1 \cap U_3$ e $U_2 \cap U_3$, quindi l'induzione si applica.
:::

## Varietà chiuse

::: theorem thm:pdual-closed (Dualità di Poincaré per varietà chiuse) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $M$ una varietà $n$-dimensionale chiusa orientata su $R$ con classe fondamentale $[M]$. Allora
$$ D \colon H^k(M; R) \to H_{n-k}(M; R) , \qquad D(a) = a \frown [M] , $$ {#eq:pdual-closed}
è un isomorfismo per ogni $k$. Con $R = \mathbb{Z}/2$ questo vale per ogni varietà chiusa.
:::

::: proof
$M$ è il più grande insieme compatto, quindi $H^k_c(M; R) = H^k(M; R)$ e $\mu_M = [M]$. Applica il @thm:pdual-duality. L'ultima affermazione segue dalla @prop:pdual-z2-orientable.
:::

Questo è il teorema che Poincaré enunciò nel 1895. Sul toro, $D$ manda $\alpha$ in $[b]$, $\beta$ in $-[a]$ e la classe di grado $2$ in un punto, come calcolato nella Sezione 11.4. Il caso non compatto dà di più. Se $M$ è connessa, orientata e non compatta, ogni compatto $K$ lascia fuori un punto di $M$, quindi $H^0(M \mid K) = 0$. Allora $H_n(M) \cong H^0_c(M) = 0$ per il @thm:pdual-duality. L'@exr:pdual-noncompact dimostra $H_n(M) = 0$ senza l'orientamento.

::: check chk:pdual-duality
1. Calcola $H^k_c(\mathbb{R}; \mathbb{Z})$ per ogni $k$, e verifica il @thm:pdual-duality per $M = \mathbb{R}$.
2. Sia $M$ una varietà chiusa orientabile di dimensione $3$ con $H_1(M) \cong \mathbb{Z}$. Calcola $H^2(M)$ e $H_2(M)$.
3. Perché $H^k_c(M) = H^k(M)$ non vale per $M = \mathbb{R}^n$ con $k = n$?
:::
