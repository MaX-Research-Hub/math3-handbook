---
title: Coerenza e funtori monoidali
source: content/F6-category-theory/10-monoidal-closed/03-mcc-coherence.md
source_hash: "d0b1b8ae"
translator: agent
reviewed_by: ""
---

Questa sezione enuncia il teorema di coerenza di Mac Lane: in una categoria monoidale, tutti i diagrammi costruiti con gli associatori e gli unitori commutano. Definisce poi i funtori che conservano una struttura monoidale.

## Il teorema di coerenza

Quattro oggetti hanno cinque parentesizzazioni, i cinque vertici del pentagono, e $n + 1$ oggetti hanno $\frac{1}{n + 1} \binom{2n}{n}$ parentesizzazioni, il numero di Catalan. Tra due parentesizzazioni ci sono molti composti di associatori e unitori. Il teorema di coerenza afferma che il pentagono e il triangolo fanno coincidere tutti questi composti.

Per enunciarlo, fissiamo le variabili $x_1, x_2, \dots$. Una parola è un'espressione costruita dalle variabili e da una costante $I$ mediante $\otimes$, come $(x_1 \otimes I) \otimes (x_2 \otimes x_3)$. Un morfismo formale tra due parole è un composto dei morfismi che $\otimes$ costruisce dalle identità e dalle componenti di $\alpha$, $\lambda$, $\rho$ e dei loro inversi. In una categoria monoidale $\mathcal{C}$, una scelta di oggetti per le variabili trasforma ogni parola in un oggetto e ogni morfismo formale in un morfismo di $\mathcal{C}$.

::: theorem thm:mcc-coherence (Teorema di coerenza)
Sia $\mathcal{C}$ una categoria monoidale. Per due parole $W$ e $W'$ e per ogni scelta di oggetti di $\mathcal{C}$ per le variabili, due morfismi formali qualsiasi da $W$ a $W'$ danno lo stesso morfismo di $\mathcal{C}$. Inoltre, $\mathcal{C}$ è equivalente a una categoria monoidale stretta mediante un funtore monoidale forte (@def:mcc-monoidal-functor).
:::

::: lean thm:mcc-coherence
:::

Questo è il **teorema di coerenza**. Mac Lane lo dimostrò nel 1963, insieme a una versione con simmetria [@maclane1963natural], e Kelly mostrò successivamente che alcuni dei suoi assiomi seguono dagli altri. Diamo l'idea per parole senza $I$. Diciamo che una parola ha le parentesi a destra quando ha la forma $x_1 \otimes (x_2 \otimes (x_3 \otimes \cdots))$. Un passo che applica un associatore $\alpha$, non il suo inverso, sposta le parentesi a destra, e un numero finito di questi passi trasforma ogni parola nella parola con le parentesi a destra. Due passi iniziali diversi possono agire su parti distinte della parola, e allora commutano perché $\otimes$ è un funtore e $\alpha$ è naturale. Altrimenti si sovrappongono su quattro fattori, e il pentagono riempie il vuoto. Per induzione sulla lunghezza del cammino più lungo, due cammini qualsiasi di questi passi da $W$ alla parola con le parentesi a destra coincidono. Un morfismo formale $W \to W'$ è allora uguale al cammino da $W$ alla parola con le parentesi a destra seguito dall'inverso del cammino da $W'$. Gli unitori richiedono il triangolo e due equazioni che seguono dal pentagono e dal triangolo, $\lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B$ e $\lambda_I = \rho_I$. L'@exr:mcc-coherence chiede i dettagli della prima parte.

Il teorema ci permette di scrivere $A \otimes B \otimes C$ senza parentesi e $A$ per $I \otimes A$. Riguarda solo i morfismi formali: quando due parole diverse danno lo stesso oggetto, un diagramma che mescola un associatore con un'identità non commuta necessariamente.

## Il pentagono e il triangolo negli insiemi

In $(\mathsf{Set}, \times, 1)$ i cinque vertici del pentagono sono insiemi di coppie annidate. Seguiamo un elemento $(((a, b), c), d)$ di $((A \times B) \times C) \times D$ lungo i due lati dell'@eq:mcc-pentagon. Il cammino breve applica $\alpha_{A \times B, C, D}$ e poi $\alpha_{A, B, C \times D}$:
$$ (((a, b), c), d) \mapsto ((a, b), (c, d)) \mapsto (a, (b, (c, d))) . $$
Il cammino lungo applica $\alpha_{A, B, C} \times 1_D$, poi $\alpha_{A, B \times C, D}$, poi $1_A \times \alpha_{B, C, D}$:
$$ (((a, b), c), d) \mapsto ((a, (b, c)), d) \mapsto (a, ((b, c), d)) \mapsto (a, (b, (c, d))) . $$
Entrambi i cammini danno lo stesso elemento, quindi il pentagono commuta. La @fig:mcc-triangle segue il triangolo nello stesso modo.

::: figure fig:mcc-triangle {fig=f6-mcc-triangle width=0.9}
Il triangolo di una categoria monoidale, e il triangolo in $(\mathsf{Set}, \times, 1)$. A sinistra: l'associatore $\alpha_{A, I, B}$ seguito da $1_A \otimes \lambda_B$ è uguale a $\rho_A \otimes 1_B$, come applicazioni $(A \otimes I) \otimes B \to A \otimes B$. A destra: in $\mathsf{Set}$ con il prodotto e il punto $1 = \{\ast\}$, entrambi i cammini mandano $((a, \ast), b)$ in $(a, b)$. Il programma verifica il triangolo su tutti e sei gli elementi per $A = \{0, 1\}$ e $B = \{0, 1, 2\}$. Verifica anche il pentagono per l'associatore $((a, b), c) \mapsto (a, (b, c))$ su tutti i $12$ elementi di quattro insiemi di cardinalità $2$, $1$, $3$ e $2$.
:::

Per gli spazi vettoriali, il pacchetto verifica il pentagono tramite matrici.

::: algorithm alg:mcc-pentagon (Il pentagono per quattro spazi)
1. siano $U$, $V$, $W$ e $X$ spazi con basi scelte, dati dalle loro dimensioni
2. sia $P = \alpha_{U, V, W \otimes X} \, \alpha_{U \otimes V, W, X}$
3. sia $Q = (1_U \otimes \alpha_{V, W, X}) \, \alpha_{U, V \otimes W, X} \, (\alpha_{U, V, W} \otimes 1_X)$, con $\otimes$ dato dall'@alg:mcc-kronecker
4. restituisci se $P = Q$
:::

::: lean alg:mcc-pentagon
:::

Per $N$ prodotto delle quattro dimensioni, i tre prodotti di matrici costano $O(N^3)$ operazioni. La risposta è «sì» per tutte le dimensioni, per la @sec:mcc-monoidal, e la funzione `Pentagon` lo conferma per la @fig:mcc-pentagon e per gli spazi graduati della @sec:mcc-braided.

```go file=examples/F6/monoidal/monoidal.go region=pentagon
uv, vw, wx := Tensor(u, v), Tensor(v, w), Tensor(w, x)
top := Mul(Assoc(u, v, wx), Assoc(uv, w, x))
bottom := Mul(Kron(Identity(u.Dim()), Assoc(v, w, x)),
    Mul(Assoc(u, vw, x), Kron(Assoc(u, v, w), Identity(x.Dim()))))
```

## Funtori monoidali

Un funtore tra categorie monoidali può conservare il prodotto a meno di un morfismo, a meno di un isomorfismo, oppure esattamente.

::: definition def:mcc-monoidal-functor (Funtore monoidale)
Siano $\mathcal{C}$ e $\mathcal{D}$ categorie monoidali. Un **funtore monoidale lasso** $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ è un funtore $F \colon \mathcal{C} \to \mathcal{D}$ con un morfismo $\varphi_0 \colon I \to F(I)$ e una trasformazione naturale $\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \otimes B)$, tali che
$$ F(\alpha_{A, B, C}) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1_{F(C)}) = \varphi_{A, B \otimes C} \circ (1_{F(A)} \otimes \varphi_{B, C}) \circ \alpha_{F(A), F(B), F(C)} , $$
$$ F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1_{F(A)}) = \lambda_{F(A)} , \qquad F(\rho_A) \circ \varphi_{A, I} \circ (1_{F(A)} \otimes \varphi_0) = \rho_{F(A)} $$
per tutti gli oggetti $A$, $B$ e $C$. È un **funtore monoidale forte** quando $\varphi_0$ e ogni $\varphi_{A, B}$ sono isomorfismi, e stretto quando sono identità. Mathlib e molti testi dicono **funtore monoidale** per un funtore monoidale forte, e seguiamo questa convenzione.
:::

::: lean def:mcc-monoidal-functor
:::

Seguono tre esempi.

1. *Il funtore dimenticante.* Sia $U \colon \mathsf{Vect}_K \to \mathsf{Set}$ il funtore che dimentica la struttura lineare. Con $\varphi(v, w) = v \otimes w$ e $\varphi_0(\ast) = 1$, è monoidale lasso da $(\mathsf{Vect}_K, \otimes, K)$ a $(\mathsf{Set}, \times, 1)$: entrambi i membri della prima equazione mandano $((u, v), w)$ in $u \otimes (v \otimes w)$. Non è forte: il tensore $e_1 \otimes e_1 + e_2 \otimes e_2$ di $K^2 \otimes K^2$ non è un tensore puro, quindi non è un valore di $\varphi$.
2. *Spazi vettoriali liberi.* Il funtore dello spazio vettoriale libero è monoidale forte, per la @prop:mcc-free-strong qui sotto.
3. *Prodotto con un insieme.* Il funtore $M \mapsto M \times -$ da $(\mathsf{Set}, \times, 1)$ agli endofuntori $([\mathsf{Set}, \mathsf{Set}], \circ, 1_{\mathsf{Set}})$ è monoidale forte. L'applicazione $\varphi_{L, M}$ in un insieme $X$ è $(l, (m, x)) \mapsto ((l, m), x)$, e $\varphi_0$ in $X$ è $x \mapsto (\ast, x)$. Entrambi i membri della prima equazione mandano $(l, (m, (n, x)))$ in $((l, (m, n)), x)$.

::: proposition prop:mcc-free-strong (Gli spazi vettoriali liberi sono monoidali forti)
Per un insieme $X$ sia $K^{(X)}$ lo spazio vettoriale libero con base $e_x$, $x \in X$ (@ex:fnt-free). Le applicazioni lineari
$$ \varphi_{X, Y} \colon K^{(X)} \otimes K^{(Y)} \to K^{(X \times Y)} , \quad e_x \otimes e_y \mapsto e_{(x, y)} , \qquad \varphi_0 \colon K \to K^{(1)} , \quad c \mapsto c e_\ast , $$
fanno di $X \mapsto K^{(X)}$ un funtore monoidale forte da $(\mathsf{Set}, \times, 1)$ a $(\mathsf{Vect}_K, \otimes, K)$.
:::

::: proof
L'applicazione $(u, v) \mapsto \sum_{x, y} u_x v_y e_{(x, y)}$ è bilineare, quindi per il @thm:tp-universal induce un'applicazione lineare $\varphi_{X, Y}$ con $\varphi(e_x \otimes e_y) = e_{(x, y)}$. L'applicazione lineare $\psi$ con $\psi(e_{(x, y)}) = e_x \otimes e_y$ è definita su una base. Allora $\varphi \psi$ fissa ogni $e_{(x, y)}$, e $\psi \varphi$ fissa ogni $e_x \otimes e_y$, e questi tensori generano $K^{(X)} \otimes K^{(Y)}$, poiché $u \otimes v = \sum_{x, y} u_x v_y \, e_x \otimes e_y$. Quindi $\varphi$ è un isomorfismo, e così pure $\varphi_0$.

Per le applicazioni $f \colon X \to X'$ e $g \colon Y \to Y'$, sia $\varphi \circ (K^{(f)} \otimes K^{(g)})$ sia $K^{(f \times g)} \circ \varphi$ mandano $e_x \otimes e_y$ in $e_{(f(x), g(y))}$, quindi $\varphi$ è naturale. Nella prima equazione della @def:mcc-monoidal-functor entrambi i membri mandano $(e_x \otimes e_y) \otimes e_z$ in $e_{(x, (y, z))}$. Nella seconda, entrambi i membri mandano $c \otimes e_x$ in $c e_x$, e la terza è analoga. Questi vettori generano i domini, quindi le equazioni valgono.
:::

::: lean prop:mcc-free-strong
:::

Per gli insiemi finiti, la proposizione dà $|X \times Y| = |X| \cdot |Y|$ come equazione tra dimensioni.

::: check chk:mcc-coherence
1. Quante parentesizzazioni hanno cinque oggetti? Scrivi i quattro vertici del pentagono di $W \otimes X \otimes Y \otimes Z$ che il cammino lungo attraversa.
2. Verifica il triangolo in $(\mathsf{Vect}_K, \otimes, K)$ sul vettore $(a \otimes c) \otimes b$ con $c \in K$.
3. Dimostra che il composto di due funtori monoidali lassi è monoidale lasso, con $\varphi$ il composto delle due applicazioni $\varphi$.
:::
