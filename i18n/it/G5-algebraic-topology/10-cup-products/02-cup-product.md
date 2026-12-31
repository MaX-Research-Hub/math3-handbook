---
title: Il prodotto cup
source: content/G5-algebraic-topology/10-cup-products/02-cup-product.md
source_hash: "325eaecb"
translator: agent
reviewed_by: ""
---

In tutto questo capitolo, $R$ è un anello commutativo con $1$, come $\mathbb{Z}$, $\mathbb{Z}/2$ o un campo. Le cocatene con valori in $R$ sono quelle della @def:coh-cohomology per il gruppo abeliano $R$.

## Facce anteriori e facce posteriori

Sia $\sigma \colon \Delta^n \to X$ un simplesso singolare, e sia $v_i$ il vertice $e_i$ di $\Delta^n$. Per indici $0 \le i_0 < \cdots < i_k \le n$ poni
$$ \sigma | [v_{i_0}, \ldots, v_{i_k}] = \sigma \circ [e_{i_0}, \ldots, e_{i_k}] , $$
un $k$-simplesso singolare, con l'applicazione affine $[e_{i_0}, \ldots, e_{i_k}] \colon \Delta^k \to \Delta^n$ della Sezione 6.3. Per $n = p + q$, la $p$-faccia anteriore di $\sigma$ è $\sigma | [v_0, \ldots, v_p]$ e la $q$-faccia posteriore è $\sigma | [v_p, \ldots, v_{p+q}]$. Hanno in comune il vertice $v_p$ (@fig:cup-front-back).

::: definition def:cup-cup (Prodotto cup) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
Siano $\varphi \in C^p(X; R)$ e $\psi \in C^q(X; R)$. Il **prodotto cup** $\varphi \smile \psi \in C^{p+q}(X; R)$ è la cocatena data da
$$ (\varphi \smile \psi)(\sigma) = \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) $$ {#eq:cup-cup}
per ogni $(p+q)$-simplesso singolare $\sigma$, con il prodotto calcolato in $R$. Per un complesso simpliciale $X$, la stessa formula definisce il prodotto cup delle cocatene simpliciali. Lì la faccia anteriore di $x \in X_{p+q}$ è $d_{p+1} \cdots d_{p+q} x$, e la faccia posteriore è $d_0^{\, p} x$, la faccia $d_0$ applicata $p$ volte.
:::

::: figure fig:cup-front-back {fig=g5-cup-front-back width=0.85}
Il prodotto cup di due $1$-cocatene su un $2$-simplesso $\sigma$ con vertici $v_0$, $v_1$, $v_2$. La faccia anteriore $[v_0, v_1]$ va in $\alpha$ e la faccia posteriore $[v_1, v_2]$ va in $\beta$, e $(\alpha \smile \beta)(\sigma) = \alpha([v_0, v_1]) \, \beta([v_1, v_2])$. Il terzo lato $[v_0, v_2]$ non viene usato.
:::

Per $p = q = 0$ la formula è il prodotto puntuale di funzioni sui punti. La $0$-cocatena $1$, con valore $1$ in ogni punto, è l'unità: $(1 \smile \varphi)(\sigma) = 1 \cdot \varphi(\sigma)$, e inoltre $\varphi \smile 1 = \varphi$. Il prodotto è bilineare su $R$. È associativo sulle cocatene, poiché $((\varphi \smile \psi) \smile \omega)(\sigma)$ e $(\varphi \smile (\psi \smile \omega))(\sigma)$ sono tutti e due uguali a
$$ \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \omega(\sigma | [v_{p+q}, \ldots, v_{p+q+s}]) . $$
Non è commutativo sulle cocatene: per $1$-cocatene, $\varphi \smile \psi$ legge $\varphi$ sul primo lato e $\psi$ sul secondo, mentre $\psi \smile \varphi$ li legge in ordine inverso.

## La formula di Leibniz

Il cobordo dell'@eq:coh-coboundary è $\delta \varphi = \varphi \circ \partial$, quindi $(\delta \varphi)(\sigma) = \sum_i (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{n}])$, dove il cappello indica che $v_i$ viene omesso.

::: proposition prop:cup-leibniz (La formula di Leibniz) {lean="none: the statement uses singular cochains, which Mathlib does not have"}
Siano $\varphi \in C^p(X; R)$ e $\psi \in C^q(X; R)$. Allora
$$ \delta (\varphi \smile \psi) = \delta \varphi \smile \psi + (-1)^p \, \varphi \smile \delta \psi . $$ {#eq:cup-leibniz}
Lo stesso vale per le cocatene simpliciali su un complesso simpliciale.
:::

::: proof
Sia $\sigma$ un simplesso singolare di dimensione $p + q + 1$. Per l'@eq:cup-cup,
$$ (\delta \varphi \smile \psi)(\sigma) = \sum_{i=0}^{p+1} (-1)^i \varphi(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+1}]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}]) , $$
$$ (-1)^p (\varphi \smile \delta \psi)(\sigma) = \sum_{i=p}^{p+q+1} (-1)^i \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, \hat{v}_i, \ldots, v_{p+q+1}]) . $$
Nella seconda riga il segno $(-1)^p (-1)^{i-p}$ è $(-1)^i$. Il termine con $i = p + 1$ nella prima somma e il termine con $i = p$ nella seconda somma sono tutti e due $\pm \varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_{p+1}, \ldots, v_{p+q+1}])$, con segni opposti, quindi si cancellano. I termini con $i \le p$ nella prima somma omettono un vertice della faccia anteriore. I termini con $i \ge p + 1$ nella seconda somma omettono un vertice della faccia posteriore. Insieme danno $\sum_{i=0}^{p+q+1} (-1)^i (\varphi \smile \psi)(\sigma | [v_0, \ldots, \hat{v}_i, \ldots, v_{p+q+1}])$, che è $\delta(\varphi \smile \psi)(\sigma)$. La dimostrazione per un complesso simpliciale è lo stesso calcolo con le applicazioni faccia $d_i$.
:::

Se $\varphi$ e $\psi$ sono cocicli, l'@eq:cup-leibniz dà $\delta(\varphi \smile \psi) = 0$, quindi il prodotto di due cocicli è un cociclo. Se $\varphi$ è un cociclo e $\psi = \delta \eta$, allora $\varphi \smile \delta \eta = \pm \delta(\varphi \smile \eta)$ è un cobordo. Allo stesso modo $\delta \eta \smile \psi = \delta(\eta \smile \psi)$ per un cociclo $\psi$. Quindi la classe di $\varphi \smile \psi$ dipende solo dalle classi di $\varphi$ e $\psi$, e
$$ [\varphi] \smile [\psi] = [\varphi \smile \psi] $$
è un prodotto ben definito $H^p(X; R) \times H^q(X; R) \to H^{p+q}(X; R)$.

## L'anello di coomologia

Un anello graduato è un anello $A = \bigoplus_{n \ge 0} A^n$, somma diretta di gruppi abeliani, con $A^p A^q \subseteq A^{p+q}$. Gli elementi di $A^n$ sono omogenei di grado $n$, e poni $|a| = n$.

::: definition def:cup-ring (Anello di coomologia) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
L'**anello di coomologia** di uno spazio $X$ con coefficienti in $R$ è l'anello graduato
$$ H^*(X; R) = \bigoplus_{n \ge 0} H^n(X; R) , $$
con il prodotto che estende il prodotto cup delle classi per bilinearità. Un anello graduato $A$ con unità è un **anello graduato commutativo** se $a b = (-1)^{p q} \, b a$ per ogni $a \in A^p$ e $b \in A^q$.
:::

Per una coppia $(X, A)$ l'anello relativo $H^*(X, A; R)$ si forma nello stesso modo. Un omomorfismo di anelli graduati conserva i gradi, le somme, i prodotti e l'unità. Su $\mathbb{Z}$ scrivi $H^*(X) = H^*(X; \mathbb{Z})$. L'algebra esterna $\Lambda V$ di uno spazio vettoriale (@def:wedge-exterior-algebra) è graduata commutativa, per la parte 2 della @prop:wedge-product-rules. L'anello dei polinomi $R[x]$ con $x$ di grado pari è graduato commutativo, e così anche $\mathbb{Z}/2[x]$ con $x$ di qualsiasi grado.

::: theorem thm:cup-properties (Proprietà del prodotto cup) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Sia $R$ un anello commutativo con $1$.

1. *Anello.* $H^*(X; R)$ è un anello associativo, con la classe della cocatena $1$ come unità, e il prodotto è bilineare su $R$.
2. *Naturalità.* Un'applicazione $f \colon X \to Y$ induce un omomorfismo di anelli graduati $f^* \colon H^*(Y; R) \to H^*(X; R)$, quindi $f^*(a \smile b) = f^* a \smile f^* b$. Applicazioni omotope inducono lo stesso omomorfismo, e un'equivalenza omotopica induce un isomorfismo di anelli.
3. *Complessi simpliciali.* Per un complesso simpliciale $X$, l'isomorfismo $\theta^* \colon H^*(|X|; R) \to H^*_\Delta(X; R)$ della @prop:coh-cellular conserva i prodotti cup.
4. *Coefficienti.* Un omomorfismo di anelli $R \to S$, come $\mathbb{Z} \to \mathbb{Z}/2$, induce un omomorfismo di anelli graduati $H^*(X; R) \to H^*(X; S)$.
:::

::: proof
1. Le identità sulle cocatene sopra valgono per i cocicli e passano alle classi.
2. Per un simplesso singolare $\sigma$ di $X$, $(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$, e lo stesso vale per la faccia posteriore. Quindi $f^\sharp(\varphi \smile \psi) = f^\sharp \varphi \smile f^\sharp \psi$ sulle cocatene, e $f^\sharp 1 = 1$. La parte 1 del @thm:coh-cohomology-axioms dà $f^* = g^*$ per applicazioni omotope. Se $g$ è un'inversa omotopica di $f$, allora $f^* g^*$ e $g^* f^*$ sono le identità.
3. L'applicazione $\theta$ manda un simplesso $x \in X_n$ nella sua applicazione caratteristica $\sigma_x$. L'inclusione della faccia anteriore $[e_0, \ldots, e_p]$ è $\delta_n \circ \cdots \circ \delta_{p+1}$, e $\sigma_x \circ \delta_i = \sigma_{d_i x}$ (@def:shom-delta-complex). Quindi la $p$-faccia anteriore di $\sigma_x$ è $\sigma_y$ con $y = d_{p+1} \cdots d_n x$. Allo stesso modo la faccia posteriore è $\sigma_{d_0^{\, p} x}$. Perciò $\theta^\sharp(\varphi \smile \psi) = \theta^\sharp \varphi \smile \theta^\sharp \psi$.
4. Comporre i valori di una cocatena con l'omomorfismo commuta con $\delta$ e con i prodotti dell'@eq:cup-cup.
:::

Per la parte 2, due spazi i cui anelli non sono isomorfi non sono omotopicamente equivalenti. La parte 3 trasforma l'@eq:cup-cup in una tabella finita su un complesso simpliciale finito.

## Commutatività graduata

Il prodotto delle classi è commutativo a meno di un segno. La dimostrazione legge ogni simplesso al contrario. Per un $n$-simplesso singolare $\sigma$ poni $\bar{\sigma} = \sigma | [v_n, v_{n-1}, \ldots, v_0]$, il simplesso con i vertici in ordine opposto, e
$$ \varepsilon_n = (-1)^{n(n+1)/2} , \qquad \kappa(\sigma) = \varepsilon_n \, \bar{\sigma} . $$ {#eq:cup-reverse}
Il segno $\varepsilon_n$ è il segno della permutazione che inverte $n + 1$ lettere, che è un prodotto di $n(n+1)/2$ scambi di elementi vicini.

::: theorem thm:cup-commutative (Commutatività graduata) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Siano $a \in H^p(X; R)$ e $b \in H^q(X; R)$. Allora
$$ a \smile b = (-1)^{p q} \, b \smile a . $$
Quindi $H^*(X; R)$ è un anello graduato commutativo. Lo stesso vale per $H^*(X, A; R)$.
:::

::: proof
Il piano ha quattro passi.

1. L'applicazione $\kappa$ dell'@eq:cup-reverse è un'applicazione di catene $C_\bullet(X) \to C_\bullet(X)$.
2. È omotopa all'identità come applicazione di catene.
3. Sui cocatene, $\kappa^\sharp \varphi \smile \kappa^\sharp \psi = (-1)^{p q} \kappa^\sharp (\psi \smile \varphi)$.
4. I passi 2 e 3 danno il teorema.

*Passo 1.* La faccia di $\bar{\sigma}$ che omette il vertice $i$ omette $v_{n-i}$. Quindi $\partial \kappa \sigma = \varepsilon_n \sum_i (-1)^i \, \sigma | [v_n, \ldots, \hat{v}_{n-i}, \ldots, v_0]$. Inoltre $\kappa \partial \sigma = \varepsilon_{n-1} \sum_j (-1)^j \, \sigma | [v_n, \ldots, \hat{v}_j, \ldots, v_0]$. Con $j = n - i$ le due somme coincidono termine per termine, poiché $\varepsilon_n = (-1)^n \varepsilon_{n-1}$ e $(-1)^{i} = (-1)^{n} (-1)^{n-i}$.

*Passo 2.* Costruiamo applicazioni $D \colon C_n(X) \to C_{n+1}(X)$ con $\partial D + D \partial = \kappa - 1$, per induzione su $n$. Sono naturali: $f_\sharp D = D f_\sharp$ per ogni applicazione $f$. In grado $0$, $\kappa = 1$ e $D = 0$. Sia $n \ge 1$ e sia $D$ costruita nei gradi inferiori a $n$. Sia $\iota \colon \Delta^n \to \Delta^n$ l'identità, un simplesso singolare di $\Delta^n$, e sia $c = \kappa \iota - \iota - D \partial \iota$. Allora $\partial c = \kappa \partial \iota - \partial \iota - (\kappa \partial \iota - \partial \iota - D \partial \partial \iota) = 0$. Il simplesso $\Delta^n$ è contraibile, quindi $H_n(\Delta^n) = 0$ (@cor:shom-contractible), e $c = \partial b$ per un $b \in C_{n+1}(\Delta^n)$. Poni $D \iota = b$ e $D \sigma = \sigma_\sharp b$ per ogni $\sigma \colon \Delta^n \to X$. Poiché $\sigma = \sigma_\sharp \iota$ e $\kappa$, $\partial$ e la vecchia $D$ commutano con $\sigma_\sharp$,
$$ \partial D \sigma = \sigma_\sharp c = \kappa \sigma - \sigma - D \partial \sigma . $$

*Passo 3.* La $q$-faccia anteriore del simplesso invertito $\overline{\sigma}$ è $\sigma | [v_{p+q}, \ldots, v_p]$, e la sua $p$-faccia posteriore è $\sigma | [v_p, \ldots, v_0]$. Quindi
$$ (\kappa^\sharp \varphi \smile \kappa^\sharp \psi)(\sigma) = \varepsilon_p \varepsilon_q \, \varphi(\sigma | [v_p, \ldots, v_0]) \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) , $$
$$ \kappa^\sharp (\psi \smile \varphi)(\sigma) = \varepsilon_{p+q} \, \psi(\sigma | [v_{p+q}, \ldots, v_p]) \, \varphi(\sigma | [v_p, \ldots, v_0]) . $$
Poiché $R$ è commutativo e $(p+q)(p+q+1)/2 = p(p+1)/2 + q(q+1)/2 + p q$, le due espressioni coincidono a meno del segno $(-1)^{p q}$.

*Passo 4.* Per il Passo 2 e la parte 1 del @lem:coh-dual, $\kappa^* = 1$ in coomologia. Siano $a = [\varphi]$ e $b = [\psi]$. Allora il Passo 3 dà $a \smile b = \kappa^* a \smile \kappa^* b = (-1)^{p q} \kappa^* (b \smile a) = (-1)^{p q} \, b \smile a$. Le applicazioni $\kappa$ e $D$ mandano catene di $A$ in catene di $A$, quindi la stessa dimostrazione funziona per una coppia.
:::

Per una classe $a$ di grado dispari il teorema dà $a \smile a = - a \smile a$, quindi $2 (a \smile a) = 0$. Su $\mathbb{Z}$ con $H^{2p}(X)$ libero questo impone $a \smile a = 0$. Modulo $2$ il segno scompare, e la Sezione 10.3 mostra che può essere $a \smile a \ne 0$ per $a$ di grado $1$.

## Prodotti relativi

Se $\varphi$ si annulla sui simplessi di un sottospazio $A$, allora anche $\varphi \smile \psi$ si annulla, poiché un simplesso in $A$ ha la sua faccia anteriore in $A$. Quindi il prodotto cup induce i prodotti
$$ H^p(X, A; R) \times H^q(X; R) \to H^{p+q}(X, A; R) , \qquad H^p(X; R) \times H^q(X, A; R) \to H^{p+q}(X, A; R) . $$
Più in generale, siano $A$ e $B$ sottoinsiemi aperti di $X$, con $\varphi$ nullo sui simplessi di $A$ e $\psi$ nullo su quelli di $B$. Allora $\varphi \smile \psi$ è nullo su $C_\bullet(A) + C_\bullet(B)$. L'inclusione di $C_\bullet(A) + C_\bullet(B)$ in $C_\bullet(A \cup B)$ induce isomorfismi in omologia, per la @prop:exc-small-chains relativa al ricoprimento aperto $\{ A, B \}$ di $A \cup B$. Per il lemma dei cinque e il @cor:coh-quasi-iso, le cocatene che si annullano su $C_\bullet(A) + C_\bullet(B)$ hanno coomologia $H^*(X, A \cup B; R)$. Questo dà il prodotto cup relativo
$$ H^p(X, A; R) \times H^q(X, B; R) \to H^{p+q}(X, A \cup B; R) . $$ {#eq:cup-relative}
È naturale rispetto alle applicazioni di terne, e coincide con il prodotto assoluto dopo le applicazioni $j^*$ del @thm:coh-cohomology-axioms. Per sottocomplessi $A$ e $B$ di un complesso CW, il prodotto @eq:cup-relative esiste lo stesso, poiché hanno intorni aperti che si retraggono per deformazione su $A$ e su $B$ [@hatcher2002, Sezione 3.2].

::: check chk:cup-product
1. Siano $\varphi$ e $\psi$ $1$-cocatene. Scrivi $(\varphi \smile \psi)(\sigma)$ e $(\psi \smile \varphi)(\sigma)$ per un $2$-simplesso $\sigma$, e trova un $\sigma$ in $\mathbb{R}^2$ e $\varphi$, $\psi$ con valori diversi.
2. Verifica l'@eq:cup-leibniz per due $0$-cocatene su un $1$-simplesso.
3. Calcola $\varepsilon_n$ per $n = 0, 1, 2, 3, 4$, e verifica $\varepsilon_{p+q} = (-1)^{p q} \varepsilon_p \varepsilon_q$ per $p = q = 1$.
:::
