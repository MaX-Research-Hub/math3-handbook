---
title: La successione di Mayer-Vietoris
source: content/G5-algebraic-topology/07-exact-sequences-excision/05-exc-mayer-vietoris.md
source_hash: "c4da20f2"
translator: agent
reviewed_by: ""
---

La Sezione 7.1 ha spezzato un ciclo di $S^2$ in due pezzi, uno in ogni calotta. La successione di Mayer-Vietoris trasforma questa idea in una successione esatta per ogni spazio che è unione di due insiemi aperti. È l'analogo in omologia del teorema di van Kampen del Capitolo 3, ed è il modo usuale di calcolare l'omologia a mano.

## La successione

::: theorem thm:exc-mayer-vietoris (La successione di Mayer-Vietoris) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
1. Siano $A, B \subseteq X$ sottospazi i cui interni ricoprono $X$. Siano $i \colon A \cap B \to A$, $j \colon A \cap B \to B$, $k \colon A \to X$ e $l \colon B \to X$ le inclusioni. Esistono omomorfismi $\partial \colon H_n(X) \to H_{n-1}(A \cap B)$ tali che la successione
$$ \cdots \to H_n(A \cap B) \xrightarrow{\Phi} H_n(A) \oplus H_n(B) \xrightarrow{\Psi} H_n(X) \xrightarrow{\partial} H_{n-1}(A \cap B) \to \cdots \to H_0(X) \to 0 $$
sia esatta, con $\Phi(x) = (i_* x, -j_* x)$ e $\Psi(y, z) = k_* y + l_* z$. Se $A \cap B$ è non vuoto, lo stesso vale per l'omologia ridotta.
2. Siano $A, B \subseteq X$ con $X = A \cup B$. Supponi che $A$ e $B$ siano retratti per deformazione di insiemi aperti $U$ e $V$, e che $A \cap B$ sia un retratto per deformazione di $U \cap V$. Allora la successione della parte 1 è esatta per $A$ e $B$.
:::

::: proof
1. Sia $\mathcal{U} = \{ A, B \}$. Una catena di $C^{\mathcal{U}}_n(X)$ è una somma $a + b$ di una catena $a$ di $A$ e una catena $b$ di $B$. Quindi la successione
$$ 0 \to C_\bullet(A \cap B) \xrightarrow{x \mapsto (x, -x)} C_\bullet(A) \oplus C_\bullet(B) \xrightarrow{(a, b) \mapsto a + b} C^{\mathcal{U}}_\bullet(X) \to 0 $$
è esatta a destra. Se $a + b = 0$, allora $a = -b$ è una catena sia di $A$ sia di $B$, quindi è una catena di $A \cap B$. Quindi la successione è esatta al centro, ed è esatta a sinistra. Le applicazioni commutano con $\partial$. Per il @thm:exc-long-exact otteniamo una successione esatta lunga, e la @prop:exc-small-chains sostituisce $H^{\mathcal{U}}_n(X)$ con $H_n(X)$. Per l'omologia ridotta, aggiungi le aumentazioni verso $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}$ e $\mathbb{Z}$ in grado $-1$. La riga di questi gruppi è esatta, e vale lo stesso ragionamento.
2. Poiché $A \cup B$ è $X$, anche $U \cup V$ lo è, e gli interni di $U$ e $V$ ricoprono $X$. La parte 1 dà la successione per $U$ e $V$. Le inclusioni di $A$, $B$ e $A \cap B$ sono equivalenze omotopiche, quindi inducono isomorfismi per il @thm:shom-homotopy-invariance. Commutano con $\Phi$ e $\Psi$. Sostituisci ogni gruppo della successione con il gruppo isomorfo corrispondente per $A$, $B$ o $A \cap B$, e la successione resta esatta.
:::

Questa è la **successione di Mayer-Vietoris in omologia**. L'applicazione $\partial$ viene dallo zigzag della @fig:exc-zigzag. Sia $z$ un ciclo di $X$, e scrivilo, dopo averlo suddiviso, come $z = u + v$ con $u$ in $A$ e $v$ in $B$. Allora $\partial [z] = [\partial u]$. La catena $\partial u = -\partial v$ sta in $A \cap B$. Questo è il calcolo della Sezione 7.1. Per $S^n$ con $n \ge 1$, prendi le calotte $U = \{ x_{n+1} > -\frac{1}{2} \}$ e $V = \{ x_{n+1} < \frac{1}{2} \}$ della @fig:exc-opening. Sono contraibili, e $U \cap V$ si retrae per deformazione sull'equatore $S^{n-1}$. Quindi la successione ridotta dà $\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$, una seconda dimostrazione del @thm:exc-spheres.

La parte 2 non richiede insiemi aperti, e si applica ai sottocomplessi. Se $A$ e $B$ sono sottocomplessi di un complesso Delta $X$ con $X = A \cup B$, allora le loro catene simpliciali danno una successione esatta breve come nella dimostrazione, senza suddivisione. Quindi la successione vale anche per l'omologia simpliciale. Prendi $U$ e $V$ come nella parte 2, e sia $\mathcal{U} = \{ U, V \}$. L'applicazione $\theta$ del @thm:shom-simplicial-singular manda le catene simpliciali di $A \cap B$, $A$, $B$ e $X$ in $C_\bullet(U \cap V)$, $C_\bullet(U)$, $C_\bullet(V)$ e $C^{\mathcal{U}}_\bullet(X)$. Per la parte 2 del @thm:exc-long-exact, manda la successione simpliciale in quella singolare, e commuta con $\partial$. È un isomorfismo sui gruppi di $A \cap B$, $A$ e $B$, quindi il lemma dei cinque (@prop:exc-five-lemma) lo rende un isomorfismo anche sui gruppi di $X$. Quindi le due successioni coincidono.

## Superfici da due pezzi

::: example ex:exc-mv-torus (Il toro)
Scrivi $T^2 = S^1 \times S^1$. Sia $U$ il toro $T^2$ privato della circonferenza $S^1 \times \{ -1 \}$ e sia $V$ il toro $T^2$ privato di $S^1 \times \{ 1 \}$ (@fig:exc-mv-torus). Ognuno dei due è il prodotto di $S^1$ per un arco aperto, quindi si retrae per deformazione su una circonferenza $S^1 \times \{ y \}$. Il suo gruppo $H_1$ è $\mathbb{Z}$ per il @thm:shom-hurewicz. L'intersezione $U \cap V$ è il prodotto di $S^1$ per due archi, quindi ha lo stesso tipo omotopico di due circonferenze $\alpha$ e $\beta$. Ognuna delle due è omotopa in $U$ alla circonferenza centrale, e lo stesso vale in $V$. La successione ridotta è
$$ 0 \to H_2(T^2) \to \mathbb{Z}^2 \xrightarrow{\Phi} \mathbb{Z} \oplus \mathbb{Z} \xrightarrow{\Psi} H_1(T^2) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0 , $$
poiché $H_2(U) = H_2(V) = 0$ e $\tilde{H}_0(U) = \tilde{H}_0(V) = 0$. Con le basi $[\alpha], [\beta]$ e le due circonferenze centrali, $\Phi(s, t) = (s + t, -(s + t))$. Il suo nucleo è generato da $(1, -1)$, quindi $H_2(T^2) \cong \mathbb{Z}$. Il suo conucleo è $\mathbb{Z}^2 / \langle (1, -1) \rangle \cong \mathbb{Z}$ e $\tilde{H}_0(U \cap V) \cong \mathbb{Z}$. Quindi $0 \to \mathbb{Z} \to H_1(T^2) \to \mathbb{Z} \to 0$ è esatta. Si scinde poiché $\mathbb{Z}$ è libero, e $H_1(T^2) \cong \mathbb{Z}^2$.
:::

::: figure fig:exc-mv-torus {fig=g5-exc-mv-torus width=0.85}
Il toro come due cilindri. (a) Il cilindro aperto $U$ è il toro meno la sua circonferenza interna, e il cilindro aperto $V$ è il toro meno la sua circonferenza esterna. (b) La loro intersezione $U \cap V$ è formata da due fasce aperte, la metà superiore e la metà inferiore, con le circonferenze centrali $\alpha$ e $\beta$. In ogni cilindro, sia $\alpha$ sia $\beta$ sono omotope alla circonferenza centrale.
:::

Il generatore di $H_2(T^2)$ va in $[\alpha] - [\beta]$. Nello zigzag è un $2$-ciclo $u + v$, dove $u$ è una catena di $U$ con bordo $\alpha - \beta$. L'applicazione $\partial$ manda la classe della circonferenza $z = \{ x \} \times S^1$ in un generatore. Qui $u$ è l'arco di $z$ in $U$ da un punto $p$ di una fascia a un punto $q$ dell'altra, e $\partial u = q - p$.

::: example ex:exc-mv-klein (La bottiglia di Klein)
Taglia $K$ in due nastri di Möbius aperti $U$ e $V$ (@fig:exc-mv-klein). Ogni nastro ha il tipo omotopico della sua circonferenza centrale (@ex:htpy-mobius). L'intersezione $U \cap V$ è una corona circolare aperta con la circonferenza centrale $\gamma$. La circonferenza di bordo di un nastro di Möbius percorre due volte il nastro. Quindi con generatori opportuni, $i_* [\gamma] = 2$ in $H_1(U) \cong \mathbb{Z}$ e $j_* [\gamma] = 2$ in $H_1(V)$. Ora $\Phi(1) = (2, -2)$ è iniettiva, quindi $H_2(K) = 0$. Il suo conucleo è $\mathbb{Z}^2 / \langle (2, -2) \rangle$. Con la base $(1, -1)$ e $(0, 1)$ di $\mathbb{Z}^2$, questo è $\mathbb{Z}/2 \oplus \mathbb{Z}$. Qui $\tilde{H}_0(U \cap V) = 0$, quindi $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$.
:::

::: figure fig:exc-mv-klein {fig=g5-exc-mv-klein width=0.85}
La bottiglia di Klein come due nastri di Möbius. (a) Il quadrato della bottiglia di Klein: i lati sinistro e destro sono incollati direttamente, e quello superiore e quello inferiore sono incollati con un ribaltamento. La fascia $U$ attorno ai lati incollati e la fascia $V$ attorno alla linea verticale centrale sono nastri di Möbius, poiché il ribaltamento gira ognuna delle due. (b) L'intersezione è formata da due strisce verticali, che il ribaltamento unisce in una sola corona circolare. La sua circonferenza centrale $\gamma$ percorre due volte il centro di ogni fascia.
:::

Tutti e due i risultati sono in accordo con i complessi Delta della @prop:shom-torus e della @prop:shom-klein, senza matrici. Lo stesso metodo funziona per ogni spazio $Y$ che si ottiene da uno spazio $X$ attaccando una $2$-cella lungo un laccio $\varphi$. Sia $c$ il centro della cella. Prendi come $U$ lo spazio meno $c$ e come $V$ la cella aperta, come nella dimostrazione del @thm:svk-attach-cell. Allora $U$ si retrae per deformazione su $X$, $V$ è contraibile, e $U \cap V$ è un disco aperto meno il suo centro. Una circonferenza attorno a $c$ è omotopa in $U$ a $\varphi$, quindi va nella classe $[\varphi]$ in $H_1(X)$, per il @thm:shom-hurewicz. Se $H_2(X) = 0$, la successione ridotta dà
$$ 0 \to H_2(Y) \to \mathbb{Z} \xrightarrow{1 \mapsto [\varphi]} H_1(X) \to H_1(Y) \to 0 . $$ {#eq:exc-two-cell}

## Somme wedge

Siano $x_0 \in X$ e $y_0 \in Y$ punti tali che $(X, \{ x_0 \})$ e $(Y, \{ y_0 \})$ siano coppie buone. Allora $(X \sqcup Y, \{ x_0, y_0 \})$ è una coppia buona, e il suo quoziente è la somma wedge $X \vee Y$ (@def:spq-wedge). Per la @prop:exc-good-pair-quotient, la @prop:exc-pair-sequence e la somma diretta delle catene di un'unione disgiunta,
$$ \tilde{H}_n(X \vee Y) \cong H_n(X \sqcup Y, \{ x_0, y_0 \}) \cong H_n(X, x_0) \oplus H_n(Y, y_0) \cong \tilde{H}_n(X) \oplus \tilde{H}_n(Y) . $$ {#eq:exc-wedge}
Per induzione, una somma wedge di $k$ circonferenze ha $H_1 \cong \mathbb{Z}^k$ e $H_n = 0$ per $n \ge 2$, e una somma wedge di sfere di dimensioni $n_1, \dots, n_k$ ha una copia di $\mathbb{Z}$ in ogni grado $n_i$. L'isomorfismo deriva dalle inclusioni di $X$ e $Y$ in $X \vee Y$.

## Le superfici di genere g

Per il @lem:svk-polygon e la @prop:svk-surfaces, la superficie $M_g$ è un bouquet $X$ di $2 g$ circonferenze con una $2$-cella attaccata lungo la parola $w = a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$. Per l'@eq:exc-wedge, $H_1(X)$ è libero sulle lettere e $\tilde{H}_n(X) = 0$ per $n \ne 1$. La classe $[\varphi]$ è l'immagine di $w$ nell'abelianizzazione del gruppo libero, che conta ogni lettera con i segni. Ogni lettera compare una volta con ogni segno, quindi $[\varphi] = 0$, e l'@eq:exc-two-cell dà
$$ H_2(M_g) \cong \mathbb{Z} , \qquad H_1(M_g) \cong \mathbb{Z}^{2 g} . $$
Per $N_h$ la parola è $a_1 a_1 \cdots a_h a_h$, quindi $[\varphi] = 2 (a_1 + \cdots + a_h)$, che non è $0$. Quindi $H_2(N_h) = 0$. Con la base $a_1, \dots, a_{h-1}, a_1 + \cdots + a_h$ di $\mathbb{Z}^h$, il quoziente è
$$ H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
In tutti i casi $H_n = 0$ per $n \ge 3$, per la successione. L'omologia distingue $M_g$ da $N_h$: $H_2$ separa le due famiglie, e $H_1$ dà $g$ e $h$. Questa è la forma omologica della @prop:svk-surfaces, e la parte libera di $H_1$ corrisponde ai numeri di Betti della Sezione 6.7.

## La circonferenza a quattro punti

Sia $S$ la circonferenza a quattro punti della Sezione 1.7, con punti aperti $a$ e $b$, punti chiusi $c$ e $d$, e $a, b < c, d$. Gli intorni minimi di $c$ e $d$ sono $U_c = \{ a, b, c \}$ e $U_d = \{ a, b, d \}$. Ricoprono $S$ e sono aperti, quindi si applica la parte 1 del @thm:exc-mayer-vietoris. In $U_c$ il punto $c$ è l'elemento massimo. L'applicazione costante in $c$ sta sopra l'identità, quindi le due applicazioni sono omotope per il @lem:htpy-finite-order-homotopy, e $U_c$ è contraibile. Lo stesso vale per $U_d$. L'intersezione $U_c \cap U_d = \{ a, b \}$ è formata da due punti aperti, uno spazio discreto. La successione ridotta dà
$$ 0 \to H_1(S) \xrightarrow{\partial} \tilde{H}_0(\{ a, b \}) \cong \mathbb{Z} \to 0 , $$
e $\tilde{H}_n(S) = 0$ per $n \ne 1$. Quindi $S$ ha l'omologia di $S^1$, come promesso nella Sezione 1.7, anche se nessuna applicazione $S \to S^1$ è un'equivalenza omotopica. McCord dimostrò di più [@mccord1966]. Per ogni spazio $T_0$ finito $X$ esiste un complesso simpliciale $\mathcal{K}_X$, i cui simplessi sono le catene di $X$, e un'applicazione $|\mathcal{K}_X| \to X$ che induce isomorfismi su tutti i gruppi di omotopia e su tutti i gruppi di omologia. Per la circonferenza a quattro punti, $\mathcal{K}_S$ è un quadrato (@exr:htpy-mccord).

## Calcoli con la successione

La successione serve anche a controllare i calcoli. Siano $A$ e $B$ sottocomplessi di un complesso simpliciale finito, con $X = A \cup B$. Con le catene simpliciali a coefficienti razionali, tutti i gruppi sono spazi vettoriali su $\mathbb{Q}$, e la successione esatta lunga del @thm:exc-long-exact è una successione esatta di spazi vettoriali. La dimensione del $n$-esimo gruppo di un complesso finito è $c_n - r_n - r_{n+1}$, il numero di Betti $b_n$ della @def:shom-betti. Scrivi $\varphi_n$ per il rango di $\Phi$ in grado $n$. L'esattezza nei tre gruppi attorno a $H_n(X)$ e il @cor:quo-alternating-sum danno
$$ b_n(X) = b_n(A) + b_n(B) - \varphi_n + b_{n-1}(A \cap B) - \varphi_{n-1} . $$ {#eq:exc-mv-ranks}
La somma alternata dei termini $\varphi_n$ si cancella, quindi $\chi(X) = \chi(A) + \chi(B) - \chi(A \cap B)$. Questo segue anche dal conteggio dei simplessi.

::: algorithm alg:exc-subdivide (Suddivisione baricentrica di un complesso simpliciale)
1. In ingresso: un complesso simpliciale $\mathcal{K}$, come elenco di facce massime, ognuna un insieme di vertici
2. elenca tutte le facce di tutte le facce massime, senza ripetizioni; queste sono i vertici di $\operatorname{Sd} \mathcal{K}$
3. per ogni faccia massima $\tau$, elenca le catene $\sigma_0 \subset \sigma_1 \subset \cdots \subset \sigma_d = \tau$ di facce con $\dim \sigma_i = i$
4. restituisci queste catene come facce massime di $\operatorname{Sd} \mathcal{K}$
:::

Una faccia massima di dimensione $d$ ha $(d + 1)!$ catene di questo tipo, una per ogni ordine dei suoi vertici. Per un complesso di dimensione $2$ con $f_0$ vertici, $f_1$ lati e $f_2$ triangoli, la suddivisione ha $f_0 + f_1 + f_2$ vertici, $2 f_1 + 6 f_2$ lati e $6 f_2$ triangoli. Per un singolo triangolo questo dà $7$, $12$ e $6$, come nella @fig:exc-subdivision.

::: algorithm alg:exc-mv (I ranghi di una successione di Mayer-Vietoris)
1. In ingresso: due complessi simpliciali finiti $A$ e $B$, come elenchi di facce massime
2. forma $X = A \cup B$ e $A \cap B$, le facce che stanno in tutti e due
3. calcola i numeri di Betti $b_n$ di $A \cap B$, $A$, $B$ e $X$ dai ranghi delle loro matrici di bordo su $\mathbb{Q}$
4. per ogni $n$, trova una base $z_1, \dots, z_m$ degli $n$-cicli di $A \cap B$ su $\mathbb{Q}$
5. sia $\varphi_n$ il rango dei vettori $(z_i, -z_i)$ insieme ai bordi di $A$ e di $B$, meno il rango di questi bordi
6. prevedi $b_n(X)$ con l'@eq:exc-mv-ranks, confrontalo con il passo 3, e restituisci tutti i numeri
:::

Il pacchetto `examples/G5/mayervietoris` segue tutti e due gli algoritmi. La sua funzione `Subdivide` dà $25$, $60$ e $36$ simplessi per la seconda suddivisione di un triangolo. La sua funzione `Sequence` spezza il toro con $7$ vertici (@fig:cw-triangulation) nella stella di un vertice e nel resto. La Sezione 6.3 mostra che per il toro servono almeno $7$ vertici. Il programma trova i numeri di Betti $1$, $2$ e $1$ a partire dai pezzi.

La stella $A$ di un vertice è un esagono tagliato in $6$ triangoli, un disco. Il resto $B$ è il toro meno un disco aperto, che ha il tipo omotopico di $S^1 \vee S^1$. Si incontrano nel link del vertice, un ciclo di $6$ lati. La sua classe va in $0$ in $H_1(B)$, poiché è la parola di bordo $a b a^{-1} b^{-1}$, quindi $\varphi_1 = 0$.

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | $b_n(X)$ con l'@eq:exc-mv-ranks |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $2$ | $0$ | $0 + 2 - 0 + 1 - 1 = 2$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 0 = 1$ |

::: check chk:exc-mayer-vietoris
1. Copri $S^1$ con due archi aperti che si incontrano in due archi. Che cosa dà la successione ridotta per $H_1(S^1)$?
2. Il piano proiettivo è un punto con una $1$-cella e una $2$-cella, attaccata lungo il laccio $a a$. Che cosa dà l'@eq:exc-two-cell?
3. Qual è l'omologia di $S^1 \vee S^2$?
:::
