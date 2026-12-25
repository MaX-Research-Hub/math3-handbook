---
title: Isomorfismi di categorie
source: content/F6-category-theory/03-equivalences/02-eqv-isomorphism.md
source_hash: "2045e972"
translator: agent
reviewed_by: ""
---

Prima viene la nozione stretta di uguaglianza. È la nozione di isomorfismo del Capitolo 1, applicata in $\mathsf{Cat}$.

## La definizione

::: definition def:eqv-isomorphism (Isomorfismo di categorie)
Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ è un **isomorfismo di categorie** quando esiste un funtore $G \colon \mathcal{D} \to \mathcal{C}$ tale che $G \circ F = 1_{\mathcal{C}}$ e $F \circ G = 1_{\mathcal{D}}$. Allora $\mathcal{C}$ e $\mathcal{D}$ sono isomorfe, e scriviamo $\mathcal{C} \cong \mathcal{D}$.
:::

::: lean def:eqv-isomorphism
:::

La definizione ha senso anche per categorie grandi, come $\mathsf{Ab}$, sebbene $\mathsf{Cat}$ contenga solo quelle piccole. Le uguaglianze sono uguaglianze di funtori: $G(F(X)) = X$ per ogni oggetto e $G(F(f)) = f$ per ogni morfismo.

::: proposition prop:eqv-iso-bijective (Gli isomorfismi sono biiettivi)
Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ è un isomorfismo di categorie esattamente quando è una biiezione sugli oggetti ed è pienamente fedele.
:::

::: proof
Se $G$ è un inverso, allora $G$ è un'applicazione inversa di $F$ sugli oggetti, e $f \mapsto F(f)$ ha l'inverso $g \mapsto G(g)$ su ogni insieme Hom. Viceversa, sia $F$ una biiezione sugli oggetti e pienamente fedele. Sia $G$ l'applicazione inversa sugli oggetti. Per $g \colon Y \to Y'$ in $\mathcal{D}$, sia $G(g)$ l'unico morfismo $f \colon G(Y) \to G(Y')$ tale che $F(f) = g$. Allora $F(G(g' \circ g)) = g' \circ g = F(G(g') \circ G(g))$, e $F$ è fedele, quindi $G(g' \circ g) = G(g') \circ G(g)$. Allo stesso modo $G(1_Y) = 1_{G(Y)}$. Quindi $G$ è un funtore, ed entrambi i composti sono identità per costruzione.
:::

::: lean prop:eqv-iso-bijective
:::

## Esempi

::: proposition prop:eqv-ab-zmod (I gruppi abeliani sono $\mathbb{Z}$-moduli)
Le categorie $\mathsf{Ab}$ e $\mathsf{Mod}_{\mathbb{Z}}$ sono isomorfe.
:::

::: proof
Un gruppo abeliano $A$ è un $\mathbb{Z}$-modulo in un solo modo: $n a = a + \dots + a$ con $n$ termini per $n > 0$, $0 a = 0$, e $(-n) a = -(n a)$. Infatti, gli assiomi di un modulo impongono $1 a = a$ e $(m + n) a = m a + n a$, e questi determinano $n a$ per ogni $n$ per induzione. Viceversa, questa moltiplicazione soddisfa gli assiomi; per esempio $n(a + b) = n a + n b$ vale perché $A$ è commutativo. Quindi la regola che manda $A$ in questo modulo è una biiezione dai gruppi abeliani ai $\mathbb{Z}$-moduli, la cui inversa dimentica la moltiplicazione. Un omomorfismo di gruppi $f$ soddisfa $f(n a) = n f(a)$, per induzione su $n$, quindi è $\mathbb{Z}$-lineare. Un'applicazione $\mathbb{Z}$-lineare è un omomorfismo. Quindi gli insiemi Hom sono uguali, e la @prop:eqv-iso-bijective si applica.
:::

::: lean prop:eqv-ab-zmod
:::

::: example ex:eqv-isomorphisms (Altri isomorfismi di categorie)
1. *Azioni.* Per un gruppo $G$, la categoria di funtori $[\mathsf{B}G, \mathsf{Set}]$ è isomorfa alla categoria dei $G$-insiemi e delle applicazioni equivarianti. Un funtore è un'azione (@prop:fnt-actions), e una trasformazione naturale è un'applicazione equivariante (@ex:fnt-functor-categories). Entrambe le corrispondenze sono biiezioni e conservano i composti.
2. *Ordini.* Siano $P$ e $Q$ insiemi parzialmente ordinati. Un funtore tra le loro categorie è un'applicazione monotona. È un isomorfismo di categorie esattamente quando è un isomorfismo di ordini, cioè una biiezione $f$ tale che $x \le y \iff f(x) \le f(y)$. La condizione $\iff$ è la piena fedeltà: un morfismo $f(x) \to f(y)$ esiste solo se esiste $x \to y$.
3. *Opposte.* Per ogni categoria, $(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$: invertire le frecce due volte restituisce gli stessi oggetti, morfismi, sorgenti, destinazioni e composti. Qui l'isomorfismo è l'identità.
4. *Spazi discreti.* La sottocategoria piena di $\mathsf{Top}$ sugli spazi discreti è isomorfa a $\mathsf{Set}$. Un insieme ha esattamente una topologia discreta, e ogni applicazione tra spazi discreti è continua.
:::

## Ciò che un isomorfismo non può fare

Un isomorfismo di categorie è una biiezione sugli oggetti. Quindi conserva il numero degli oggetti, anche dentro ogni classe di oggetti isomorfi. Due oggetti isomorfi $X \ne X'$ vanno in due oggetti isomorfi $F(X) \ne F(X')$.

::: proposition prop:eqv-mat-not-iso (Le matrici e gli spazi non sono isomorfi)
Le categorie $\mathrm{Mat}_K$ e $\mathsf{FinVect}_K$ non sono isomorfe.
:::

::: proof
In $\mathrm{Mat}_K$, due oggetti isomorfi sono uguali, poiché una matrice invertibile è quadrata. In $\mathsf{FinVect}_K$, gli spazi $K$ e $\{(x, x) : x \in K\} \subseteq K^2$ sono diversi ma isomorfi. Un isomorfismo di categorie $F \colon \mathsf{FinVect}_K \to \mathrm{Mat}_K$ li manderebbe in due oggetti diversi di $\mathrm{Mat}_K$, che sono isomorfi per la @prop:fnt-preserves-iso. Questo è impossibile.
:::

::: lean prop:eqv-mat-not-iso
:::

Lo stesso ragionamento mostra che $\mathsf{FinSet}$ non è isomorfa alla sua sottocategoria piena sugli insiemi $\{0, \dots, n - 1\}$. In entrambi i casi la differenza riguarda le copie: una categoria contiene molte copie isomorfe di un oggetto, l'altra ne contiene una sola. La sezione successiva introduce una nozione di uguaglianza che ignora questa differenza.

::: check chk:eqv-isomorphism
1. Il funtore identità di una categoria è un isomorfismo di categorie? Il composto di due isomorfismi di categorie è un isomorfismo?
2. Sia $P$ l'insieme parzialmente ordinato $\{0, 1\}$ con $0 < 1$, e $Q$ l'insieme parzialmente ordinato $\{0, 1\}$ con $1 < 0$. Le loro categorie sono isomorfe?
3. Perché l'inclusione di $\mathsf{Ab}$ in $\mathsf{Grp}$ non è un isomorfismo di categorie, sebbene sia pienamente fedele?
:::
