---
title: Algebre centrali semplici
source: content/A6-modules/13-central-simple-algebras/02-csa-central-simple.md
source_hash: "61637ebd"
translator: agent
reviewed_by: ""
---

Le algebre di quaternioni hanno due proprietà in comune con gli anelli di matrici $M_n(k)$: sono semplici e il loro centro (@def:rng-center) è $k$.

## La definizione

::: definition def:csa-central-simple (Algebra centrale semplice)
Un'algebra $A$ su $k$ è un'**algebra centrale semplice** su $k$ quando $A$ ha dimensione finita su $k$, $A$ è un anello semplice (@def:artw-simple-ring) e il centro di $A$ è $k = k \cdot 1$. Un'**algebra a divisione** su $k$ è un'algebra di dimensione finita su $k$ che è un anello a divisione. È centrale quando il suo centro è $k$.
:::

::: lean def:csa-central-simple
:::

Quindi $M_n(k)$ è centrale semplice su $k$, per il @thm:artw-matrix-simple e l'@exr:artw-center-mnd. Ogni algebra di quaternioni $(a, b)_k$ è centrale semplice per la @prop:csa-quaternion-simple. Il campo $\mathbb{C}$ è semplice, ma il suo centro è $\mathbb{C}$, quindi non è centrale semplice su $\mathbb{R}$. L'algebra $k \times k$ ha centro $k \times k$ e non è semplice.

Sia $A$ centrale semplice su $k$. È artiniana a sinistra, poiché i suoi ideali sinistri sono sottospazi, quindi $A \cong M_n(D)$ per un anello a divisione $D$, grazie al @thm:artw-wedderburn. Il centro di $M_n(D)$ è il centro di $D$, per l'@exr:artw-center-mnd. L'isomorfismo è lineare su $k$, quindi $k \subseteq Z(D)$ e $Z(D) \cong Z(A) = k$. Dunque $D$ è un'algebra a divisione centrale su $k$, e
$$ \dim_k A = n^2 \dim_k D . $$ {#eq:csa-dim-mnd}
Viceversa, per ogni algebra a divisione centrale $D$, l'anello $M_n(D)$ è centrale semplice su $k$. L'intero $n$ e la classe di $D$ sono unici per il @thm:artw-wedderburn, e chiamiamo $D$ l'algebra a divisione di $A$. Ogni $A$-modulo sinistro è una somma diretta di copie del modulo delle colonne $D^n$ (@thm:ssm-ring-modules). Quindi due $A$-moduli sinistri di dimensione finita su $k$ sono isomorfi esattamente quando hanno la stessa dimensione.

## Prodotti tensoriali

Il prodotto tensoriale di due algebre è un'algebra per il @thm:tnsm-algebra. In questo capitolo $\otimes$ significa $\otimes_k$. Il punto 3 del @thm:tnsm-algebra costruisce applicazioni che partono da $A \otimes B$ per algebre commutative. La dimostrazione vale ogni volta che le due immagini commutano.

::: lemma lem:csa-commuting (Immagini che commutano)
Siano $A$, $B$ e $C$ algebre, e siano $f : A \to C$ e $g : B \to C$ omomorfismi di algebre tali che $f(a)g(b) = g(b)f(a)$ per ogni $a \in A$ e $b \in B$. Esiste un unico omomorfismo di algebre $h : A \otimes B \to C$ tale che $h(a \otimes b) = f(a)g(b)$.
:::

::: proof
L'applicazione $(a, b) \mapsto f(a)g(b)$ è bilineare, quindi il @thm:tnsm-universal dà un'applicazione lineare $h$. Inoltre $h(1 \otimes 1) = 1$, e
$$ h(a \otimes b)\, h(a' \otimes b') = f(a)g(b)f(a')g(b') = f(a)f(a')g(b)g(b') = h(aa' \otimes bb') . $$
Entrambi i membri di $h(xy) = h(x)h(y)$ sono bilineari in $x$ e $y$, e i tensori puri generano $A \otimes B$. Quindi $h$ è un omomorfismo. È unico, poiché i suoi valori sui tensori puri sono fissati.
:::

::: lean lem:csa-commuting
:::

Nel teorema seguente $B$ può avere dimensione infinita, per esempio un campo $K \supseteq k$.

::: theorem thm:csa-tensor (Prodotti tensoriali con un'algebra centrale semplice) {lean="none: the ideals and the center of the tensor product need a shortest sum argument on tensors, a long argument that is not in Lean yet"}
Sia $A$ centrale semplice su $k$ e sia $B$ un'algebra su $k$.

1. Ogni ideale bilatero $J$ di $A \otimes B$ è della forma $A \otimes I$, dove $I = \{ b \in B : 1 \otimes b \in J \}$ è un ideale bilatero di $B$.
2. Il centro di $A \otimes B$ è $1 \otimes Z(B)$, dove $Z(B)$ è il centro di $B$.

Quindi $A \otimes B$ è semplice quando $B$ è semplice, ed è centrale semplice quando $B$ è centrale semplice.
:::

::: proof
Usiamo un fatto del @thm:tnsm-free. Se $b_1, \dots, b_r \in B$ sono linearmente indipendenti e $\sum_t a_t \otimes b_t = 0$, allora ogni $a_t = 0$.

**Punto 1.** L'insieme $I$ è un ideale bilatero, poiché $1 \otimes bb'c = (1 \otimes b)(1 \otimes b')(1 \otimes c)$. Poiché $a \otimes b = (a \otimes 1)(1 \otimes b)$, si ha $A \otimes I \subseteq J$. Scegliamo un sottospazio $W$ tale che $B = I \oplus W$. Allora $A \otimes B = (A \otimes I) \oplus (A \otimes W)$ per la @prop:tnsm-direct-sums. Supponiamo che $J \neq A \otimes I$. Un elemento di $J$ fuori da $A \otimes I$, togliendo la sua parte in $A \otimes I$, dà $0 \neq x \in J \cap (A \otimes W)$.

Prendiamo un elemento $x = \sum_{t=1}^r a_t \otimes w_t$ di questo tipo, con $w_t \in W$ e $r$ più piccolo possibile. Allora i $w_t$ sono linearmente indipendenti e $a_1 \neq 0$. Poiché $A$ è semplice, l'ideale $A a_1 A$ è $A$, quindi $1 = \sum_s c_s a_1 d_s$ per alcuni $c_s, d_s \in A$. Poniamo $x' = \sum_s (c_s \otimes 1)\, x\, (d_s \otimes 1) = \sum_t a'_t \otimes w_t$. Allora $x' \in J \cap (A \otimes W)$ e $a'_1 = 1$, quindi $x' \neq 0$.

Per $c \in A$, l'elemento $(c \otimes 1)x' - x'(c \otimes 1) = \sum_{t \geq 2} (ca'_t - a'_t c) \otimes w_t$ appartiene a $J \cap (A \otimes W)$ e ha meno di $r$ termini. È quindi $0$, e ogni $a'_t$ commuta con ogni $c$. Poiché il centro di $A$ è $k$, ogni $a'_t = \lambda_t \in k$. Allora $x' = 1 \otimes w$ con $w = \sum_t \lambda_t w_t \neq 0$. Quindi $w \in I \cap W = 0$, e questo è assurdo.

**Punto 2.** Sia $z$ un elemento centrale e scriviamo $z = \sum_t a_t \otimes b_t$ con i $b_t$ linearmente indipendenti. Per $c \in A$, $0 = (c \otimes 1)z - z(c \otimes 1) = \sum_t (ca_t - a_tc) \otimes b_t$, quindi ogni $a_t \in k$ come nel punto 1. Dunque $z = 1 \otimes b$ per un certo $b \in B$. Per $b' \in B$, $1 \otimes (bb' - b'b) = 0$, quindi $bb' = b'b$ e $b \in Z(B)$. Viceversa $1 \otimes Z(B)$ è centrale.

Se $B$ è semplice, il punto 1 lascia solo gli ideali $0$ e $A \otimes B$. Se inoltre $Z(B) = k$, il punto 2 dà centro $k$.
:::

La condizione sul centro di $A$ è necessaria nel punto 1. L'$\mathbb{R}$-algebra $\mathbb{C}$ è semplice, ma $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$ per la @prop:tnsm-cc, e questo anello non è semplice. La dimostrazione si interrompe al passaggio $a'_t \in k$.

Sia $K \supseteq k$ un campo e sia $A_K = A \otimes K$. Il campo $K$ agisce sul fattore destro, quindi $A_K$ è un'algebra su $K$, e una base di $A$ su $k$ è una base di $A_K$ su $K$ (@thm:tnsm-free). Per il @thm:csa-tensor, $A_K$ è semplice con centro $1 \otimes K$. Quindi $A_K$ è centrale semplice su $K$, con $\dim_K A_K = \dim_k A$. Per esempio $(a, b)_k \otimes K \cong (a, b)_K$, per il @lem:csa-quaternion-maps su $K$ con $i \mapsto i \otimes 1$ e $j \mapsto j \otimes 1$: l'applicazione è iniettiva poiché $(a, b)_K$ è semplice, ed entrambi i membri hanno dimensione $4$.

## L'algebra opposta

L'anello opposto $A^{\mathrm{op}}$ (@def:lmod-opposite-ring) è un'algebra su $k$ con gli stessi scalari. I suoi ideali bilateri e il suo centro sono quelli di $A$, quindi $A^{\mathrm{op}}$ è centrale semplice quando lo è $A$.

::: proposition prop:csa-opposite (Un'algebra centrale semplice e la sua opposta) {lean="none: the proof rests on the simplicity of a tensor product with a central simple algebra, which is not in Lean yet"}
Sia $A$ centrale semplice su $k$ con $\dim_k A = N$. L'applicazione $A \otimes A^{\mathrm{op}} \to \operatorname{End}_k(A)$ con $a \otimes b \mapsto (x \mapsto axb)$ è un isomorfismo di algebre. Quindi $A \otimes A^{\mathrm{op}} \cong M_N(k)$.
:::

::: proof
Sia $f(a)$ l'applicazione $x \mapsto ax$ e sia $g(b)$ l'applicazione $x \mapsto xb$. Allora $f$ è un omomorfismo $A \to \operatorname{End}_k(A)$. L'applicazione $g$ è un omomorfismo $A^{\mathrm{op}} \to \operatorname{End}_k(A)$, poiché $g(b)g(b')$ manda $x$ in $xb'b$, che è $g(b'b)$, e $b'b$ è il prodotto di $b$ e $b'$ in $A^{\mathrm{op}}$. Inoltre $f(a)g(b) = g(b)f(a)$, poiché $(ax)b = a(xb)$. Quindi il @lem:csa-commuting dà l'applicazione $h$. Il suo dominio è semplice per il @thm:csa-tensor, e $\ker h$ è un ideale senza $1$, quindi $h$ è iniettiva. Entrambi i membri hanno dimensione $N^2$.
:::

## La dimensione è un quadrato

::: proposition prop:csa-dimension-square (La dimensione è un quadrato) {lean="none: the proof needs the base change of a central simple algebra to an algebraic closure, a long argument that is not in Lean yet"}
Sia $A$ centrale semplice su $k$. Allora $\dim_k A = n^2$ per un intero $n \geq 1$. Se $\bar k$ è una chiusura algebrica di $k$, allora $A \otimes \bar k \cong M_n(\bar k)$.
:::

::: proof
Una chiusura algebrica $\bar k$ esiste per il @thm:aclo-existence. L'algebra $A_{\bar k}$ è centrale semplice su $\bar k$, con $\dim_{\bar k} A_{\bar k} = \dim_k A$. È $M_n(D)$ per un anello a divisione $D$, e quindi semisemplice per il @thm:artw-matrix-simple. Per il @cor:artw-closed, $A_{\bar k} \cong M_{n_1}(\bar k) \times \dots \times M_{n_r}(\bar k)$. Un prodotto di $r \geq 2$ anelli ha l'ideale $M_{n_1}(\bar k) \times 0 \times \dots \times 0$, quindi $r = 1$ e $\dim_k A = n_1^2$.
:::

L'intero $n = \sqrt{\dim_k A}$ è il grado di $A$. Un'algebra di quaternioni ha grado $2$. Per l'@eq:csa-dim-mnd, un'algebra a divisione centrale $D$ ha anch'essa dimensione quadrata $d^2$, e $A = M_n(D)$ ha grado $nd$.

::: check chk:csa-central-simple
1. L'algebra delle matrici triangolari superiori $2 \times 2$ è centrale semplice su $k$?
2. Qual è la dimensione di $(a, b)_k \otimes (c, d)_k$? È centrale semplice?
3. Perché $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H}$ è semplice?
:::
