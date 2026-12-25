---
title: Soluzioni
source: content/F6-category-theory/01-categories/solutions.md
source_hash: "4e02708d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cat-opening
1. $\varphi(ab) = \varphi(a)\varphi(b) = (1\,2)(1\,2\,3)$. Moltiplicando da destra a sinistra, come in A3, si ottiene $1 \mapsto 2 \mapsto 1$, $2 \mapsto 3 \mapsto 3$ e $3 \mapsto 1 \mapsto 2$, quindi $\varphi(ab) = (2\,3)$.
2. $\Phi(x^3 + 2x) = 27 + 6 = 33 = 5$ in $\mathbb{Z}/7$.
3. $2 \vee 3 = 6$, e i $c$ con $2 \le c$ e $3 \le c$ sono $6$ e $12$. Entrambi soddisfano $6 \le c$.
:::

::: answer chk:cat-definition
1. L'applicazione identità di $\mathbb{Z}/3$. È un omomorfismo, poiché manda $a + b$ in $a + b$.
2. Esattamente quando $g \circ f = 1_X$.
3. No. Hanno gli stessi valori, ma le loro destinazioni $\{0\}$ e $\{0, 1\}$ sono diversi, quindi sono morfismi differenti.
:::

::: answer chk:cat-small
1. I divisori $1, 2, 4, 8$ formano una catena, quindi c'è un morfismo $d \to e$ per ogni coppia $d \le e$: $4 + 3 + 2 + 1 = 10$ morfismi.
2. C'è un morfismo da $2$ a $0$, la matrice vuota $0 \times 2$. Una matrice $3 \times 2$ va da $2$ a $3$.
3. No. Ha due identità e i due morfismi $x \to y$ e $y \to x$, quindi $4$ morfismi, mentre $\mathsf{2}$ ne ha $3$. I suoi due oggetti sono isomorfi, quelli di $\mathsf{2}$ no.
4. $1 \circ 1 = 1$, e $1 \circ 0 = 0 \circ 1 = 0 \circ 0 = 0$.
:::

::: answer chk:cat-isomorphisms
1. Gli elementi invertibili di $(\mathbb{Z}/6, \cdot)$: $1$ e $5$, poiché $5 \cdot 5 = 25 = 1$.
2. In $\mathsf{Set}$, sì: è una biiezione con inversa $x \mapsto \sqrt[3]{x}$. In $\mathsf{Top}$, sì: la radice cubica è continua, quindi l'applicazione è un omeomorfismo. In $\mathsf{Vect}_{\mathbb{R}}$ la questione non sorge: l'applicazione non è lineare, quindi non è un morfismo.
3. Sia $f(n) = n + 1$ e $g(n) = \max(n - 1, 0)$. Allora $g \circ f = 1_{\mathbb{N}}$, ma $(f \circ g)(0) = 1$.
:::

::: answer chk:cat-mono-epi
1. In una categoria sottile ogni morfismo è mono ed epi, quindi $2 \to 4$ lo è in entrambi i sensi. Non è scisso: una retrazione o una sezione sarebbe un morfismo $4 \to 2$, e $4$ non divide $2$.
2. Sì. La dimostrazione del @thm:cat-epi-ring funziona: un omomorfismo di anelli $f$ da $\mathbb{Z}[\tfrac12]$ soddisfa $f(1/2^k) = f(2)^{-k}$, quindi è determinato dai suoi valori su $\mathbb{Z}$.
3. L'inclusione $\varnothing \to \{0\}$.
:::

::: answer chk:cat-constructions
1. «$f \circ g$ è un epimorfismo, quindi $f$ è un epimorfismo.» È vero: da $a \circ f = b \circ f$ si ottiene $a \circ f \circ g = b \circ f \circ g$, quindi $a = b$.
2. $3 \cdot 6 = 18$, uno per ogni coppia formada da un morfismo di $\mathsf{2}$ e un morfismo di $\mathsf{3}$.
3. I divisori di $6$: gli oggetti $1$, $2$, $3$ e $6$, ciascuno con il suo unico morfismo verso $6$.
:::

::: answer chk:cat-size
1. Sì. Gli aperti di $\mathbb{R}$ sono elementi dell'insieme delle parti di $\mathbb{R}$, quindi formano un insieme.
2. Sì. $\mathsf{B}M$ ha un solo oggetto, per ogni monoide $M$.
3. Le applicazioni lineari $V \to W$ formano un sottoinsieme dell'insieme delle funzioni $V \to W$.
:::

## Esercizi

::: solution exr:cat-divisors-of-6
Ci sono $9$ morfismi: le identità di $1, 2, 3, 6$, e $1 \to 2$, $1 \to 3$, $1 \to 6$, $2 \to 6$, $3 \to 6$. I composti che non coinvolgono un'identità sono
$$ (2 \to 6) \circ (1 \to 2) = (1 \to 6), \qquad (3 \to 6) \circ (1 \to 3) = (1 \to 6) . $$
Tutti gli altri composti contengono un'identità e sono determinati dalle leggi dell'identità. Il quadrato con vertici $1, 2, 3, 6$ commuta. Non può non commutare, poiché la categoria è sottile ed entrambi i cammini sono morfismi $1 \to 6$.
:::

::: solution exr:cat-n-plus-isos
Un isomorfismo di $\mathsf{B}M$ è un elemento invertibile di $M$. In $(\mathbb{N}, +)$ solo $0$ ha un inverso, poiché $m + n = 0$ impone $m = n = 0$. In $(\mathbb{Z}, +)$ ogni elemento è invertibile. In $(\mathbb{Z}, \cdot)$ lo sono solo $1$ e $-1$. Quindi solo $\mathsf{B}(\mathbb{Z}, +)$ è un gruppoide.
:::

::: solution exr:cat-two-objects
Gli unici composti stanno dentro $\mathcal{C}(a, a)$ e dentro $\mathcal{C}(b, b)$, e ciascuno è un monoide rispetto alla composizione. Viceversa, due monoidi $M$ e $N$ danno una tale categoria con $\mathcal{C}(a, a) = M$ e $\mathcal{C}(b, b) = N$. Quindi le categorie sono le coppie di monoidi, disegnate ciascuna come $\mathsf{B}M$ e $\mathsf{B}N$ affiancati. Una è un gruppoide esattamente quando $M$ e $N$ sono gruppi. Ha esattamente due morfismi esattamente quando $M$ e $N$ sono banali, e allora è la categoria discreta su $\{a, b\}$.
:::

::: solution exr:cat-opposite-poset
L'opposta ha gli stessi oggetti, e un morfismo $x \to y$ dell'opposta è un morfismo $y \to x$ di $P$. Ce n'è uno esattamente quando $y \le x$, cioè $x \ge y$. Entrambe le categorie sono sottili, quindi composti e identità coincidono. L'opposta di $\mathsf{2}$ è la categoria di $1 < 0$, che ha la stessa forma di $\mathsf{2}$, con i nomi degli oggetti scambiati.
:::

::: solution exr:cat-one-sided-identity
Prendi $f = 1_X$. L'ipotesi dà $e \circ 1_X = 1_X$. La legge dell'identità per $1_X$ dà $e \circ 1_X = e$. Quindi $e = 1_X$.
:::

::: solution exr:cat-left-right-inverse
$g = g \circ 1_Y = g \circ (f \circ h) = (g \circ f) \circ h = 1_X \circ h = h$. Quindi $g$ soddisfa sia $g \circ f = 1_X$ sia $f \circ g = 1_Y$, ed è un inverso di $f$.
:::

::: solution exr:cat-mono-ring
Se $m \colon A \to B$ è iniettiva e $m \circ g = m \circ h$, allora $g(w) = h(w)$ per ogni $w$, quindi $g = h$. Viceversa, sia $m$ un monomorfismo e $a \neq a'$ in $A$. Per la proprietà universale dell'anello dei polinomi (@prop:pring-universal) esistono omomorfismi di anelli $g, h \colon \mathbb{Z}[t] \to A$ con $g(t) = a$ e $h(t) = a'$, e $g \neq h$. Se $m(a) = m(a')$, allora $m \circ g$ e $m \circ h$ sono omomorfismi di anelli $\mathbb{Z}[t] \to B$ che mandano $t$ nello stesso elemento. Per l'unicità nella stessa proprietà sono uguali, e poiché $m$ è un monomorfismo, $g = h$, il che è falso. Quindi $m(a) \neq m(a')$. La dimostrazione usa il fatto che un omomorfismo di anelli da $\mathbb{Z}[t]$ è determinato dall'immagine di $t$, e che ogni immagine è possibile. Ciò vale anche quando $A$ non è commutativa, poiché gli interi commutano con ogni elemento.
:::

::: solution exr:cat-epi-set
Se $e \colon X \to Y$ è suriettiva e $g \circ e = h \circ e$, allora ogni $y$ è $e(x)$ per un certo $x$, quindi $g(y) = g(e(x)) = h(e(x)) = h(y)$. Se $e$ non raggiunge $y_0$, sia $g \colon Y \to \{0, 1\}$ uguale a $1$ in $y_0$ e a $0$ altrove, e sia $h$ l'applicazione costante $0$. Allora $g \circ e = h \circ e = 0$, ma $g \neq h$. In $\mathsf{FinSet}$ la stessa dimostrazione funziona quando $X$ e $Y$ sono finiti, perché l'oggetto test $\{0, 1\}$ è finito, quindi $g$ e $h$ sono morfismi di $\mathsf{FinSet}$.
:::

::: solution exr:cat-gaussian
Un omomorfismo di anelli suriettivo si cancella a destra, come una funzione suriettiva. Per l'inclusione $\iota \colon \mathbb{Z} \to \mathbb{Z}[i]$, sia $g$ l'identità di $\mathbb{Z}[i]$ e sia $h$ la coniugazione complessa, $h(a + bi) = a - bi$. Entrambi sono omomorfismi di anelli, coincidono su $\mathbb{Z}$, e $g(i) \neq h(i)$. Quindi $\iota$ non è un epimorfismo. La differenza con $\mathbb{Z} \to \mathbb{Q}$ è che $1/n$ è determinato da $n$ come suo inverso, mentre $i$ è determinato da $\mathbb{Z}$ solo a meno della scelta di una radice quadrata di $-1$.
:::

::: solution exr:cat-split-ab
1. Sia $e \colon V \to W$ lineare e suriettiva. Scegli una base $(w_j)$ di $W$ e vettori $v_j$ con $e(v_j) = w_j$. L'applicazione lineare $s$ con $s(w_j) = v_j$ soddisfa $e \circ s = 1_W$, poiché entrambi i membri coincidono su una base.
2. L'inclusione è iniettiva, quindi è un monomorfismo. Una retrazione sarebbe un omomorfismo $r \colon \mathbb{Q} \to \mathbb{Z}$ con $r(1) = 1$. Ma $r(1) = 2^k r(1/2^k)$ è divisibile per $2^k$ per ogni $k$, quindi $r(1) = 0$.
3. Il quoziente $\mathbb{Z} \to \mathbb{Z}/2$. Una sezione sarebbe un omomorfismo $s \colon \mathbb{Z}/2 \to \mathbb{Z}$ con $s(1) \neq 0$, ma $2s(1) = s(0) = 0$ impone $s(1) = 0$.
:::

::: solution exr:cat-fields-initial
Un omomorfismo di anelli $\mathbb{Z} \to R$ deve mandare $1$ in $1$, quindi manda $n$ in $n \cdot 1$, e questa applicazione è un omomorfismo di anelli. Quindi ce n'è esattamente uno, e $\mathbb{Z}$ è iniziale in $\mathsf{Ring}$. Supponiamo che un campo $F$ sia iniziale nella categoria dei campi. Allora esistono omomorfismi $F \to \mathbb{Q}$ e $F \to \mathbb{F}_2$. Un omomorfismo di campi è iniettivo, e $p \cdot 1 = 0$ vale nella sorgente esattamente quando vale nella destinazione. Quindi $F$ avrebbe caratteristica $0$ e caratteristica $2$, il che è impossibile. Nei campi di caratteristica $p$, il campo primo $\mathbb{F}_p$ è iniziale: ogni tale campo contiene una copia di esso, e un omomorfismo da $\mathbb{F}_p$ è determinato da $1 \mapsto 1$.
:::

::: solution exr:cat-monoids-three
Indica con $G$ il gruppo degli elementi invertibili.

1. $G$ ha $3$ elementi: il gruppo $\mathbb{Z}/3$.
2. $G = \{1, a\}$ con $a^2 = 1$, e $b$ non è invertibile. Allora $ab$ e $ba$ non sono invertibili, quindi sono uguali a $b$, e $b^2 = b$. Questo è $\mathbb{Z}/2$ con uno zero $b$ aggiunto.
3. $G = \{1\}$, e $\{a, b\}$ è chiuso rispetto al prodotto. Allora $\{a, b\}$ è un semigruppo di ordine $2$. Ce ne sono cinque a meno di isomorfismo, e ciascuno dà un monoide aggiungendo $1$. Sono il gruppo $\mathbb{Z}/2$ (con la sua unità, non $1$); la catena con $a^2 = a$, $b^2 = b$ e $ab = ba = b$; i prodotti $xy = x$; i prodotti $xy = y$; e il semigruppo nullo con $a^2 = ab = ba = b^2 = b$.

Nei casi 2 e 3 non si può avere $ab = 1$, perché allora $a$ sarebbe invertibile: in un monoide finito un elemento con un inverso unilaterale è invertibile. Nel caso 2 con $G = \{1, a\}$, il prodotto $b^2$ non può essere $1$ né $a$. Questo dà $1 + 1 + 5 = 7$ monoidi, il numero che `Monoids(3)` trova. I semigruppi $xy = x$ e $xy = y$ non sono isomorfi, benché ciascuno sia l'opposto dell'altro. `Monoids(4)` trova $35$ monoidi di ordine $4$.
:::

::: solution exr:cat-lean-iso-mono
Componi entrambi i membri di `w` con `inv f` a destra e semplifica con `IsIso.hom_inv_id` e la legge di associatività:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  simpa using congrArg (· ≫ inv f) w
```

Il termine `congrArg (· ≫ inv f) w` ha tipo `(g ≫ f) ≫ inv f = (h ≫ f) ≫ inv f`, e `simp` riscrive ogni membro in `g` e in `h`. Nella notazione del libro, `w` dice $f \circ g = f \circ h$. Quindi l'enunciato è la prima legge della @def:cat-mono-epi: un isomorfismo è un monomorfismo.
:::

::: solution exr:cat-mono-divisible
1. In $\mathsf{Grp}$: se $m$ è iniettiva si cancella a sinistra, come in $\mathsf{Set}$. Se $m(x) = m(x')$, siano $g, h \colon \mathbb{Z} \to X$ dati da $g(n) = x^n$ e $h(n) = x'^n$, che sono omomorfismi. Allora $m \circ g$ e $m \circ h$ mandano entrambi $n$ in $m(x)^n$, quindi sono uguali, e $g = h$, dunque $x = g(1) = h(1) = x'$. In $\mathsf{Top}$: usa lo spazio di un punto $T$ e le applicazioni costanti $g$, $h$ di valori $x$ e $x'$, che sono continue; $m \circ g = m \circ h$ dà $g = h$ e $x = x'$.
2. Per $q \in \mathbb{Q}$ e $n \ge 1$, $x = q/n$ soddisfa $nx = q$. La classe di $q/n$ fa lo stesso in $\mathbb{Q}/\mathbb{Z}$. Se $\varphi \colon D \to E$ e $d = \varphi(y)$, scegli $x$ con $nx = y$; allora $n\varphi(x) = d$.
3. Sia $D$ divisibile e siano $g, h \colon D \to \mathbb{Q}$ con $\pi \circ g = \pi \circ h$. Allora $g - h$ è un omomorfismo $D \to \mathbb{Q}$ a valori in $\mathbb{Z}$. La sua immagine è un sottogruppo divisibile di $\mathbb{Z}$. Un $k \in \mathbb{Z}$ non nullo non è $2|k| \cdot x$ per alcun intero $x$, quindi l'unico sottogruppo divisibile di $\mathbb{Z}$ è $0$. Quindi $g = h$. L'applicazione $\pi$ non è iniettiva, poiché $\pi(1) = \pi(0)$. Il punto 1 non vale perché l'oggetto test $\mathbb{Z}$ non è divisibile, quindi non appartiene alla categoria.
:::

::: solution exr:cat-epi-dense
Sia $C$ la chiusura di $e(X)$. Sia $Z$ il quoziente di due copie $Y_1 \sqcup Y_2$ di $Y$ in cui le due copie di ogni punto di $C$ sono identificate, e siano $i_1, i_2 \colon Y \to Z$ le due inclusioni, che sono continue.

$Z$ è di Hausdorff. Due punti di $Z$ che provengono da punti diversi $y \neq y'$ di $Y$ hanno intorni aperti disgiunti $U \ni y$ e $V \ni y'$ in $Y$. Le immagini di $U_1 \sqcup U_2$ e $V_1 \sqcup V_2$ sono aperte in $Z$, poiché le loro controimmagini sono aperte, e sono disgiunte. Le due copie $y_1$ e $y_2$ di un punto $y \notin C$ appartengono alle immagini di $(Y \setminus C)_1$ e $(Y \setminus C)_2$. Queste sono aperte, poiché $C$ è chiusa, e sono disgiunte.

Ora $i_1 \circ e = i_2 \circ e$, poiché $e(X) \subseteq C$. Poiché $e$ è un epimorfismo di $\mathsf{Haus}$, $i_1 = i_2$. Ma $i_1(y) \neq i_2(y)$ per $y \notin C$. Quindi $C = Y$, e $e(X)$ è denso.
:::

::: solution exr:cat-localization
L'applicazione è iniettiva, poiché $a/1 = 0$ nel campo dei quozienti solo quando $a = 0$. Quindi è un monomorfismo per il metodo dell'@exr:cat-mono-ring, che funziona in $\mathsf{CRing}$ con l'anello test $\mathbb{Z}[t]$. Siano $f, g \colon S^{-1}R \to T$ che coincidono sull'immagine di $R$. Per $s \in S$, $f(s/1) f(1/s) = 1$, quindi $f(s/1)$ è invertibile con inverso $f(1/s)$, e analogamente per $g$. Poiché $f(s/1) = g(s/1)$ e gli inversi sono unici, $f(1/s) = g(1/s)$. Allora $f(a/s) = f(a/1) f(1/s) = g(a/1) g(1/s) = g(a/s)$. Quindi l'applicazione è un epimorfismo. È un isomorfismo esattamente quando è suriettiva, cioè quando ogni $1/s$ appartiene a $R$, quindi quando ogni elemento di $S$ è un'unità di $R$.
:::

::: solution exr:cat-slice-iso
1. Se $f$ ha un'inversa $g$ in $\mathsf{Set}/X$, allora $g$ è l'inversa di $f$ come funzione, quindi $f$ è una biiezione. Viceversa, sia $f$ una biiezione con $q \circ f = p$, e sia $g = f^{-1}$. Allora $p \circ g = q \circ f \circ g = q$, quindi $g$ è un morfismo di $\mathsf{Set}/X$ da $q$ a $p$, ed è inverso di $f$.
2. Un morfismo da $p$ a $q$ manda $p^{-1}(x)$ in $q^{-1}(x)$ per ogni $x$. Una biiezione con $q \circ f = p$ si restringe quindi a una biiezione di ogni fibra. Viceversa, le biiezioni $p^{-1}(x) \to q^{-1}(x)$ per ogni $x$ si combinano in una biiezione $f \colon A \to B$ con $q \circ f = p$.
3. Per il punto 2 una classe è determinata dalle grandezze $(n_0, n_1)$ delle due fibre, con $n_0 + n_1 \le 3$. Ci sono $1 + 2 + 3 + 4 = 10$ coppie di questo tipo.
:::

::: solution exr:cat-linderholm
1. $K = A_3$ ha le due classi laterali $K$ e $(1\,2)K$, quindi $X = \{K, (1\,2)K, \infty\}$. Per $h = (1\,2)$, $g_1(h)$ scambia $K$ e $(1\,2)K$ e fissa $\infty$. Con $\sigma$ lo scambio tra $K$ e $\infty$, $g_2(h) = \sigma g_1(h) \sigma^{-1}$ scambia $\infty$ e $(1\,2)K$ e fissa $K$. Per $k \in A_3$, $g_1(k)$ fissa tutti e tre i punti, poiché $A_3$ è normale, e lo stesso vale per $g_2(k)$.
2. In $\mathsf{Ab}$ ogni sottogruppo $K$ è normale, quindi $H/K$ è un gruppo, e sia l'applicazione quoziente $q$ sia l'applicazione nulla $0 \colon H \to H/K$ si annullano su $K = f(G)$. Quindi $q \circ f = 0 \circ f$. Se $f$ è un epimorfismo, allora $q = 0$, quindi $H/K = 0$ e $K = H$. In $\mathsf{Grp}$ l'immagine di $f$ non è necessariamente normale, e allora $H/K$ non è un gruppo. Al suo posto subentra il gruppo delle permutazioni di $X$.
3. Se $H$ è finito, allora $X$ è finito, quindi $\operatorname{Sym}(X)$ è un gruppo finito. I due morfismi $g_1$ e $g_2$ appartengono quindi alla sottocategoria dei gruppi finiti, e la dimostrazione funziona lì.
:::

::: solution exr:cat-freyd-outline
1. Manda ogni insieme con struttura al suo insieme sottostante e ogni morfismo alla sua applicazione sottostante. Morfismi diversi con gli stessi estremi danno applicazioni diverse.
2. Sia $\mathcal{C}$ piccola. Manda $X$ all'insieme $U(X)$ di tutti i morfismi con destinazione $X$, e $f \colon X \to Y$ alla funzione $U(X) \to U(Y)$, $a \mapsto f \circ a$. Questa rispetta composti e identità per gli assiomi. Se $f \neq f'$, allora $f \circ 1_X \neq f' \circ 1_X$, quindi le due funzioni differiscono in $1_X$.
3. Per un morfismo $f \colon X \to Y$, chiama la classe delle coppie $a, b \colon W \to X$ con $f \circ a = f \circ b$ il *nucleo generalizzato* di $f$. In una categoria concreta questa classe è determinata dalla relazione di equivalenza «stessa immagine mediante $f$» sull'insieme in cui $X$ viene mandato. Quindi i nuclei generalizzati dei morfismi uscenti da $X$ formano un insieme. Freyd costruisce un oggetto $X$ di $\mathsf{hTop}_*$ tale che i morfismi uscenti da $X$ hanno una classe propria di nuclei generalizzati diversi. Quindi non esiste un funtore fedele verso $\mathsf{Set}$. Il punto 2 mostra perché la grandezza è cruciale: il ragionamento deve usare che $\mathsf{hTop}_*$ è grande.
:::
