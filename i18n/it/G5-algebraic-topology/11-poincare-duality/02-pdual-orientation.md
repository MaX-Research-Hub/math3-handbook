---
title: Orientamenti
source: content/G5-algebraic-topology/11-poincare-duality/02-pdual-orientation.md
source_hash: "52974f58"
translator: agent
reviewed_by: ""
---

Un orientamento di una superficie è un verso di rotazione in ogni punto, senza salti da un punto all'altro. Questa sezione lo dice con l'omologia locale, così ha senso per ogni varietà, con o senza struttura differenziabile.

## Orientamenti locali

Da qui in poi, $M$ è una varietà di dimensione $n \ge 1$ (@def:ury-manifold), e $R$ è un anello commutativo con $1$. Per $A \subseteq M$ poni
$$ H_k(M \mid A; R) = H_k(M, M \setminus A; R) , $$
e $H_k(M \mid x; R)$ quando $A = \{ x \}$. Ometti $R$ quando $R = \mathbb{Z}$. Per $A \subseteq B$ l'inclusione di coppie $(M, M \setminus B) \to (M, M \setminus A)$ induce una restrizione $H_k(M \mid B) \to H_k(M \mid A)$. Scrivi $\alpha_x$ per l'immagine di una classe $\alpha$ in $H_n(M \mid x)$.

Per la @prop:exc-manifold-local, $H_n(M \mid x) \cong \mathbb{Z}$ e $H_k(M \mid x) = 0$ per $k \ne n$. In $\mathbb{R}^n$ l'applicazione di bordo è un isomorfismo $H_n(\mathbb{R}^n \mid x) \to \tilde{H}_{n-1}(\mathbb{R}^n \setminus x)$, quindi un generatore è una scelta di generatore di $H_{n-1}$ di una piccola sfera attorno a $x$. Per $n = 2$ è un verso di rotazione attorno a $x$.

::: definition def:pdual-local-orientation (Orientamento locale) {lean="none: the definition uses local homology, which Mathlib does not have"}
Un **orientamento locale** di $M$ in un punto $x$ è un generatore $\mu_x$ del gruppo ciclico infinito $H_n(M \mid x)$.
:::

Per confrontare orientamenti locali in punti vicini, usa le palle. Una palla in $M$ è un insieme aperto $B = h^{-1}(D)$, dove $h \colon U \to h(U)$ è una carta e $D$ è una palla aperta la cui chiusura sta in $h(U)$. Le palle formano una base della topologia di $M$.

::: lemma lem:pdual-convex (Insiemi convessi) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $K$ un sottoinsieme convesso limitato di $\mathbb{R}^n$, e sia $y \in K$. Allora la restrizione $H_k(\mathbb{R}^n \mid K; R) \to H_k(\mathbb{R}^n \mid y; R)$ è un isomorfismo per ogni $k$. Quindi $H_n(\mathbb{R}^n \mid K; R) \cong R$, e gli altri gruppi sono $0$. Lo stesso vale in $M$ per una palla $B$ e un punto $y \in B$.
:::

::: proof
Sia $S$ una sfera centrata in $y$ con $K$ al suo interno. Proietta ogni punto $z \ne y$ lungo la semiretta da $y$ per $z$ fino al punto in cui incontra $S$. Se $z \notin K$, il segmento di questa proiezione non incontra $K$, poiché $K$ è convesso e contiene $y$. Quindi $S$ è un retratto per deformazione di $\mathbb{R}^n \setminus K$ e di $\mathbb{R}^n \setminus y$, e l'inclusione $\mathbb{R}^n \setminus K \to \mathbb{R}^n \setminus y$ induce isomorfismi in omologia. Il lemma dei cinque (@prop:exc-five-lemma), applicato alle successioni delle due coppie, dà la prima affermazione, e la @prop:exc-manifold-local dà i gruppi. Per una palla, l'escissione (@thm:exc-excision) sostituisce $M$ con il dominio $U$ della sua carta, poi $h$ sostituisce $U$ con un insieme aperto di $\mathbb{R}^n$, e quell'insieme con $\mathbb{R}^n$.
:::

Quindi per una palla $B$ ogni generatore $\mu_B$ di $H_n(M \mid B)$ determina un orientamento locale in ogni punto di $B$ (@fig:pdual-local-orientation).

::: figure fig:pdual-local-orientation {fig=g5-pdual-local-orientation width=0.75}
Orientamenti locali di una superficie. Una palla $B$ ha un generatore $\mu_B$ di $H_2(M \mid B)$. Le sue immagini nei punti $x$ e $y$ di $B$ sono gli orientamenti locali $\mu_x$ e $\mu_y$, disegnati come piccole circonferenze con lo stesso verso di rotazione.
:::

::: definition def:pdual-orientation (Orientamento) {lean="none: the definition uses local homology, which Mathlib does not have"}
Un **orientamento omologico** di $M$, o soltanto orientamento, è una funzione $x \mapsto \mu_x$ che assegna un orientamento locale $\mu_x$ a ogni punto $x$ ed è localmente coerente. Questo significa che ogni punto ha una palla $B$ e una classe $\mu_B \in H_n(M \mid B)$ con $(\mu_B)_y = \mu_y$ per ogni $y \in B$. La varietà è orientabile se ha un orientamento, e orientata quando ne hai scelto uno.
:::

Lo spazio $\mathbb{R}^n$ è orientabile. Sia $D_r$ la palla aperta di raggio $r$ centrata in $0$. Per il @lem:pdual-convex le restrizioni $H_n(\mathbb{R}^n \mid D_r) \to H_n(\mathbb{R}^n \mid D_s)$ per $s < r$ sono isomorfismi. Quindi un generatore in $0$ determina generatori compatibili di tutti questi gruppi, e le loro immagini danno gli orientamenti locali. Un sottoinsieme aperto di una varietà orientata è orientato dagli stessi orientamenti locali, per escissione.

## Coefficienti in un anello

Per il teorema dei coefficienti universali per l'omologia (@thm:coh-uct-homology), $H_n(M \mid x; R) \cong \mathbb{Z} \otimes R \cong R$. Un generatore di $R$ come $R$-modulo è un'unità di $R$.

::: definition def:pdual-r-orientation (Orientamento con coefficienti) {lean="none: the definition uses local homology, which Mathlib does not have"}
Un **orientamento con coefficienti in un anello** $R$, o $R$-orientamento, è una funzione $x \mapsto \mu_x$ tale che ogni $\mu_x$ generi $H_n(M \mid x; R)$ come $R$-modulo. Deve anche essere localmente coerente come nella @def:pdual-orientation.
:::

Un orientamento determina un $R$-orientamento, con l'applicazione $\mathbb{Z} \to R$. Per $R = \mathbb{Z}/2$ la condizione sui generatori è vuota, poiché $1$ è l'unica unità.

::: proposition prop:pdual-z2-orientable (Ogni varietà è orientabile su Z/2) {lean="none: the statement uses orientations, which this library has not defined yet"}
Ogni varietà ha esattamente un $\mathbb{Z}/2$-orientamento.
:::

::: proof
Sia $\mu_x$ l'elemento non nullo di $H_n(M \mid x; \mathbb{Z}/2) \cong \mathbb{Z}/2$. Per una palla $B$, il gruppo $H_n(M \mid B; \mathbb{Z}/2)$ è $\mathbb{Z}/2$, e per il @lem:pdual-convex il suo elemento non nullo va in $\mu_y$ per ogni $y \in B$. Quindi $x \mapsto \mu_x$ è localmente coerente. Non c'è altra scelta.
:::

## Il rivestimento doppio degli orientamenti

Sia $\hat{M}$ l'insieme delle coppie $(x, \mu_x)$, dove $x \in M$ e $\mu_x$ è un orientamento locale in $x$, e sia $p(x, \mu_x) = x$. Per una palla $B$ e un generatore $\mu_B$ di $H_n(M \mid B)$ poni
$$ U(\mu_B) = \{ (y, (\mu_B)_y) : y \in B \} . $$
Se $(y, \mu_y)$ sta in $U(\mu_B)$ e in $U(\mu_{B'})$, prendi una palla $B''$ attorno a $y$ dentro $B \cap B'$, e sia $\mu_{B''}$ l'immagine di $\mu_B$. Per il @lem:pdual-convex le classi $\mu_{B''}$ e l'immagine di $\mu_{B'}$ coincidono, poiché tutte e due vanno in $\mu_y$. Quindi $U(\mu_{B''})$ sta in tutti e due gli insiemi, e gli insiemi $U(\mu_B)$ formano una base di una topologia su $\hat{M}$.

::: proposition prop:pdual-orientation-cover (Il rivestimento doppio degli orientamenti) {lean="none: the statement uses orientations, which this library has not defined yet"}
1. L'applicazione $p \colon \hat{M} \to M$ è un rivestimento a due fogli.
2. Dare un orientamento di $M$ è come dare una sezione di $p$, un'applicazione $s \colon M \to \hat{M}$ con $p \circ s = \mathrm{id}$.
3. Sia $M$ connessa. Allora $M$ è orientabile esattamente quando $\hat{M}$ non è connessa, e in quel caso $M$ ha esattamente due orientamenti.
4. Se $M$ è connessa e $\pi_1(M)$ non ha sottogruppi di indice $2$, allora $M$ è orientabile. In particolare ogni varietà semplicemente connessa è orientabile.
:::

::: proof
1. Su una palla $B$, l'insieme $p^{-1}(B)$ è l'unione di $U(\mu_B)$ e $U(-\mu_B)$. Sono disgiunti, poiché $\mu_y \ne -\mu_y$ in $\mathbb{Z}$. L'applicazione $p$ è una biiezione da ognuno dei due su $B$. Manda gli insiemi aperti di base dentro $U(\mu_B)$ sulle palle dentro $B$, quindi è un omeomorfismo su $B$.
2. Una funzione $s(x) = (x, \mu_x)$ è continua in $x$ quando $s$ manda un intorno di $x$ in ogni insieme di base $U(\mu_B)$ che contiene $s(x)$. Questa è la coerenza locale della @def:pdual-orientation.
3. Un orientamento $\mu$ dà i due insiemi aperti disgiunti $s(M)$ e $(-s)(M)$, che ricoprono $\hat{M}$. Viceversa, sia $W \subseteq \hat{M}$ aperto, chiuso e né vuoto né tutto $\hat{M}$. Su una palla $B$, l'insieme $W$ contiene tutto $U(\mu_B)$ o nessuno dei suoi punti, poiché $B$ è connessa. Quindi il numero di punti di $W$ sopra $x$ è localmente costante, quindi costante su $M$. È $1$, poiché $W$ non è né vuoto né $\hat{M}$. Allora $W$ è l'immagine di una sezione. Due orientamenti coincidono su un aperto e sono opposti su un aperto, quindi su una $M$ connessa sono uguali o opposti.
4. Supponi che $M$ non sia orientabile. Allora $\hat{M}$ è connessa per la parte 3, ed è localmente connessa per archi, poiché $p$ è un omeomorfismo locale. Quindi è connessa per archi, e per la @prop:covr-sheets il sottogruppo $p_* \pi_1(\hat{M})$ ha indice $2$ in $\pi_1(M)$.
:::

Quindi $S^n$ è orientabile per $n \ge 2$, e lo è anche $\mathbb{C}P^n$, che è semplicemente connessa (Sezione 11.6). Il nastro di Möbius aperto è l'esempio classico dell'altro caso. Una piccola circonferenza con una freccia, spostata una volta attorno alla circonferenza mediana del nastro, ritorna con il verso di rotazione opposto (@fig:pdual-orientation-cover). Il nastro è una striscia $[0, 1] \times (-1, 1)$ con $(0, t)$ incollato a $(1, -t)$, e l'applicazione $t \mapsto -t$ è una riflessione. Le riflessioni hanno grado $-1$ per la parte 6 del @thm:cell-degree-properties, e questo inverte il verso di rotazione. Quindi i due punti sopra un punto della circonferenza mediana sono uniti da un cammino in $\hat{M}$, e $\hat{M}$ è connessa. La Sezione 11.3 dimostra che $\mathbb{R}P^2$ e la bottiglia di Klein non sono orientabili.

::: figure fig:pdual-orientation-cover {fig=g5-pdual-orientation-cover width=0.85}
Il nastro di Möbius come una striscia le cui estremità sono incollate con un mezzo giro. Un orientamento locale in $x$, spostato lungo la circonferenza mediana, ritorna in $x$ come quello opposto. Quindi il rivestimento doppio degli orientamenti $\hat{M}$ è connesso. È una corona circolare che si avvolge due volte sul nastro.
:::

::: check chk:pdual-orientation
1. Quali sono i due orientamenti locali di $\mathbb{R}$ in un punto $x$? Descrivili con l'applicazione di bordo in $\tilde{H}_0(\mathbb{R} \setminus x)$.
2. Perché ogni varietà con $\pi_1(M) \cong \mathbb{Z}/3$ ha un orientamento?
3. Sia $M$ un'unione disgiunta di due circonferenze. Quanti orientamenti ha $M$, e quante componenti ha $\hat{M}$?
:::
