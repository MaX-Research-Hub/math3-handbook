---
title: Isomorfismi e gruppoidi
source: content/F6-category-theory/01-categories/04-cat-isomorphisms.md
source_hash: "c24b22d8"
translator: agent
reviewed_by: ""
---

Ogni libro precedente aveva la propria nozione di «essere la stessa cosa»: una biiezione di insiemi, un isomorfismo di gruppi, un isomorfismo lineare, un omeomorfismo. Ciascuna era un'applicazione con un'applicazione inversa dello stesso tipo. Questa sezione enuncia quella nozione una volta sola, solo con frecce, e poi esamina le categorie in cui ogni freccia è invertibile.

## Isomorfismi

::: definition def:cat-isomorphism (Isomorfismo)
Sia $\mathcal{C}$ una categoria. Un morfismo $f \colon X \to Y$ è un *isomorfismo* quando esiste un morfismo $g \colon Y \to X$ tale che $g \circ f = 1_X$ e $f \circ g = 1_Y$. Un tale $g$ è un *inverso* di $f$. Due oggetti $X$ e $Y$ per cui esiste un isomorfismo $X \to Y$ sono **oggetti isomorfi**, e scriviamo $X \cong Y$.
:::

::: lean def:cat-isomorphism
:::

Le due uguaglianze dicono che due triangoli commutano, uno in $X$ e uno in $Y$. Sono entrambe necessarie. In $\mathsf{Set}$ l'inclusione $f \colon \{0\} \to \{0, 1\}$ e l'applicazione costante $g \colon \{0, 1\} \to \{0\}$ soddisfano $g \circ f = 1_{\{0\}}$, ma $f \circ g$ non è l'identità.

::: proposition prop:cat-inverse-unique (Gli inversi sono unici)
Un isomorfismo $f \colon X \to Y$ ha esattamente un inverso. Lo scriviamo $f^{-1}$.
:::

::: proof
Siano $g$ e $g'$ inversi di $f$. Allora
$$ g = g \circ 1_Y = g \circ (f \circ g') = (g \circ f) \circ g' = 1_X \circ g' = g' . $$
:::

::: lean prop:cat-inverse-unique
:::

La dimostrazione usa solo gli assiomi, quindi vale in ogni categoria. La dimostrazione in A3 che un elemento di un gruppo ha un inverso unico è il caso di $\mathsf{B}G$. Lo stesso tipo di calcolo dà le regole per i composti.

::: proposition prop:cat-iso-compose (Composti di isomorfismi)
Siano $f \colon X \to Y$ e $g \colon Y \to Z$ isomorfismi. Allora $1_X$ è un isomorfismo, $f^{-1}$ è un isomorfismo con inverso $f$, e $g \circ f$ è un isomorfismo con inverso $f^{-1} \circ g^{-1}$. Quindi $\cong$ è una relazione di equivalenza sugli oggetti di $\mathcal{C}$.
:::

::: proof
L'identità è il proprio inverso, poiché $1_X \circ 1_X = 1_X$. Le uguaglianze per $f^{-1}$ sono le uguaglianze per $f$ lette al contrario. Per il composto,
$$ (f^{-1} \circ g^{-1}) \circ (g \circ f) = f^{-1} \circ (g^{-1} \circ g) \circ f = f^{-1} \circ f = 1_X , $$
e nello stesso modo $(g \circ f) \circ (f^{-1} \circ g^{-1}) = 1_Z$.
:::

::: lean prop:cat-iso-compose
:::

## Isomorfismi nelle categorie dei libri precedenti

::: example ex:cat-iso-concrete (Isomorfismi di insiemi con struttura)
1. In $\mathsf{Set}$ gli isomorfismi sono le biiezioni, poiché una funzione ha una funzione inversa esattamente quando è biiettiva (F1).
2. In $\mathsf{Grp}$ gli isomorfismi sono gli omomorfismi biiettivi. La funzione inversa di un omomorfismo biiettivo $f$ è a sua volta un omomorfismo (A3): $f^{-1}(ab) = f^{-1}(f(f^{-1}(a)) f(f^{-1}(b))) = f^{-1}(a) f^{-1}(b)$. Lo stesso vale in $\mathsf{Ring}$, in $\mathsf{Vect}_K$ e in $\mathsf{Mod}_R$.
3. In $\mathsf{Top}$ gli isomorfismi sono gli omeomorfismi (@def:tmap-homeomorphism).
4. In $\mathrm{Mat}_K$ gli isomorfismi sono le matrici quadrate invertibili. Una matrice $A \colon m \to n$ con un inverso ha $m = n$, poiché induce un isomorfismo lineare $K^m \to K^n$, quindi $m \cong n$ solo quando $m = n$.
5. In $\mathsf{B}M$ gli isomorfismi sono gli elementi invertibili del monoide $M$. In $\mathsf{B}(\mathbb{N}, +)$ solo $0$ è un isomorfismo, e in $\mathsf{B}(\mathbb{Z}, \cdot)$ solo $1$ e $-1$ lo sono.
:::

I punti 1 e 2 nascondono una differenza. In $\mathsf{Grp}$ un morfismo è un isomorfismo esattamente quando è biiettivo. In $\mathsf{Top}$ ciò non vale.

::: pitfall pit:cat-bijective-not-iso (Un morfismo biiettivo non è necessariamente un isomorfismo)
In $\mathsf{Top}$ l'applicazione $w(t) = (\cos 2\pi t, \sin 2\pi t)$ da $[0, 1)$ alla circonferenza $S^1$ è una biiezione continua, ma la sua inversa non è continua (@ex:tmap-wrap). Quindi $w$ non è un isomorfismo in $\mathsf{Top}$. In $\mathsf{Pos}$ l'identità dall'insieme $\{0, 1\}$ con solo $0 \le 0$ e $1 \le 1$ alla catena $0 < 1$ è monotona e biiettiva, ma la sua inversa non è monotona. Essere un isomorfismo è una proprietà del morfismo nella sua categoria. Non è una proprietà della funzione sottostante.
:::

In una categoria sottile l'inverso arriva gratis ogni volta che esiste una freccia inversa.

::: proposition prop:cat-poset-iso (Isomorfismi in un preordine)
Nella categoria di un preordine, $x \cong y$ esattamente quando $x \le y$ e $y \le x$. Nella categoria di un ordine parziale, i soli isomorfismi sono le identità.
:::

::: proof
Se $x \le y$ e $y \le x$, allora i composti delle due frecce sono frecce $x \to x$ e $y \to y$. In una categoria sottile queste sono le identità, quindi le frecce sono inverse l'una dell'altra. Viceversa un isomorfismo $x \to y$ e il suo inverso danno $x \le y$ e $y \le x$. In un ordine parziale queste due relazioni danno $x = y$ per antisimmetria, e l'unica freccia $x \to x$ è $1_x$.
:::

::: lean prop:cat-poset-iso
:::

Quindi nei divisori di $12$ i soli isomorfismi sono le $6$ identità. Il test `TestDivisorsOf12` verifica ciò con la funzione `Inverse` di `fincat`, che cerca nell'insieme Hom in senso inverso un morfismo che soddisfi entrambe le uguaglianze della @def:cat-isomorphism. Nel preordine di divisibilità su $\mathbb{Z}$, gli oggetti $n$ e $-n$ sono oggetti isomorfi e non uguali.

## gruppoidi

::: definition def:cat-groupoid (gruppoide)
Un **gruppoide** è una categoria in cui ogni morfismo è un isomorfismo.
:::

::: lean def:cat-groupoid
:::

::: example ex:cat-groupoids (gruppoidi)
1. Per un gruppo $G$, la categoria $\mathsf{B}G$ è un gruppoide, poiché ogni elemento ha un inverso. Viceversa, se $\mathsf{B}M$ è un gruppoide, allora il monoide $M$ è un gruppo. Un gruppoide con un solo oggetto è un gruppo.
2. Ogni categoria discreta è un gruppoide, poiché le identità sono isomorfismi.
3. Una relazione di equivalenza $\sim$ su un insieme è un preordine, e la sua categoria è un gruppoide per la @prop:cat-poset-iso, poiché $x \sim y$ dà $y \sim x$.
4. Gli insiemi finiti e le biiezioni tra essi formano un gruppoide. Due insiemi finiti sono oggetti isomorfi in esso esattamente quando hanno lo stesso numero di elementi, quindi le sue classi di oggetti isomorfi sono i numeri naturali.
5. Per ogni categoria $\mathcal{C}$, gli oggetti di $\mathcal{C}$ e i suoi isomorfismi formano un gruppoide, per la @prop:cat-iso-compose. È il *nucleo* di $\mathcal{C}$. Il gruppoide del punto 4 è il nucleo della categoria degli insiemi finiti.
:::

Il test `TestCyclicGroup` costruisce $\mathsf{B}(\mathbb{Z}/3)$ della @fig:cat-monoid e trova un inverso per ciascuno dei suoi tre morfismi.

Un gruppoide è un gruppo con molti oggetti. In un gruppoide, ogni oggetto $X$ ha il gruppo $\mathcal{C}(X, X)$ dei suoi isomorfismi da sé a sé, il suo *gruppo di automorfismi*. Se $f \colon X \to Y$ è un isomorfismo, allora $g \mapsto f \circ g \circ f^{-1}$ è un isomorfismo di gruppi da $\mathcal{C}(X, X)$ a $\mathcal{C}(Y, Y)$. Quindi in un gruppoide in cui tutti gli oggetti sono isomorfi, tutti i gruppi di automorfismi sono isomorfi tra loro, come i sottogruppi coniugati di un gruppo.

I gruppoidi compaiono in topologia. I punti di uno spazio e i cammini tra essi, a meno di omotopia (@def:fsp-homotopy), formano un gruppoide, il gruppoide fondamentale. Il gruppo di automorfismi di un punto è il gruppo fondamentale in quel punto.

::: check chk:cat-isomorphisms
1. In $\mathsf{B}(\mathbb{Z}/6, \cdot)$, la categoria del monoide moltiplicativo $\mathbb{Z}/6$, quali morfismi sono isomorfismi?
2. L'applicazione $x \mapsto x^3$ è un isomorfismo in $\mathsf{Set}$ da $\mathbb{R}$ a $\mathbb{R}$? In $\mathsf{Top}$? In $\mathsf{Vect}_{\mathbb{R}}$?
3. Dai un morfismo $f$ e un morfismo $g$ con $g \circ f = 1$ ma $f \circ g \neq 1$ in $\mathsf{B}\,\mathsf{Set}(\mathbb{N}, \mathbb{N})$.
:::
