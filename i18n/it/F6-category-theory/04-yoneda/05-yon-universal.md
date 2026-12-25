---
title: Proprietà universali
source: content/F6-category-theory/04-yoneda/05-yon-universal.md
source_hash: "4f0ee796"
translator: agent
reviewed_by: ""
---

I volumi precedenti hanno definito diversi oggetti dicendo quali applicazioni ne escono o vi entrano. Il gruppo libero, l'anello dei polinomi e il prodotto tensoriale ne sono esempi. Ogni definizione era seguita da una dimostrazione che l'oggetto è unico a meno di isomorfismo, e ogni dimostrazione era lo stesso ragionamento. Questa sezione scrive queste definizioni come rappresentazioni e dimostra l'unicità una volta per tutte.

## Elementi universali

Per il lemma di Yoneda, una trasformazione naturale $\operatorname{Hom}(-, A) \Rightarrow F$ è un singolo elemento $a \in F(A)$. La trasformazione $\alpha^a$ manda $f \colon Y \to A$ in $F(f)(a)$. È un isomorfismo esattamente quando ciascuna delle sue componenti è una biiezione, e questa è una proprietà della coppia $(A, a)$.

::: definition def:yon-universal-element (Elemento universale)
Sia $\mathcal{C}$ una categoria localmente piccola e sia $F$ un prefascio su $\mathcal{C}$. Un **elemento universale** di $F$ è una coppia $(A, a)$ formata da un oggetto $A$ e un elemento $a \in F(A)$ tale che per ogni oggetto $Y$ e ogni $y \in F(Y)$ esista esattamente un morfismo $f \colon Y \to A$ con $F(f)(a) = y$. Per un funtore $G \colon \mathcal{C} \to \mathsf{Set}$, un elemento universale è una coppia $(A, a)$ con $a \in G(A)$ tale che per ogni $Y$ e $y \in G(Y)$ esista esattamente un $f \colon A \to Y$ con $G(f)(a) = y$.
:::

::: lean def:yon-universal-element
:::

::: proposition prop:yon-universal (Gli elementi universali sono rappresentazioni)
Sia $F$ un prefascio su una categoria localmente piccola. Una coppia $(A, a)$ è un elemento universale di $F$ esattamente quando $\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$ è un isomorfismo naturale. Quindi le rappresentazioni $(A, \alpha)$ di $F$ corrispondono agli elementi universali, tramite $\alpha \mapsto (A, \alpha_A(1_A))$. Lo stesso vale per un funtore $\mathcal{C} \to \mathsf{Set}$, con $\operatorname{Hom}(A, -)$.
:::

::: proof
L'applicazione $\alpha^a_Y$ manda $f$ in $F(f)(a)$. Quindi $(A, a)$ è universale esattamente quando ogni $\alpha^a_Y$ è una biiezione, cioè quando la trasformazione naturale $\alpha^a$ è un isomorfismo, per il @thm:fnt-componentwise-iso. Per il @thm:yon-lemma, ogni $\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$ è $\alpha^a$ per un unico $a$, cioè $a = \alpha_A(1_A)$. Il caso covariante segue nello stesso modo dal @cor:yon-covariant.
:::

::: lean prop:yon-universal
:::

Quando un teorema afferma che $(A, a)$ è un elemento universale di un dato funtore, diciamo che $A$, insieme a $a$, ha una **proprietà universale**. Gli esempi della @sec:yon-representable sono proprietà universali. Per l'insieme delle parti, $(\{0, 1\}, \{1\})$ è un elemento universale di $\mathcal{P}$: ogni sottoinsieme $T \subseteq Y$ è $f^{-1}(\{1\})$ per esattamente un'applicazione $f \colon Y \to \{0, 1\}$. Per i gruppi, $(\mathbb{Z}, 1)$ è un elemento universale del funtore dimenticante.

## Proprietà universali dei volumi precedenti

Ognuno dei teoremi seguenti è stato dimostrato nel proprio volume. Qui viene letto come elemento universale.

::: example ex:yon-universal (Proprietà universali come rappresentazioni)
1. *Gruppi liberi.* Sia $S$ un insieme. Il funtore $\mathsf{Grp} \to \mathsf{Set}$ che manda $G$ nell'insieme delle applicazioni $S \to G$, e $\psi$ in $f \mapsto \psi \circ f$, ha l'elemento universale $(F(S), \iota)$, con $\iota \colon S \to F(S)$ l'inclusione dei generatori. Questo è il @thm:pres-universal: per ogni applicazione $f \colon S \to G$ esiste esattamente un omomorfismo $\varphi$ con $\varphi \circ \iota = f$.
2. *Anelli dei polinomi.* Sia $R$ un anello commutativo. Il funtore $\mathsf{CRing} \to \mathsf{Set}$, $S \mapsto \operatorname{Hom}(R, S) \times S$, ha l'elemento universale $(R[x], (\iota, x))$, con $\iota \colon R \to R[x]$ l'inclusione delle costanti. Questo è la @prop:pring-universal.
3. *Campi delle frazioni.* Sia $R$ un dominio d'integrità e sia $\mathcal{F}$ la categoria dei campi e degli omomorfismi di anelli. Il funtore $\mathcal{F} \to \mathsf{Set}$ che manda $K$ nell'insieme degli omomorfismi iniettivi $R \to K$ ha l'elemento universale $(\operatorname{Frac} R, a \mapsto a/1)$. Questo è il @thm:idom-universal. Un omomorfismo di campi è iniettivo, quindi il funtore manda un morfismo in un'applicazione tra gli insiemi giusti.
4. *Anelli quoziente.* Sia $I$ un ideale di un anello $R$. Il funtore $\mathsf{Ring} \to \mathsf{Set}$ che manda $S$ nell'insieme degli omomorfismi $\varphi \colon R \to S$ con $I \subseteq \ker \varphi$ ha l'elemento universale $(R/I, \pi)$, con $\pi(a) = a + I$. Questo è la @prop:rquo-universal.
5. *Prodotto tensoriale.* Siano $V$ e $W$ spazi vettoriali su $K$. Il funtore $\mathsf{Vect}_K \to \mathsf{Set}$ che manda $U$ nell'insieme delle applicazioni bilineari $V \times W \to U$ ha l'elemento universale $(V \otimes W, \otimes)$. Questa è la definizione di prodotto tensoriale (@def:tp-tensor-product).
6. *Prodotti di spazi.* Siano $X$ e $Y$ spazi. Il prefascio $Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$ su $\mathsf{Top}$ ha l'elemento universale $(X \times Y, (p_1, p_2))$. Un'applicazione di insiemi $Z \to X \times Y$ è determinata dalle sue due componenti, ed è continua esattamente quando lo sono, per il @thm:spq-product-universal.
7. *Spazi quoziente.* Sia $q \colon X \to Y$ un'applicazione quoziente. Il funtore $\mathsf{Top} \to \mathsf{Set}$ che manda $Z$ nell'insieme delle applicazioni continue $g \colon X \to Z$ che sono costanti su ogni insieme $q^{-1}(y)$ ha l'elemento universale $(Y, q)$. Questo è il @thm:spq-quotient-universal.
:::

Nei punti da 1 a 5 e nel punto 7 il funtore è covariante e i morfismi $f$ escono da $A$. Nel punto 6 è un prefascio e i morfismi $f$ entrano in $A$. La @fig:yon-universal disegna quattro di queste proprietà come un unico triangolo: un'applicazione data $a$, un'applicazione di prova $y$ e l'unico morfismo $f$ con $F(f)(a) = y$, tratteggiato.

::: figure fig:yon-universal {fig=f6-yon-universal width=1.0}
Quattro proprietà universali in una sola figura. In ogni triangolo la freccia in alto è l'elemento universale $a$, la freccia obliqua è un elemento di prova $y$ e la freccia tratteggiata è l'unico morfismo che porta $a$ in $y$. Ogni pannello usa le lettere del proprio volume. Da sinistra a destra: il gruppo libero su $S$ (A3), l'anello quoziente $R/I$ (A4), il prodotto tensoriale $V \otimes W$ (A2) e uno spazio quoziente $Y$ di $X$ (G1). Il programma verifica ciascuna proprietà su dati piccoli. Nel gruppo libero su $s$ e $t$, con $s \mapsto (1\,2)$ e $t \mapsto (1\,2\,3)$ in $S_3$, l'applicazione sulle parole ridotte di lunghezza al massimo $3$ rispetta i prodotti. Per ogni $n \le 6$, un'applicazione $\mathbb{Z}/6 \to \mathbb{Z}/n$ che rispetta $1$, somme e prodotti esiste esattamente quando $n$ divide $6$. Delle $2^{16}$ applicazioni $\mathbb{F}_2^2 \times \mathbb{F}_2^2 \to \mathbb{F}_2$, esattamente $16$ sono bilineari, una per ogni forma lineare su $\mathbb{F}_2^4$. Per ciascuna delle $355$ topologie su un insieme $X$ con quattro punti, sia $q \colon X \to Y$ il quoziente che incolla due punti. Allora $g \mapsto g \circ q$ mette in corrispondenza le applicazioni continue da $Y$ allo spazio di Sierpiński con le applicazioni continue da $X$ che sono costanti sulla coppia incollata.
:::

## Unicità, una volta per tutte

Ciascuno dei volumi precedenti ha dimostrato che il proprio oggetto è unico a meno di isomorfismo. Il lemma di Yoneda fornisce tutte queste dimostrazioni in una volta sola.

::: theorem thm:yon-unique (Gli elementi universali sono unici)
Sia $F$ un prefascio su una categoria localmente piccola e siano $(A, a)$ e $(B, b)$ elementi universali di $F$. Esiste esattamente un morfismo $h \colon A \to B$ con $F(h)(b) = a$, e $h$ è un isomorfismo. Per un funtore $G \colon \mathcal{C} \to \mathsf{Set}$, esiste esattamente un $h \colon A \to B$ con $G(h)(a) = b$, ed è un isomorfismo.
:::

::: proof
Per la @prop:yon-universal, $\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$ e $\alpha^b \colon \operatorname{Hom}(-, B) \Rightarrow F$ sono isomorfismi naturali. Quindi $\gamma = (\alpha^b)^{-1} \circ \alpha^a$ è un isomorfismo naturale da $\operatorname{Hom}(-, A)$ a $\operatorname{Hom}(-, B)$. Per il @cor:yon-iso, $\gamma = \operatorname{Hom}(-, h)$ per un isomorfismo $h \colon A \to B$, con $h = \gamma_A(1_A)$. Allora $\alpha^b_A(h) = \alpha^a_A(1_A)$, il che dice $F(h)(b) = a$. Se anche $h' \colon A \to B$ ha $F(h')(b) = a$, allora $\alpha^b_A(h') = \alpha^b_A(h)$, e $h' = h$ perché $\alpha^b_A$ è iniettiva. Il caso covariante è identico con il @cor:yon-covariant, oppure segue applicando il primo caso a $\mathcal{C}^{\mathrm{op}}$.
:::

::: lean thm:yon-unique
:::

Applicato all'@ex:yon-universal, il teorema afferma quanto segue. Due gruppi liberi su $S$ sono isomorfi per esattamente un isomorfismo che fissa $S$. Due prodotti tensoriali di $V$ e $W$ sono isomorfi per esattamente un'applicazione lineare che manda $v \otimes w$ in $v \otimes' w$, come dice il punto 2 del @thm:tp-universal. Due prodotti di $X$ e $Y$ sono omeomorfi per esattamente un'applicazione che rispetta le proiezioni. Ciascuna di queste era prima una dimostrazione a parte, e ora è una riga.

Il teorema spiega anche perché «il» gruppo libero o «il» prodotto tensoriale sia un nome legittimo. L'oggetto non è unico, ma due scelte qualsiasi sono collegate da un unico isomorfismo preferito, e ogni costruzione fatta a partire da una scelta si trasporta nell'altra lungo di esso.

::: check chk:yon-universal
1. Scrivi l'anello dei polinomi $R[x, y]$ in due variabili come elemento universale di un funtore $\mathsf{CRing} \to \mathsf{Set}$.
2. $(\{0, 1\}, \{0\})$ è anch'esso un elemento universale di $\mathcal{P}$? In caso affermativo, qual è l'isomorfismo $h$ del @thm:yon-unique tra questo e $(\{0, 1\}, \{1\})$?
3. Siano $X$ e $Y$ insiemi. Quale elemento universale di quale prefascio su $\mathsf{Set}$ è il prodotto $X \times Y$ con le sue due proiezioni?
:::
