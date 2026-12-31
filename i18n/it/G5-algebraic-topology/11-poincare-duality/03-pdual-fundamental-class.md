---
title: La classe fondamentale
source: content/G5-algebraic-topology/11-poincare-duality/03-pdual-fundamental-class.md
source_hash: "c86b9776"
translator: agent
reviewed_by: ""
---

Un orientamento è una famiglia di classi locali, una in ogni punto. Su una varietà chiusa questa sezione le incolla in un'unica classe $[M] \in H_n(M)$. Lo strumento è un lemma sugli insiemi compatti, dimostrato per Mayer-Vietoris e per induzione.

## Famiglie coerenti

Sia $A \subseteq M$ e sia $s$ una funzione che assegna a ogni $x \in A$ un elemento $s(x) \in H_n(M \mid x; R)$. La funzione $s$ è coerente su $A$ se per ogni $x \in A$ esistono una palla $B$ e una classe $s_B \in H_n(M \mid B; R)$ tali che $(s_B)_y = s(y)$ per ogni $y \in A \cap B$. Un $R$-orientamento è una famiglia coerente su $M$ i cui valori sono generatori.

Due famiglie coerenti $s$ e $t$ su $A$ coincidono su un insieme aperto e chiuso in $A$. Infatti vicino a $x$ tutte e due vengono da classi $s_B$ e $t_B$ di un'unica palla $B$. Per il @lem:pdual-convex la classe $s_B - t_B$ è $0$ esattamente quando la sua immagine in $x$ è $0$. Quindi $s = t$ su tutto $A \cap B$ oppure in nessun punto. Su un insieme connesso $A$, due famiglie coerenti che coincidono in un punto coincidono dappertutto.

Ogni classe $\alpha \in H_n(M \mid A; R)$ determina la famiglia $x \mapsto \alpha_x$ su $A$, e questa famiglia è coerente. Per vederlo, sia $z$ una catena che rappresenta $\alpha$. Il bordo $\partial z$ è una catena in $M \setminus A$. L'unione $|\partial z|$ delle immagini dei suoi simplessi è compatta e non incontra $A$. Per $x \in A$ prendi una palla $B$ intorno a $x$ che non incontra $|\partial z|$. Allora $z$ è un ciclo relativo di $(M, M \setminus B)$ e la sua classe $\beta$ soddisfa $\beta_y = \alpha_y$ per $y \in A \cap B$, poiché tutte e due sono la classe di $z$ in $H_n(M \mid y; R)$.

## La successione di Mayer-Vietoris di due insiemi chiusi

L'induzione riguarda unioni di insiemi chiusi. Richiede una successione di Mayer-Vietoris per i gruppi $H_k(M \mid A)$.

::: lemma lem:pdual-relative-mv (Mayer-Vietoris per coppie) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Siano $A$ e $B$ sottoinsiemi chiusi di uno spazio $X$. Esiste una successione esatta lunga
$$ \begin{gathered} \cdots \to H_{k+1}(X \mid A \cap B) \to H_k(X \mid A \cup B) \xrightarrow{\Phi} H_k(X \mid A) \oplus H_k(X \mid B) \\ \xrightarrow{\Psi} H_k(X \mid A \cap B) \to H_{k-1}(X \mid A \cup B) \to \cdots \end{gathered} $$ {#eq:pdual-relative-mv}
con $\Phi(\alpha) = (\alpha|_A, \alpha|_B)$ e $\Psi(\beta, \gamma) = \beta|_{A \cap B} - \gamma|_{A \cap B}$, dove le applicazioni sono restrizioni. Lo stesso vale con coefficienti in $R$. In coomologia esiste una successione esatta lunga
$$ \cdots \to H^k(X \mid A \cap B; R) \to H^k(X \mid A; R) \oplus H^k(X \mid B; R) \to H^k(X \mid A \cup B; R) \xrightarrow{\delta} H^{k+1}(X \mid A \cap B; R) \to \cdots $$
con le applicazioni $\varphi \mapsto (\varphi, \varphi)$ e $(\varphi, \psi) \mapsto \varphi - \psi$ sulle cocatene, dove $H^k(X \mid A; R) = H^k(X, X \setminus A; R)$.
:::

::: proof
Siano $U = X \setminus A$ e $V = X \setminus B$. Questi sono aperti, $U \cup V = X \setminus (A \cap B)$ e $U \cap V = X \setminus (A \cup B)$. La successione
$$ 0 \to C_\bullet(X) / C_\bullet(U \cap V) \to C_\bullet(X) / C_\bullet(U) \oplus C_\bullet(X) / C_\bullet(V) \to C_\bullet(X) / (C_\bullet(U) + C_\bullet(V)) \to 0 , $$
con le applicazioni $x \mapsto (x, x)$ e $(y, z) \mapsto y - z$, è esatta. Una catena che sta in $U$ e in $V$ sta in $U \cap V$, poiché un simplesso che sta in $U$ e in $V$ sta in $U \cap V$. Se $y - z = u + v$ con $u$ in $U$ e $v$ in $V$, allora $(y, z)$ è la classe di $(y - u, z + v)$, le cui due componenti sono uguali. Per la @prop:exc-small-chains e il lemma dei cinque, il complesso di destra ha l'omologia di $(X, U \cup V)$. La successione esatta lunga del @thm:exc-long-exact dà l'@eq:pdual-relative-mv.

Tutti e tre i quozienti sono liberi, e hanno per basi i simplessi che non stanno in $U \cap V$, quelli che non stanno in $U$ o in $V$, e quelli che non stanno in nessuno dei due. Quindi la successione resta esatta dopo $\otimes R$ e, per la parte 2 del @lem:coh-dual, dopo $\operatorname{Hom}(\cdot, R)$. Per il @cor:coh-quasi-iso il complesso di destra ha la stessa omologia e coomologia a coefficienti di $C_\bullet(X, U \cup V)$. Questo dà le altre due successioni.
:::

## Insiemi compatti

::: lemma lem:pdual-compact (Classi su insiemi compatti) {lean="none: the statement uses relative homology, which Mathlib does not have"}
Sia $A$ un sottoinsieme compatto della varietà $n$-dimensionale $M$.

1. $H_k(M \mid A; R) = 0$ per $k > n$.
2. Una classe $\alpha \in H_n(M \mid A; R)$ con $\alpha_x = 0$ per ogni $x \in A$ è $0$.
3. Per ogni famiglia coerente $s$ su $M$ esiste una classe $\alpha \in H_n(M \mid A; R)$ con $\alpha_x = s(x)$ per ogni $x \in A$. Per la parte 2 è unica.
:::

::: proof
La dimostrazione ha quattro passi.

1. *Unioni.* Siano $A$ e $B$ compatti e supponi che il lemma valga per $A$, $B$ e $A \cap B$. Nell'@eq:pdual-relative-mv, i gruppi di $A$, $B$ e $A \cap B$ si annullano nei gradi maggiori di $n$, e quindi anche quelli di $A \cup B$. In grado $n$, $H_{n+1}(M \mid A \cap B; R) = 0$, quindi $\Phi$ è iniettiva. Se $\alpha_x = 0$ per ogni $x \in A \cup B$, allora $\alpha|_A = 0$ e $\alpha|_B = 0$ per la parte 2, quindi $\alpha = 0$. Per la parte 3 prendi le classi $\alpha_A$ e $\alpha_B$ di $s$. Tutte le immagini di $\Psi(\alpha_A, \alpha_B)$ nei punti di $A \cap B$ sono $s(x) - s(x) = 0$, quindi $\Psi(\alpha_A, \alpha_B) = 0$. L'esattezza dà un $\alpha$ con $\Phi(\alpha) = (\alpha_A, \alpha_B)$, e allora $\alpha_x = s(x)$ su $A \cup B$.
2. *Insiemi convessi.* Sia $M = W$ un sottoinsieme aperto di $\mathbb{R}^n$ e sia $A = K$ compatto e convesso. Per l'escissione $H_k(W \mid K) \cong H_k(\mathbb{R}^n \mid K)$, e il @lem:pdual-convex dà le parti 1 e 2. Per la parte 3 scegli $y \in K$ e prendi $\alpha$ con $\alpha_y = s(y)$. Le famiglie $x \mapsto \alpha_x$ e $s$ coincidono in $y$, e $K$ è connesso, quindi coincidono su $K$. Per il passo 1 e per induzione su $m$, il lemma vale per $K_1 \cup \cdots \cup K_m$ con tutti i $K_i$ compatti e convessi. L'intersezione di $K_1 \cup \cdots \cup K_{m-1}$ con $K_m$ è l'unione degli $m - 1$ insiemi compatti convessi $K_i \cap K_m$.
3. *Insiemi compatti di un aperto W di R^n.* Sia $\alpha \in H_k(W \mid A; R)$ con $k > n$, oppure con $k = n$ e tutte le $\alpha_x = 0$. Rappresenta $\alpha$ con una catena $z$. Ricopri $A$ con un numero finito di palle chiuse $D_1, \ldots, D_m$ in $W$ con centri $a_i \in A$ che non incontrano $|\partial z|$, e poni $K = D_1 \cup \cdots \cup D_m$. Allora $z$ definisce $\alpha_K \in H_k(W \mid K; R)$ con $\alpha_K|_A = \alpha$. Se $k > n$, allora $\alpha_K = 0$ per il passo 2. Se $k = n$, l'immagine di $\alpha_K$ in $H_n(W \mid D_i; R)$ va in $\alpha_{a_i} = 0$, quindi è $0$ per il @lem:pdual-convex. Quindi $(\alpha_K)_y = 0$ per ogni $y \in K$, e $\alpha_K = 0$ per il passo 2. In tutti e due i casi $\alpha = 0$. Per la parte 3, ricopri $A$ con un $K$ di questo tipo, prendi la classe del passo 2 per $K$ e restringila ad $A$.
4. *Il caso generale.* Ogni $x \in A$ ha una carta $h \colon U \to \mathbb{R}^n$ e una palla chiusa intorno a $h(x)$ in $h(U)$. Un numero finito dei loro interni ricopre $A$. Quindi $A = A_1 \cup \cdots \cup A_m$, con ogni $A_i$ compatto e contenuto nel dominio $U_i$ di una carta. Per un compatto $C \subseteq U_i$, l'escissione dà $H_k(U_i \mid C) \cong H_k(M \mid C)$, in modo compatibile con le restrizioni ai punti. Quindi il passo 3 vale per $C$. L'insieme $(A_1 \cup \cdots \cup A_{i-1}) \cap A_i$ è un sottoinsieme compatto di $U_i$, e il passo 1 con induzione su $i$ completa la dimostrazione.
:::

## Il gruppo di omologia di grado massimo

::: theorem thm:pdual-top-homology (L'omologia di grado massimo di una varietà chiusa) {lean="none: the statement uses local homology, which Mathlib does not have"}
Sia $M$ una varietà chiusa connessa di dimensione $n$.

1. Se $M$ è orientabile, l'applicazione $H_n(M) \to H_n(M \mid x)$ è un isomorfismo per ogni $x$, e $H_n(M) \cong \mathbb{Z}$.
2. Se $M$ non è orientabile, allora $H_n(M) = 0$.
3. $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$, e $H_k(M; R) = 0$ per ogni $k > n$.
:::

::: proof
Prendi $A = M$ nel @lem:pdual-compact, così che $H_k(M \mid M; R) = H_k(M; R)$. Per le parti 2 e 3, $\alpha \mapsto (x \mapsto \alpha_x)$ è un isomorfismo da $H_n(M; R)$ al gruppo delle famiglie coerenti su $M$. La parte 1 dà l'annullamento sopra $n$.

Sia $s$ una famiglia coerente con $R = \mathbb{Z}$. Vicino a ogni punto $s(x) = c \, \mu_x$ con $\mu_x$ un generatore e $c \ge 0$, e $c$ è localmente costante, quindi è costante su $M$. Se $c > 0$, allora $s / c$ è un orientamento. Quindi se $M$ non è orientabile, $s = 0$. Se $\mu$ è un orientamento, allora $s / c$ è $\mu$ oppure $- \mu$ per la parte 3 della @prop:pdual-orientation-cover. Quindi le famiglie sono i multipli di $\mu$, e il valore in $x$ le determina. Con $R = \mathbb{Z}/2$ una famiglia coerente è localmente costante, quindi è $0$ oppure la famiglia della @prop:pdual-z2-orientable.
:::

Per la @prop:shom-rp2 e la parte 3 della @prop:cell-surfaces, $H_2 = 0$ per $\mathbb{R}P^2$, la bottiglia di Klein e ogni superficie $N_h$. Quindi queste superfici non sono orientabili. Le superfici $M_g$ hanno $H_2 \cong \mathbb{Z}$, quindi sono orientabili.

## La classe fondamentale

::: definition def:pdual-fundamental-class (Classe fondamentale) {lean="none: the definition uses local homology, which Mathlib does not have"}
Sia $M$ una varietà chiusa con un $R$-orientamento $\mu$. La **classe fondamentale** di $M$ è l'unica classe $[M] \in H_n(M; R)$ con $[M]_x = \mu_x$ per ogni $x \in M$.
:::

Esiste ed è unica per il @lem:pdual-compact con $A = M$. Più in generale, per un compatto $A \subseteq M$ in una qualsiasi varietà orientata, scrivi $\mu_A$ per l'unica classe in $H_n(M \mid A; R)$ con $(\mu_A)_x = \mu_x$ su $A$. Per $A \subseteq B$ la classe $\mu_B$ si restringe a $\mu_A$.

::: theorem thm:pdual-fundamental-class (Classi fondamentali) {lean="none: the statement uses the fundamental class, which this library has not defined yet"}
Sia $M$ una varietà chiusa.

1. Se $M$ è connessa e orientabile, la classe fondamentale di ogni orientamento genera $H_n(M) \cong \mathbb{Z}$, e questo dà una biiezione dai due orientamenti ai due generatori.
2. Ogni varietà chiusa ha una classe fondamentale $[M] \in H_n(M; \mathbb{Z}/2)$. Se $M$ è connessa, è l'elemento non nullo di $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$.
3. Se $M$ è orientata con componenti $M_1, \ldots, M_r$, allora $[M] = [M_1] + \cdots + [M_r]$, con le classi portate in $H_n(M)$.
:::

::: proof
1. La classe $[M]$ va nel generatore $\mu_x$ con l'isomorfismo $H_n(M) \to H_n(M \mid x)$ del @thm:pdual-top-homology. Viceversa un generatore $g$ dà la famiglia $x \mapsto g_x$, i cui valori sono generatori, quindi è un orientamento con $[M] = g$.
2. Questa è la @prop:pdual-z2-orientable con la parte 3 del @thm:pdual-top-homology.
3. La somma ha immagine $\mu_x$ in ogni punto $x$, poiché le classi delle altre componenti stanno in $M \setminus x$. L'unicità dà l'uguaglianza.
:::

## Superfici

Sia $\mathcal{K}$ una triangolazione di una superficie chiusa connessa $M$ come nella Sezione 11.1. Supponi che i triangoli siano orientati in modo che $\Sigma = \sum_t t$ sia un ciclo. Sia $x$ un punto interno di un triangolo $t$. Gli altri triangoli stanno in $M \setminus x$, quindi l'immagine di $\Sigma$ in $H_2(M \mid x)$ è la classe di $t$. Per il @lem:exc-simplex-pair e per l'escissione questa classe è un generatore. Quindi $[\Sigma] \ne 0$, e $M$ è orientabile per la parte 2 del @thm:pdual-top-homology. Poiché $M$ è connessa, la dimostrazione di quel teorema scrive $[\Sigma] = c \, \mu$ per un orientamento $\mu$ e un intero $c \ge 0$. Il valore di $[\Sigma]$ in $x$ è un generatore, quindi $c = 1$. Quindi $[\Sigma]$ genera $H_2(M)$, e $[\Sigma] = [M]$ per l'orientamento che definisce.

Viceversa, supponi che $M$ sia orientata. Per il @thm:shom-simplicial-singular, $[M]$ è la classe di un ciclo simpliciale $\sum_t c_t \, t$. In un punto interno di $t$ la sua immagine è $c_t$ volte un generatore, quindi $c_t = \pm 1$. Quindi puoi orientare i triangoli di $\mathcal{K}$ come nella parte 3 della @prop:pdual-dual-surface esattamente quando $M$ è orientabile. Per il toro come complesso Delta questo dà $[T] = [\sigma - \tau]$, come nella @prop:cup-torus, e per $M_g$ dà la classe $[X_w]$ della @prop:cell-surfaces. Senza un orientamento, ogni lato sta lo stesso in due triangoli, quindi $\sum_t t$ è un ciclo modulo $2$. È la classe fondamentale in $H_2(M; \mathbb{Z}/2)$.

::: algorithm alg:pdual-orient (Orientare i triangoli di una superficie)
1. In ingresso: i triangoli di una superficie triangolata chiusa e connessa
2. assegna al primo triangolo il segno $+1$ con i suoi vertici in ordine crescente, e mettilo in una coda
3. prendi un triangolo $t$ dalla coda; per ogni lato $e$ di $t$ e per l'altro triangolo $u$ su $e$, il segno di $u$ deve soddisfare $[\partial u : e] = - [\partial t : e]$
4. se $u$ non ha ancora un segno, assegnaglielo e mettilo in coda; se ha l'altro segno, restituisci «non orientabile»
5. quando la coda è vuota, restituisci i segni $\varepsilon_t$ e il ciclo $\sum_t \varepsilon_t \, t$
:::

Il segno del primo triangolo determina tutti gli altri, quindi un conflitto nel passo 4 significa che non esiste nessun orientamento. La funzione `FundamentalClass` del pacchetto `duality` esegue questo algoritmo e controlla che il risultato sia un ciclo. Sul toro con $7$ vertici dà $7$ triangoli per ogni segno. Su $\mathbb{R}P^2$ con $6$ vertici incontra un conflitto.

::: check chk:pdual-fundamental-class
1. Perché ogni sottoinsieme aperto di una varietà orientabile è orientabile, mentre una varietà chiusa con $H_n(M) = 0$ non è orientabile?
2. Trova $[S^2]$ per il bordo del tetraedro $[0, 1, 2, 3]$ come somma dei suoi quattro triangoli con i segni.
3. Lo spazio $\mathbb{R}P^3$ è orientabile? Usa la @prop:cell-rpn.
:::
