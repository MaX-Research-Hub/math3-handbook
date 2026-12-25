---
title: Soluzioni
source: content/F6-category-theory/10-monoidal-closed/solutions.md
source_hash: "9b5bbf76"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mcc-opening
1. Sia $f \colon V \to W$ lineare. Allora $f(\lambda(c \otimes v)) = f(c v) = c f(v) = \lambda((1_K \otimes f)(c \otimes v))$. I tensori puri generano $K \otimes V$, quindi $f \circ \lambda_V = \lambda_W \circ (1_K \otimes f)$.
2. Lo scambio fissa $e_1 \otimes e_1$ e $e_2 \otimes e_2$ e scambia $e_1 \otimes e_2$ con $e_2 \otimes e_1$. La sua matrice ha righe $(1, 0, 0, 0)$, $(0, 0, 1, 0)$, $(0, 1, 0, 0)$ e $(0, 0, 0, 1)$.
3. Prendi $F(X) = X + 1$ e $G(X) = X \times \{0, 1\}$. Per $|X| = n$ finito, $|G(F(X))| = 2 n + 2$ e $|F(G(X))| = 2 n + 1$, quindi i due funtori non sono isomorfi su alcun insieme finito.
:::

::: answer chk:mcc-monoidal
1. $\alpha((a, b), c) = (a, (b, c))$, $\lambda(\ast, a) = a$ e $\rho(a, \ast) = a$. Su $((a, \ast), b)$ il membro di sinistra dell'@eq:mcc-triangle dà $(a, (\ast, b))$ e poi $(a, b)$, mentre quello destro dà $(a, b)$.
2. $A \otimes B = \begin{pmatrix} 1 B & 2 B \end{pmatrix}$, la matrice $2 \times 4$ con righe $(0, 1, 0, 2)$ e $(1, 0, 2, 0)$. Quindi è un morfismo da $4 = 2 \cdot 2$ a $2 = 1 \cdot 2$.
3. Tutte e tre sono identità, $1_{a b c}$, $1_a$ e $1_a$, poiché una categoria discreta non ha altri morfismi.
:::

::: answer chk:mcc-coherence
1. Cinque oggetti hanno $\frac{1}{5} \binom{8}{4} = 14$ parentesizzazioni. Il cammino lungo passa per $((W X) Y) Z$, $(W (X Y)) Z$, $W ((X Y) Z)$ e $W (X (Y Z))$.
2. Il membro di sinistra manda $(a \otimes c) \otimes b$ in $a \otimes (c \otimes b)$ e poi in $a \otimes c b$. Quello destro lo manda in $c a \otimes b$. Entrambi valgono $c (a \otimes b)$.
3. Siano $(F, \varphi, \varphi_0)$ e $(G, \psi, \psi_0)$ lassi e poni $\chi_{A, B} = G(\varphi_{A, B}) \circ \psi_{F(A), F(B)}$ e $\chi_0 = G(\varphi_0) \circ \psi_0$. Allora $\chi$ è naturale. Nella legge di associatività per $\chi$, fai passare $G(\varphi_{A, B}) \otimes 1$ attraverso $\psi$ per la naturalità di $\psi$, applica $G$ alla legge per $F$, poi usa la legge per $G$ e rimetti $\psi$ al suo posto. Le leggi unitarie seguono nello stesso modo.
:::

::: answer chk:mcc-braided
1. Il membro di sinistra manda $((a, b), c)$ in $(a, (b, c))$, $((b, c), a)$ e $(b, (c, a))$. Quello destro lo manda in $((b, a), c)$, $(b, (a, c))$ e $(b, (c, a))$.
2. $\sigma(u \otimes v) = v \otimes u$, $\sigma(v \otimes w) = - w \otimes v$ e, poiché $u \otimes w$ è dispari, $\sigma(v \otimes (u \otimes w)) = - (u \otimes w) \otimes v$.
3. $\sigma_{1, A}(\ast, a) = (a, \ast)$ e $\rho_A^{-1}(\lambda_A(\ast, a)) = \rho_A^{-1}(a) = (a, \ast)$.
:::

::: answer chk:mcc-monoid-objects
1. Per il @thm:mcc-monoid-objects questi sono i monoidi $\{e, x\}$. O $x^2 = e$, che dà $\mathbb{Z}/2$, oppure $x^2 = x$, che dà $\{1, 0\}$ con la moltiplicazione. Quindi ce ne sono due a meno di isomorfismo.
2. $K^{(M)}$ ha base $e_1, e_x$ con $e_1 e_1 = e_1$, $e_1 e_x = e_x e_1 = e_x$ ed $e_x e_x = e_1$. È l'algebra di gruppo di $\mathbb{Z}/2$, isomorfa a $K[t]/(t^2 - 1)$.
3. $T(\mu_X)$ dà $(2, \mu_X(2, (1, b))) = (2, (0, b))$, e poi $\mu_X$ dà $(2, b)$.
:::

::: answer chk:mcc-closed
1. $\varphi(h)(u)$ è la forma lineare $v \mapsto u_1 v_1 + u_2 v_2$, cioè $u_1 e_1^\ast + u_2 e_2^\ast$ nella base duale. Quindi la matrice di $\varphi(h)$ è l'identità.
2. $\hat{f}(0) = (0, 1)$, $\hat{f}(1) = (1, 2)$ e $\hat{f}(2) = (2, 0)$.
3. $U \Rightarrow \varnothing$ è l'interno di $(-\infty, 0]$, cioè l'insieme $(-\infty, 0)$. L'unione con $U$ è $\mathbb{R} \setminus \{0\}$, quindi la legge $a \vee \neg a = 1$ non vale.
:::

::: answer chk:mcc-lambda
1. Nel contesto $y : B, x : A$ il termine $\langle x, y \rangle$ è $\langle \pi_2, \pi_1 \rangle \colon [B] \times [A] \to [A] \times [B]$, e la risposta è la sua trasposta. In $\mathsf{Set}$ manda $y$ nell'applicazione $x \mapsto (x, y)$.
2. $[\operatorname{fst} \langle x, y \rangle] = \pi_1 \circ \langle \pi_1, \pi_2 \rangle = \pi_1 = [x]$.
3. Il tipo dà $a \Rightarrow (b \Rightarrow a) = 1$ per tutte e quattro le scelte, poiché $b \wedge a \le a$. Il termine è l'unico morfismo $1 \to 1$.
:::

## Esercizi

::: solution exr:mcc-set-sum
Gli elementi di $(A + B) + C$ sono $(0, (0, a))$, $(0, (1, b))$ e $(1, c)$, e $\alpha$ li manda in $(0, a)$, $(1, (0, b))$ e $(1, (1, c))$. Gli unitori sono $\lambda(1, a) = a$ e $\rho(0, a) = a$. Sono le applicazioni del secondo esempio della @sec:mcc-monoidal, quindi il pentagono commuta. Gli elementi di $(A + \varnothing) + B$ sono $(0, (0, a))$ e $(1, b)$. Entrambi i membri dell'@eq:mcc-triangle li mandano in $(0, a)$ e $(1, b)$.
:::

::: solution exr:mcc-set-monoid
Il massimo è associativo e $\max(0, a) = \max(a, 0) = a$, quindi le tre equazioni valgono. Per il minimo, $\min(0, 1) = 0 \ne 1$, quindi la prima legge unitaria non vale. Il minimo ha unità $2$.
:::

::: solution exr:mcc-set-hom
L'applicazione $g \mapsto g(\ast)$ è una biiezione $B^1 \to B$. Esiste esattamente un'applicazione $A \to 1$ ed esattamente un'applicazione $\varnothing \to B$. $B^A$ ha $3^2 = 9$ elementi e $\operatorname{ev}(g, 1) = g(1) = 0$.
:::

::: solution exr:mcc-discrete
Sui morfismi $1_m \otimes 1_n = 1_{m n}$, quindi $\otimes$ è un funtore. Poiché $(m n) p = m (n p)$ ed $e m = m = m e$, l'associatore e gli unitori possono essere identità, e allora il pentagono e il triangolo commutano. Un intreccio richiede un morfismo $m n \to n m$, che esiste solo quando $m n = n m$, ed è allora l'identità. Quindi un intreccio esiste esattamente quando $M$ è commutativo. Tutte le sue componenti sono identità, quindi è unico, e gli esagoni commutano.
:::

::: solution exr:mcc-set-pentagon
Per applicazioni $f$, $g$ e $h$, sia $(f \times (g \times h)) \circ \alpha$ sia $\alpha \circ ((f \times g) \times h)$ mandano $((a, b), c)$ in $(f(a), (g(b), h(c)))$. Sia $\beta$ naturale. Su tre insiemi con un elemento c'è una sola applicazione, quindi $\beta_{1, 1, 1} = \alpha_{1, 1, 1}$. Per $a \in A$, $b \in B$ e $c \in C$, indica ancora con $a, b, c$ le applicazioni da $1$. La naturalità dà
$$ \beta_{A, B, C}((a, b), c) = (a \times (b \times c))(\beta_{1, 1, 1}((\ast, \ast), \ast)) = (a, (b, c)) . $$
Entrambi i membri dell'@eq:mcc-pentagon sono trasformazioni naturali da $((- \times -) \times -) \times -$ a $- \times (- \times (- \times -))$, e lo stesso ragionamento mostra che ce n'è una sola.
:::

::: solution exr:mcc-matrix-algebra
La moltiplicazione tra matrici è bilineare, quindi per il @thm:tp-universal induce un'applicazione lineare $\mu$ con $\mu(E_{ij} \otimes E_{kl}) = E_{il}$ se $j = k$ e $0$ altrimenti. L'unità è $\eta(c) = c (E_{11} + E_{22})$. Allora $\mu(\eta(1) \otimes E_{kl}) = E_{kk} E_{kl} = E_{kl} = \lambda(1 \otimes E_{kl})$, e la legge unitaria destra è analoga.
:::

::: solution exr:mcc-cat-ccc
Poni $\operatorname{ev}(F, a) = F(a)$ e $\operatorname{ev}(\theta, u) = \theta_{a'} \circ F(u) = F'(u) \circ \theta_a$ per $\theta \colon F \Rightarrow F'$ e $u \colon a \to a'$. Questo è il composto orizzontale di $\theta$ con $u$, dove $u$ è letta come trasformazione naturale tra funtori dalla categoria a un punto. Quindi $\operatorname{ev}$ conserva i composti per il @thm:fnt-interchange. Per $F \colon \mathcal{X} \times \mathcal{A} \to \mathcal{B}$, poni $\hat{F}(x) = F(x, -)$ e, per $v \colon x \to x'$, sia $\hat{F}(v)$ la trasformazione con componenti $F(v, 1_a)$. Allora $\operatorname{ev} \circ (\hat{F} \times 1) = F$, e questa equazione determina $\hat{F}$ sugli oggetti e sui morfismi.
:::

::: solution exr:mcc-sign-unique
Su $V_i \otimes W_j$ l'applicazione $\sigma$ è $c^{i j}$ volte lo scambio, e $c \ne 0$, quindi è un isomorfismo. È naturale perché i morfismi conservano i gradi. Nel primo esagono su $(a \otimes b) \otimes c$ con fattori omogenei, il membro di sinistra dà il fattore $c^{|a| \, |b \otimes c|}$ e quello destro $c^{|a| |b|} c^{|a| |c|}$. Per tre vettori dispari, $|b \otimes c| = 0$, quindi i fattori sono $1$ e $c^2$. Viceversa, se $c^2 = 1$ allora $c^k$ dipende solo da $k$ modulo $2$, quindi entrambi gli esagoni commutano. Quindi $c = 1$ dà lo scambio e $c = -1$ dà la regola dei segni.
:::

::: solution exr:mcc-zero-initial
Per l'@eq:mcc-closed, $\mathcal{C}(0 \times X, Y) \cong \mathcal{C}(0, Y^X)$, che ha un solo elemento, quindi $0 \times X$ è iniziale. Sia $f \colon X \to 0$. Allora $\pi_1 \circ \langle 1_X, f \rangle = 1_X$. L'oggetto $X \times 0 \cong 0 \times X$ è iniziale, quindi $\langle 1_X, f \rangle \circ \pi_1 = 1_{X \times 0}$. Quindi $X$ è iniziale e $f$ è un morfismo tra oggetti iniziali, quindi è un isomorfismo.
:::

::: solution exr:mcc-prove-vect-closed
Prendi le basi $e_i$, $f_k$ e $g_l$. La colonna della matrice $H$ di $h$ in $e_i \otimes f_k$ contiene le coordinate di $h(e_i \otimes f_k)$, quindi $H$ è $p \times m n$. Lo spazio $\operatorname{Hom}(V, W)$ ha come base le matrici elementari $E_{lk}$, quindi la sua dimensione è $p n$. La coordinata di $\varphi(h)(e_i)$ in $E_{lk}$ è la coordinata di $h(e_i \otimes f_k)$ in $g_l$. Quindi la matrice di $\varphi(h)$ è $p n \times m$ e $\varphi$ sposta ciascuno dei $p m n$ elementi di $H$ in esattamente un posto. È una biiezione. La naturalità è il calcolo nella dimostrazione del @thm:mcc-vect-closed.
:::

::: solution exr:mcc-prove-set-ccc
$\operatorname{ev}(\hat{f}(x), a) = \hat{f}(x)(a) = f(x, a)$, quindi l'@eq:mcc-transpose vale. Se $g \colon X \to B^A$ soddisfa $\operatorname{ev} \circ (g \times 1_A) = f$, allora $g(x)(a) = f(x, a)$ per ogni $a$, quindi $g(x) = \hat{f}(x)$ per ogni $x$.
:::

::: solution exr:mcc-prove-presheaf
Il funtore $y$ e la composizione rendono $G^F$ un prefascio. Per $u \colon c' \to c$, la naturalità di $\theta$ manda $(1_c, s)$ in $(u, F(u) s)$, quindi $G(u)(\theta_c(1_c, s)) = \theta_{c'}(u, F(u) s) = \operatorname{ev}_{c'}(G^F(u)(\theta), F(u) s)$, e $\operatorname{ev}$ è naturale. Per il lemma di Yoneda $\widetilde{X(u) x} = \tilde{x} \circ y(u)$, il che rende $\hat{h}$ naturale, e $\check{g}$ è naturale come composto. Allora $\check{\hat{h}}_c(x, s) = h_c(\tilde{x}_c(1_c), s) = h_c(x, s)$. Nell'altro ordine, per $v \colon d \to c$,
$$ \hat{\check{g}}_c(x)_d(v, s) = g_d(X(v) x)_d(1_d, s) = g_c(x)_d(v, s) , $$
per la naturalità di $g$. Per la categoria $0 \to 1$, il prefascio $y(1)$ è terminale e $y(0)(1) = \varnothing$. Quindi $G^F(1)$ è l'insieme delle trasformazioni naturali $F \Rightarrow G$, $G^F(0)$ è l'insieme Hom $F(0) \to G(0)$, e la restrizione manda $\theta$ in $\theta_0$.
:::

::: solution exr:mcc-prove-monads
Il prodotto tensoriale di $\theta$ con sé stesso è il composto orizzontale, con $(\theta \ast \theta)_X = T'(\theta_X) \circ \theta_{T(X)}$ (@def:fnt-horizontal). Quindi le condizioni $\theta \circ \mu = \mu' \circ (\theta \otimes \theta)$ e $\theta \circ \eta = \eta'$ si leggono come enunciate per ogni $X$. Per un omomorfismo $k \colon M \to N$, poni $\theta_X(m, x) = (k(m), x)$. Entrambi i membri della prima condizione mandano $(m, (n, x))$ in $(k(m) k(n), x) = (k(m n), x)$, e $\theta_X(e, x) = (k(e), x) = (e', x)$.
:::

::: solution exr:mcc-prove-distributive
Usa l'aggiunzione, la proprietà universale di $A + B$ e di nuovo l'aggiunzione:
$$ \mathcal{C}((A + B) \times C, X) \cong \mathcal{C}(A + B, X^C) \cong \mathcal{C}(A, X^C) \times \mathcal{C}(B, X^C) \cong \mathcal{C}(A \times C, X) \times \mathcal{C}(B \times C, X) . $$
L'ultimo insieme è $\mathcal{C}((A \times C) + (B \times C), X)$. Per l'@eq:adj-natural la trasposta di $\hat{h} \circ i_1$ è $h \circ (i_1 \times 1_C)$. Quindi il composto manda $h$ in $h \circ d$, dove $d$ è il morfismo dell'enunciato. Una biiezione naturale data dalla composizione con $d$ rende $d$ un isomorfismo, per il duale del @cor:yon-iso. Per $0$, $\mathcal{C}(0 \times C, X) \cong \mathcal{C}(0, X^C)$ ha un solo elemento.
:::

::: solution exr:mcc-coherence
Per una parola $W$ in $n$ variabili, sia $N(W)$ la somma, sui fattori $P \otimes Q$ di $W$, del numero di variabili in $P$. Un passo $(A \otimes B) \otimes C \to A \otimes (B \otimes C)$ abbassa $N$ del numero di variabili in $A$. La parola $R$ con le parentesi a destra ha il valore minimo $n - 1$, ed è l'unica parola con quel valore. Quindi ogni cammino di passi termina in $R$ dopo al massimo $N(W) - n + 1$ passi.

Procediamo per induzione su $N(W)$. Due cammini comincino con i passi $s_1 \colon W \to W_1$ e $s_2 \colon W \to W_2$. Se $s_1$ e $s_2$ agiscono su fattori disgiunti, applica ciascuno dopo l'altro; i due quadrati commutano perché $\otimes$ è un funtore. Se un passo agisce all'interno di un fattore che l'altro sposta come un tutto, la naturalità di $\alpha$ dà il quadrato. Altrimenti i due passi si sovrappongono su un fattore $((A \otimes B) \otimes C) \otimes D$, e il pentagono chiude i due cammini. In tutti i casi esiste una parola $V$ con cammini da $W_1$ e $W_2$ a $V$ che formano un diagramma commutativo. Per induzione, tutti i cammini da $W_1$ a $R$ coincidono, così come quelli da $W_2$ e da $V$. Quindi i due cammini dati coincidono.

Sia $c_W \colon W \to R$ il morfismo comune. Per ogni passo $s \colon W \to W'$, $c_{W'} \circ s = c_W$. Quindi un morfismo formale $W \to W'$, composto di passi e dei loro inversi, è uguale a $c_{W'}^{-1} \circ c_W$.
:::

::: solution exr:mcc-lambek-scott
Componi $x : A \vdash t : B$ e $y : B \vdash s : C$ per sostituzione, come $s[t / y]$, con la variabile come identità. La sostituzione è associativa, quindi $\mathcal{T}$ è una categoria. Il tipo $1$ è terminale per la regola che ogni termine di tipo $1$ è $\langle\rangle$. Il prodotto $A \times B$ ha le proiezioni $\operatorname{fst} x$ e $\operatorname{snd} x$, l'accoppiamento esiste per le regole di $\operatorname{fst}$ e $\operatorname{snd}$, ed è unico per $\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$. La valutazione è $z : (A \to B) \times A \vdash (\operatorname{fst} z) (\operatorname{snd} z) : B$. La trasposta di $z : X \times A \vdash t : B$ è $\lambda a. t[\langle x, a \rangle / z]$. La regola $\beta$ dà l'@eq:mcc-transpose e la regola $\eta$ dà l'unicità.

L'interpretazione è un funtore per la regola di sostituzione della @sec:mcc-lambda, e rispetta le equazioni per la @prop:mcc-beta-eta. Sia $\Phi \colon \mathcal{T} \to \mathcal{C}$ un funtore che conserva la struttura e coincide con $[-]$ sui tipi base. Coincide su tutti i tipi. Ogni termine è costruito da variabili tramite accoppiamenti, proiezioni, applicazioni e astrazioni, che l'@eq:mcc-interpretation scrive con $\pi_i$, $\langle -, - \rangle$, $\operatorname{ev}$ e trasposte. $\Phi$ conserva tutte queste operazioni, quindi $\Phi(t) = [t]$ per induzione su $t$.
:::

::: solution exr:mcc-compute
L'aritmetica razionale è esatta, quindi le verifiche non hanno errori di arrotondamento. `Assoc` restituisce matrici identità su tutti gli spazi graduati, come nella @fig:mcc-pentagon. Il prodotto di Kronecker è associativo, quindi entrambi i membri della naturalità valgono $a \otimes b \otimes c$. `Natural` restituisce vero per tutte le scelte casuali, come predice la @sec:mcc-opening. `Pentagon` restituisce vero per la @sec:mcc-monoidal, e `Hexagons` per la @prop:mcc-graded-symmetric. Per insiemi con al massimo $3$ elementi, `AllMaps` elenca $|Z|^{|X| |Y|}$ applicazioni, e `Curry` le mette in biiezione con le $(|Z|^{|Y|})^{|X|}$ applicazioni $X \to Z^Y$. Per $|X| = |Y| = |Z| = 3$ entrambi i numeri valgono $3^9 = 19683$.
:::

::: solution exr:mcc-lean
La biiezione di un'aggiunzione è `homEquiv`:

```lean
import Mathlib.CategoryTheory.Monoidal.Closed.Basic
open CategoryTheory MonoidalCategory

example {C : Type*} [Category C] [MonoidalCategory C] [MonoidalClosed C] (A X Y : C) :
    (A ⊗ X ⟶ Y) ≃ (X ⟶ (ihom A).obj Y) :=
  (ihom.adjunction A).homEquiv X Y
```

La counità di `ihom.adjunction A` è `ihom.ev A`, da $A \otimes [A, Y]$ a $Y$.
:::
