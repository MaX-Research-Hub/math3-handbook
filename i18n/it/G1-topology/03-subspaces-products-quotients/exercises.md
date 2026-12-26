---
title: Esercizi
source: content/G1-topology/03-subspaces-products-quotients/exercises.md
source_hash: "09762733"
translator: agent
reviewed_by: ""
---

::: exercise exr:spq-subspace-examples {level=1}
1. Dimostra che $\mathbb{Z}$, come sottospazio di $\mathbb{R}$, ha la topologia discreta.
2. Sia $A = [0, 1] \cup \{ 2 \}$, un sottospazio di $\mathbb{R}$. Dimostra che $\{ 2 \}$ e $[0, 1]$ sono tutti e due aperti e chiusi in $A$. $\{ 1 \}$ è aperto in $A$?
:::

::: exercise exr:spq-open-subspace {level=1}
Sia $B \subseteq A \subseteq X$ con $A$ aperto in $X$. Dimostra che $B$ è aperto in $A$ esattamente quando $B$ è aperto in $X$. Mostra con un esempio che questo non vale quando $A$ non è aperto.
:::

::: exercise exr:spq-three-factors {level=1}
1. Descrivi gli aperti della base del prodotto $X \times Y \times Z$ di tre spazi.
2. Dimostra che $(x, y, z) \mapsto ((x, y), z)$ è un omeomorfismo da $X \times Y \times Z$ su $(X \times Y) \times Z$.
:::

::: exercise exr:spq-edge-words {level=1}
Per un quadrato con una parola sui lati, nel numero $V - E + F$ il termine $V$ conta le classi di vertici, $E$ conta le coppie di lati incollati e i lati liberi, e la faccia è una, $F = 1$.

1. Trova $V$ e $V - E + F$ per i quattro quadrati della @fig:spq-gluing-words.
2. Disegna il quadrato con la parola $a a^{-1} b b^{-1}$ e trova $V - E + F$. Incolla i lati $a$, come se chiudessi una cerniera lampo, e poi i lati $b$. Che superficie ottieni?
:::

::: exercise exr:spq-product-closure {level=2}
Dimostra la @prop:spq-product-closure. Prima dimostra che un punto $x$ appartiene alla chiusura di un insieme $S$ esattamente quando ogni intorno aperto della base di $x$ incontra $S$.
:::

::: exercise exr:spq-subspace-of-subspace {level=2}
Sia $B \subseteq A \subseteq X$. Dimostra che la topologia di $B$ come sottospazio del sottospazio $A$ coincide con la topologia di $B$ come sottospazio di $X$. Usa la proprietà universale del @thm:spq-subspace-universal, oppure le intersezioni degli insiemi aperti.
:::

::: exercise exr:spq-hausdorff-product {level=2}
Chiama uno spazio di Hausdorff quando due punti distinti hanno intorni aperti disgiunti. Il Capitolo 5 studia questi spazi.

1. Dimostra che un sottospazio di uno spazio di Hausdorff è di Hausdorff.
2. Dimostra che un prodotto di spazi di Hausdorff è di Hausdorff.
3. Dimostra che $X$ è di Hausdorff esattamente quando la diagonale $\{ (x, x) : x \in X \}$ è chiusa in $X \times X$.
:::

::: exercise exr:spq-r-mod-q {level=2}
Il gruppo $\mathbb{Q}$ agisce su $\mathbb{R}$ per traslazioni, e $\mathbb{R}/\mathbb{Q}$ è l'insieme delle classi laterali $x + \mathbb{Q}$. Dimostra che gli unici insiemi aperti di $\mathbb{R}/\mathbb{Q}$ sono $\varnothing$ e l'intero spazio. Usa il fatto che $\mathbb{Q}$ è denso in $\mathbb{R}$.
:::

::: exercise exr:spq-cone-suspension {level=2}
1. Dimostra che il cono $C S^1$ è omeomorfo al disco chiuso $D^2$, con l'applicazione $(p, t) \mapsto (1 - t) p$.
2. Dimostra che la sospensione $S S^1$ è omeomorfa alla sfera $S^2$.
:::

::: exercise exr:spq-translations {level=2}
Sia $G$ un gruppo topologico.

1. Dimostra che le traslazioni a destra $x \mapsto x g$ e l'inversione $x \mapsto x^{-1}$ sono omeomorfismi di $G$.
2. Dimostra che la chiusura di un sottogruppo $H$ è un sottogruppo. Usa l'applicazione $(x, y) \mapsto x y^{-1}$ e la @prop:spq-product-closure.
:::

::: exercise exr:spq-lean {level=2 lean=true}
In Lean con Mathlib, il prodotto di una famiglia di spazi `X : ι → Type*` è il tipo `∀ i, X i` con la topologia prodotto. Il quoziente di un tipo rispetto a una relazione `r` è `Quot r` con la topologia quoziente. Dimostra questi due fatti, uno per ognuna delle due proprietà universali:

1. Un'applicazione `f : Z → ∀ i, X i` è continua esattamente quando ogni applicazione `fun z => f z i` è continua.
2. L'applicazione `Quot.mk r : X → Quot r` è continua.
:::

::: lean exr:spq-lean
:::

::: exercise exr:spq-quotient-universal {level=3}
Dimostra il @thm:spq-quotient-universal. Per l'ultima parte usa la prima due volte, una con $f$ e $g$ e una con $g$ e $f$.
:::

::: exercise exr:spq-box-fails {level=3}
Sia $x_k = (1/k, 1/k, 1/k, \dots)$ in $\mathbb{R}^\omega$.

1. Dimostra che $x_k \to 0$ nella topologia prodotto. Più in generale, dimostra che una successione converge nella topologia prodotto esattamente quando converge in ogni coordinata.
2. Dimostra che $(x_k)$ non converge a $0$ nella topologia box, e che in questa topologia non ha limite.
:::

::: exercise exr:spq-projective-plane {level=3}
Sia $D^2$ il disco unitario chiuso, con $x \sim -x$ per $x$ sulla circonferenza del bordo e nessun altro incollamento. Dimostra che $D^2/{\sim}$ è omeomorfo a $\mathbb{R}P^2$. Usa l'applicazione $(u, v) \mapsto (u, v, \sqrt{1 - u^2 - v^2})$ da $D^2$ sulla semisfera superiore di $S^2$. Poi spiega perché $D^2/{\sim}$ è il quadrato con la parola $a b a b$.
:::

::: exercise exr:spq-closed-subgroup {level=3}
Sia $H$ un sottogruppo di un gruppo topologico $G$.

1. Dimostra che l'insieme $R = \{ (x, y) \in G \times G : x^{-1} y \in H \}$ è chiuso quando $H$ è chiuso.
2. Sia $q \colon G \to G/H$ l'applicazione quoziente. Dimostra che $q \times q \colon G \times G \to G/H \times G/H$ è un'applicazione aperta.
3. Deducine che due punti distinti di $G/H$ hanno intorni aperti disgiunti quando $H$ è chiuso.
:::

::: exercise exr:spq-two-origins {level=4 source=munkres2000}
Uno spazio è localmente euclideo di dimensione $n$ quando ogni punto ha un intorno aperto omeomorfo a $\mathbb{R}^n$. Le varietà sono definite come spazi di Hausdorff con una base numerabile che sono localmente euclidei.

1. Dimostra che la retta con due origini $L$ è localmente euclidea di dimensione $1$ e ha una base numerabile.
2. Dimostra che $L$ non è di Hausdorff, quindi non è una varietà.
3. Dimostra che le due applicazioni $\mathbb{R} \to L$ che mandano $x$ in $q(x, 1)$ e in $q(x, 2)$ sono continue, coincidono sull'insieme denso $\mathbb{R} \setminus \{ 0 \}$, e differiscono in $0$. Perché questo non può accadere per applicazioni in uno spazio di Hausdorff?
:::

::: exercise exr:spq-tychonoff {level=4 source=tychonoff1930}
Nel 1930 Tychonoff studiò i prodotti $I^S$ di copie di $I = [0, 1]$, una per ogni elemento di un insieme $S$, con la topologia in cui un aperto della base vincola un numero finito di coordinate. Questa è la topologia prodotto.

1. Dimostra che una successione $(f_k)$ di punti di $I^S$, cioè di applicazioni $S \to I$, converge a $f$ nella topologia prodotto esattamente quando $f_k(s) \to f(s)$ per ogni $s \in S$.
2. Sia $S = I$. Dimostra che l'insieme delle applicazioni continue $I \to I$ non è chiuso in $I^I$: trova applicazioni continue $f_k$ che convergono punto per punto a un'applicazione non continua.
3. Dimostra che con la topologia box su $I^{\mathbb{N}}$ la successione $f_k(n) = 1/k$ non ha limite, anche se converge punto per punto. Perché questo rende la topologia prodotto la topologia della convergenza punto per punto?
:::
