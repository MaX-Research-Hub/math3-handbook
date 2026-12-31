---
title: L'alternativa di Tarski
source: content/G17-geometric-group-theory/07-amenability/04-amen-tarski.md
source_hash: "6db7badf"
translator: agent
reviewed_by: ""
---

Se un gruppo non ha una misura invariante, allora qualcosa deve impedirlo. Tarski dimostrò che esiste un solo ostacolo, una decomposizione paradossale. Ci arriviamo con le monete della Sezione 7.1.

## Un lemma sulle nozze

Siano $X$ e $Y$ insiemi, e ogni $x \in X$ abbia un insieme di vicini $N(x) \subseteq Y$. Per $K \subseteq X$ sia $N(K)$ l'unione degli insiemi $N(x)$ con $x \in K$. Se ogni $x$ vuole due vicini per sé, allora la condizione $|N(K)| \geq 2|K|$ è necessaria per ogni $K$ finito. Il lemma dice che è anche sufficiente, come nella @fig:amen-marriage.

::: lemma lem:amen-marriage (Due partner per ognuno)
Siano tutti gli insiemi $N(x)$ finiti, e sia $|N(K)| \geq 2|K|$ per ogni $K \subseteq X$ finito. Allora esistono due applicazioni iniettive $\alpha, \beta \colon X \to Y$ con immagini disgiunte e con $\alpha(x), \beta(x) \in N(x)$ per ogni $x$.
:::

::: figure fig:amen-marriage {fig=g17-amen-marriage width=0.8}
Il lemma per un insieme finito. Ogni punto in alto, dei quattro, ha un insieme finito di vicini in basso. I punti $x_1, x_2, x_3$ hanno in tutto sette vicini, e $7 \geq 6$. Le linee spesse assegnano due partner a ogni punto, e nessun punto in basso è usato due volte.
:::

::: proof
*Un partner.* Dimostriamo prima questo: se $|N(K)| \geq |K|$ per ogni $K \subseteq X$ finito, allora esiste un'applicazione iniettiva $\alpha$ con $\alpha(x) \in N(x)$. Per $X$ finito questo è un teorema di Hall, e lo dimostriamo per induzione su $|X|$. Il caso $|X| \leq 1$ è chiaro.

Supponi dapprima che $|N(K)| > |K|$ per ogni $K \neq X$ non vuoto. Scegli un $x \in X$ e $\alpha(x) \in N(x)$, e togli $\alpha(x)$ da tutti gli altri insiemi di vicini. La condizione vale ancora per $X \setminus \{ x \}$, e usiamo l'induzione.

Altrimenti esiste un insieme non vuoto $K \neq X$ con $|N(K)| = |K|$. Per induzione c'è un'applicazione $\alpha$ da $K$ in $N(K)$. Per $L \subseteq X \setminus K$ si ha
$$ |N(L) \setminus N(K)| = |N(L \cup K)| - |N(K)| \geq |L| + |K| - |K| = |L| . $$
Quindi $X \setminus K$ con gli insiemi $N(x) \setminus N(K)$ soddisfa la condizione, e per induzione ha un'applicazione in $Y \setminus N(K)$. Le due applicazioni insieme sono iniettive.

*Insiemi infiniti.* Il prodotto $\Pi$ degli spazi discreti finiti $N(x)$ è compatto (@thm:tych-tychonoff). I suoi punti sono le applicazioni $\alpha$ con $\alpha(x) \in N(x)$. Per ogni $K \subseteq X$ finito, quelle che sono iniettive su $K$ formano un insieme chiuso $\Pi_K$, che non è vuoto per il caso finito. Poiché $\Pi_{K \cup L} \subseteq \Pi_K \cap \Pi_L$, un numero finito di questi insiemi ha un punto in comune. Quindi tutti ne hanno uno, ed è iniettivo su $X$.

*Due partner.* Usa la prima parte per $X \times \{ 1, 2 \}$ con $N(x, i) = N(x)$. Un insieme finito $K'$ di queste coppie sta sopra un insieme $K \subseteq X$ con $|K'| \leq 2|K| \leq |N(K)| = |N(K')|$. L'applicazione iniettiva per le coppie dà $\alpha$ e $\beta$.
:::

## Due monete per ognuno

::: theorem thm:amen-two-to-one (Spostare le monete)
Sia $G$ un gruppo finitamente generato con la metrica delle parole di $S$. Allora $G$ non è amenabile esattamente quando esistono un numero $k$ e un'applicazione $\varphi \colon G \to G$ con $d(y, \varphi(y)) \leq k$ per ogni $y$ che assume ogni valore almeno due volte.
:::

::: proof
*Non amenabile dà un'applicazione.* Sia $h = h(G, S) > 0$. Per il @lem:amen-thick ogni $F$ finito non vuoto soddisfa $|N_1(F)| \geq (1 + h/|S|) |F|$. Usiamo questa disuguaglianza per $F$, $N_1(F)$, $N_2(F)$ e così via, e otteniamo $|N_k(F)| \geq (1 + h/|S|)^k |F|$. Scegli $k$ con $(1 + h/|S|)^k \geq 2$. L'insieme dei punti a distanza al più $k$ da $x$ è finito, e lo prendiamo come $N(x)$. Allora $N(F) = N_k(F)$ ha almeno $2|F|$ punti per ogni $F$ finito non vuoto. Siano $\alpha$ e $\beta$ le applicazioni del @lem:amen-marriage per $X = Y = G$. Poni $\varphi(\alpha(x)) = \varphi(\beta(x)) = x$, e $\varphi(y) = y$ per tutti i punti $y$ che non stanno in nessuna delle due immagini.

*Un'applicazione dà un bordo.* Sia $\varphi$ come nel teorema, e sia $F$ finito e non vuoto. L'insieme $\varphi^{-1}(F)$ ha almeno $2|F|$ punti, e sta in $N_k(F)$. Quindi $|N_k(F) \setminus F| \geq |F|$, e il @lem:amen-thick dà $|\partial F| \geq |F| / b(k)$. Quindi $h(G, S) \geq 1/b(k) > 0$.
:::

::: example ex:amen-two-to-one (Il gruppo libero)
In $F_2$ sia $\varphi(1) = 1$, e sia $\varphi(y)$ la parola ridotta $y$ senza l'ultima lettera. Ogni punto si muove di al più $1$. Una parola $x \neq 1$ è il valore per le tre parole più lunghe $xs$, e $1$ è il valore per cinque parole. La @fig:amen-two-to-one evidenzia due frecce verso ogni vertice. Quindi $F_2$ non è amenabile, e la dimostrazione dà $h \geq 1/b(1) = \frac15$. Il valore esatto è $2$.
:::

::: figure fig:amen-two-to-one {fig=g17-amen-two-to-one width=0.8}
L'applicazione che toglie l'ultima lettera. Una freccia va da $y$ a $\varphi(y)$. Per ogni vertice due frecce in arrivo sono spesse, e queste bastano per il teorema.
:::

## Gruppi paradossali

::: definition def:amen-paradoxical (Gruppo paradossale)
Un **gruppo paradossale** è un gruppo $G$ con sottoinsiemi a due a due disgiunti $A_1, \dots, A_m, B_1, \dots, B_n$ ed elementi $g_1, \dots, g_m, h_1, \dots, h_n$ tali che
$$ G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n . $$ {#eq:amen-paradox}
Gli insiemi $A_i$ e $B_j$ sono i *pezzi*, e ce ne sono $m + n$.
:::

Questa è la @def:riem-paradoxical per l'azione di $G$ su se stesso a sinistra. I pezzi possono non coprire $G$, e i pezzi spostati possono sovrapporsi.

::: example ex:amen-pieces (Quattro pezzi)
Per una lettera $s$ sia $W(s)$ l'insieme delle parole ridotte in $F_2$ che iniziano con $s$. I quattro insiemi $W(a)$, $W(a^{-1})$, $W(b)$ e $W(b^{-1})$ sono disgiunti. Una parola ridotta $w$ che non inizia con $a$ è $a \cdot a^{-1}w$, e $a^{-1}w$ è ridotta. Quindi
$$ F_2 = W(a) \cup a \, W(a^{-1}) = W(b) \cup b \, W(b^{-1}) , $$
e $F_2$ è paradossale con quattro pezzi (@fig:amen-pieces). La parola $1$ non sta in nessun pezzo.
:::

::: figure fig:amen-pieces {fig=g17-amen-pieces width=1.0}
Quattro pezzi di $F_2$. A sinistra i quattro insiemi $W(s)$ sono i quattro rami dell'albero. A destra i due rami orizzontali coprono il gruppo dopo che $a$ ha spostato $W(a^{-1})$: il ramo spostato è tutto ciò che non inizia con $a$.
:::

::: theorem thm:amen-tarski (Tarski)
Un gruppo non è amenabile esattamente quando è paradossale.
:::

::: proof
*Un gruppo paradossale non è amenabile.* Supponi che valga l'@eq:amen-paradox, e sia $\mu$ una misura invariante. Allora $1 = \mu(G) \leq \sum \mu(g_iA_i) = \sum \mu(A_i)$, e allo stesso modo $1 \leq \sum \mu(B_j)$. I pezzi sono disgiunti, quindi $2 \leq \sum \mu(A_i) + \sum \mu(B_j) \leq \mu(G) = 1$, una contraddizione.

*Gruppi finitamente generati.* Sia $G$ finitamente generato e non amenabile, e siano $\varphi$ e $k$ come nel @thm:amen-two-to-one. Per ogni $x$ scegli due punti distinti $\alpha(x)$ e $\beta(x)$ tali che $\varphi(\alpha(x)) = \varphi(\beta(x)) = x$. Allora $\alpha(x) = xw$ con $w \in B(k)$. Il fattore $w$ sta a destra, ma i pezzi si devono spostare da sinistra. Quindi prendiamo gli inversi. Per $w \in B(k)$ sia
$$ A_w = \{ \alpha(x)^{-1} : x \in G, \ \alpha(x) = xw \} , \qquad B_w = \{ \beta(x)^{-1} : x \in G, \ \beta(x) = xw \} . $$
L'applicazione $\varphi$ ricostruisce $x$ da $\alpha(x)$ oppure da $\beta(x)$. Quindi $\alpha$ e $\beta$ sono iniettive, e $\alpha(x) = \beta(x')$ darebbe $x = x'$, e questo è escluso. Quindi tutti questi insiemi sono a due a due disgiunti. Da $\alpha(x)^{-1} = w^{-1}x^{-1}$ ricaviamo $wA_w = \{ x^{-1} : \alpha(x) = xw \}$. A ogni $x$ corrisponde un solo $w$, quindi gli insiemi $wA_w$ con $w \in B(k)$ coprono $G$. Lo stesso vale per gli insiemi $wB_w$.

*Tutti i gruppi.* Sia $G$ non amenabile. Per la @prop:amen-local esiste un sottogruppo finitamente generato $H$ che non è amenabile. Quindi $H$ è paradossale, con pezzi $A_i, B_j \subseteq H$. Scegli un insieme $R$ con un elemento in ogni classe laterale $Hx$. Allora ogni elemento di $G$ è $yr$ con $y \in H$ e $r \in R$ unici. Quindi gli insiemi $A_iR$ e $B_jR$ sono disgiunti. Gli insiemi $g_iA_iR$ coprono $HR = G$, e lo stesso vale per gli insiemi $h_jB_jR$.
:::

Quindi per ogni gruppo esiste esattamente una di due cose: una misura che tutti gli elementi conservano, oppure un insieme finito di pezzi che fa due gruppi da uno. La @prop:riem-paradox-no-measure ha mostrato che le due cose si escludono a vicenda. La novità è che in mezzo non c'è niente.

::: check chk:amen-tarski
1. Sia $\varphi$ un'applicazione su $\mathbb{Z}$ con $|\varphi(y) - y| \leq k$. Dimostra direttamente che qualche valore è assunto al più una volta.
2. Nel lemma sia $X = \{ 1, 2, 3, \dots \}$, sia $N(1) = Y$ infinito, e gli insiemi $N(x)$ per $x \geq 2$ siano coppie disgiunte che coprono $Y$. Quale ipotesi non vale? La conclusione è vera?
3. Quanti pezzi dà al più la dimostrazione del @thm:amen-tarski per un'applicazione con costante $k$?
:::
