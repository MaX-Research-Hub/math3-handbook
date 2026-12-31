---
title: La formula di Künneth
source: content/G5-algebraic-topology/10-cup-products/04-cup-kunneth.md
source_hash: "dc9a93c2"
translator: agent
reviewed_by: ""
---

Questa sezione determina l'anello di un prodotto $X \times Y$ a partire dagli anelli di $X$ e $Y$. Lo strumento è il prodotto cross, un prodotto cup di classi riportate indietro dai due fattori. Quando la coomologia di $Y$ è libera, il prodotto cross dà un isomorfismo di anelli. L'applicazione principale è l'anello del toro $T^n$.

## Il prodotto cross

Siano $p_1 \colon X \times Y \to X$ e $p_2 \colon X \times Y \to Y$ le proiezioni.

::: definition def:cup-cross (Prodotto cross) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
Per $a \in H^p(X; R)$ e $b \in H^q(Y; R)$, il **prodotto cross in coomologia** è
$$ a \times b = p_1^* a \smile p_2^* b \in H^{p+q}(X \times Y; R) . $$
:::

Il prodotto cross è bilineare su $R$, quindi induce un omomorfismo di $R$-moduli
$$ \mu \colon H^*(X; R) \otimes_R H^*(Y; R) \to H^*(X \times Y; R) , \qquad a \otimes b \mapsto a \times b . $$ {#eq:cup-cross}
Il prodotto tensoriale di due anelli graduati commutativi $A$ e $B$ è un anello graduato, con $(A \otimes B)^n = \bigoplus_{p+q=n} A^p \otimes B^q$ e prodotto
$$ (a \otimes b)(c \otimes d) = (-1)^{|b| |c|} \, a c \otimes b d . $$
Il segno è quello che il @thm:cup-commutative dà allo scambio di $b$ con $c$.

::: proposition prop:cup-cross-ring (Il prodotto cross è un omomorfismo di anelli) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
L'applicazione $\mu$ dell'@eq:cup-cross è un omomorfismo di anelli graduati. Per classi $a$, $c$ di $X$ e $b$, $d$ di $Y$, $(a \times b) \smile (c \times d) = (-1)^{|b| |c|} (a \smile c) \times (b \smile d)$.
:::

::: proof
Per associatività e il @thm:cup-commutative,
$$ p_1^* a \, p_2^* b \, p_1^* c \, p_2^* d = (-1)^{|b| |c|} \, p_1^* a \, p_1^* c \, p_2^* b \, p_2^* d , $$
e la naturalità trasforma il secondo membro in $(-1)^{|b| |c|} p_1^*(a c) \, p_2^*(b d)$. L'unità va in $1 \times 1 = 1$.
:::

## La formula

::: theorem thm:cup-kunneth (La formula di Künneth) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Siano $X$ e $Y$ complessi CW finiti, e sia $R$ un anello commutativo tale che ogni $H^k(Y; R)$ sia un $R$-modulo libero di rango finito. Allora il prodotto cross @eq:cup-cross è un isomorfismo di anelli graduati
$$ H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R) . $$ {#eq:cup-kunneth}
:::

Il nome **formula di Künneth** copre questo teorema e le sue versioni su $\mathbb{Z}$ con un termine di torsione. L'ipotesi su $Y$ è soddisfatta quando $R$ è un campo, e su $\mathbb{Z}$ quando l'omologia di $Y$ è libera, per la @prop:coh-free-case. La dimostrazione divide le cocatene di $Y$ nella coomologia e in pezzi senza coomologia. Per questo serve un lemma sui complessi di cocatene di $R$-moduli, il cui prodotto tensoriale è $(A \otimes_R B)^n = \bigoplus_{p+q=n} A^p \otimes_R B^q$ con
$$ \delta (a \otimes b) = \delta a \otimes b + (-1)^{|a|} \, a \otimes \delta b . $$ {#eq:cup-tensor-delta}

::: lemma lem:cup-split (Spezzamento della coomologia) {lean="none: this library has not stated it yet"}
Siano $A$ e $B$ complessi di cocatene di $R$-moduli liberi di rango finito, con $B^k = 0$ per $k < 0$ e $k > N$. Se ogni $H^k(B)$ è libero, allora $[a] \otimes [b] \mapsto [a \otimes b]$ è un isomorfismo $H(A) \otimes_R H(B) \to H(A \otimes_R B)$.
:::

::: proof
Siano $Z^k \subseteq B^k$ i cocicli e $I^k = \delta B^{k-1}$ i cobordi. Chiama buono un modulo se è un addendo diretto di un modulo libero finitamente generato. Un'applicazione suriettiva su un modulo buono ha una sezione, quindi la successione si spezza. Dimostriamo per induzione discendente su $k$ che $I^k$ è buono. Per cominciare, $I^{N+1} = 0$. Se $I^{k+1}$ è buono, allora $0 \to Z^k \to B^k \xrightarrow{\delta} I^{k+1} \to 0$ si spezza, quindi $Z^k$ è buono. Poiché $H^k(B)$ è libero, $0 \to I^k \to Z^k \to H^k(B) \to 0$ si spezza, quindi $I^k$ è buono.

Gli spezzamenti danno $B^k = H'^k \oplus I^k \oplus J^k$, dove $H'^k \cong H^k(B)$ è contenuto in $Z^k$, e $\delta$ manda $J^k$ su $I^{k+1}$ senza nucleo. Quindi $B$ è la somma diretta del complesso $H'$, con $\delta = 0$, e dei complessi $E_k = (J^k \xrightarrow{\delta} I^{k+1})$. Allora $A \otimes B$ è la somma diretta di $A \otimes H'$ e degli $A \otimes E_k$.

Ogni $A \otimes E_k$ non ha coomologia. Scrivi $x'$ per $\delta x \in I^{k+1}$, dove $x \in J^k$, e poni $h(a \otimes x') = (-1)^{|a|} a \otimes x$ e $h(a \otimes x) = 0$. Una verifica con l'@eq:cup-tensor-delta dà $\delta h + h \delta = 1$, quindi ogni cociclo $z$ è $\delta (h z)$. Il modulo $H'^k$ è libero e lì $\delta = 0$, quindi $A \otimes H'$ è una somma diretta di copie di $A$ con gradi traslati. Quindi $H(A \otimes H') = H(A) \otimes H'$. L'inclusione $H' \to B$ induce $H' \cong H(B)$, e il lemma segue.
:::

::: proof (Dimostrazione del @thm:cup-kunneth)
La dimostrazione ha tre passi.

1. *Celle.* Il prodotto $X \times Y$ è un complesso CW con le celle $e \times f$, per le celle $e$ di $X$ e $f$ di $Y$ [@hatcher2002, Teorema A.6]. Con opportuni orientamenti il suo bordo cellulare è $d(e \times f) = d e \times f + (-1)^{|e|} e \times d f$ [@hatcher2002, Sezione 3.B]. Quindi l'applicazione $e \times f \mapsto e \otimes f$ è un isomorfismo di complessi catenali $C^{\mathrm{CW}}_\bullet(X \times Y) \cong C^{\mathrm{CW}}_\bullet(X) \otimes C^{\mathrm{CW}}_\bullet(Y)$.
2. *Duali.* I gruppi sono liberi di rango finito, quindi il duale di un prodotto tensoriale è il prodotto tensoriale dei duali. L'elemento della base duale $(e \times f)^*$ va in $e^* \otimes f^*$, e i cobordi corrispondono per l'@eq:cup-tensor-delta. Questo dà $C^\bullet_{\mathrm{CW}}(X \times Y; R) \cong A \otimes_R B$, con $A = C^\bullet_{\mathrm{CW}}(X; R)$ e $B = C^\bullet_{\mathrm{CW}}(Y; R)$.
3. *Coomologia.* Per la parte 2 della @prop:coh-cellular, $H(A) \cong H^*(X; R)$ e $H(B) \cong H^*(Y; R)$, che è libero. Per il @lem:cup-split, l'applicazione $[a] \otimes [b] \mapsto [a \otimes b]$ è un isomorfismo $H(A) \otimes_R H(B) \to H^*(X \times Y; R)$.

L'isomorfismo nella parte 2 della @prop:coh-cellular non è naturale, quindi i passi danno un isomorfismo di gruppi ma non dimostrano che è $\mu$. Che $\mu$ stesso è biiettivo è dimostrato in [@hatcher2002, Teorema 3.15]. La sua dimostrazione tratta tutti e due i membri come teorie di coomologia in $X$, con $\mu$ un'applicazione naturale fra loro, e procede per induzione sulle celle. Per la @prop:cup-cross-ring, $\mu$ conserva i prodotti.
:::

Su $\mathbb{Z}$ senza ipotesi su $Y$, esiste una successione esatta, naturale in $X$ e $Y$,
$$ 0 \to \bigoplus_{i+j=n} H^i(X) \otimes H^j(Y) \xrightarrow{\mu} H^n(X \times Y) \to \bigoplus_{i+j=n+1} \operatorname{Tor}(H^i(X), H^j(Y)) \to 0 $$ {#eq:cup-kunneth-tor}
per complessi CW finiti $X$ e $Y$ [@hatcher2002, Sezione 3.B]. Si scinde, ma lo spezzamento non è naturale. Il termine con $\operatorname{Tor}$ della @def:coh-tor ha lo stesso ruolo che ha nel teorema dei coefficienti universali. Per $X = Y = \mathbb{R}P^2$ dà $H^3(X \times Y) \cong \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$, una classe che non è un prodotto cross.

## Il toro di dimensione n

Sia $T^n = S^1 \times \cdots \times S^1$, con le proiezioni $p_i \colon T^n \to S^1$. Sia $u \in H^1(S^1)$ il generatore duale del laccio della circonferenza, e sia $\alpha_i = p_i^* u$. Per un sottoinsieme $S = \{ i_1 < \cdots < i_k \}$ di $\{ 1, \ldots, n \}$, poni $\alpha_S = \alpha_{i_1} \cdots \alpha_{i_k}$, con $\alpha_\emptyset = 1$.

::: proposition prop:cup-tn (L'anello del toro) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
Le classi $\alpha_S$ con $|S| = k$ formano una base di $H^k(T^n)$, e
$$ \alpha_i \alpha_j = - \alpha_j \alpha_i , \qquad \alpha_i^2 = 0 . $$
Quindi $H^*(T^n)$ è l'algebra esterna $\Lambda_{\mathbb{Z}}[\alpha_1, \ldots, \alpha_n]$, e $H^k(T^n) \cong \mathbb{Z}^{\binom{n}{k}}$.
:::

::: proof
Le relazioni valgono in un anello graduato commutativo per elementi di grado $1$, tranne $\alpha_i^2 = 0$, che è $p_i^*(u^2) = 0$ poiché $H^2(S^1) = 0$. Per la base usa l'induzione su $n$; il caso $n = 1$ è la circonferenza. Scrivi $T^n = T^{n-1} \times S^1$, e sia $q \colon T^n \to T^{n-1}$ la proiezione. L'anello $H^*(S^1)$ è libero con base $1$, $u$. Per il @thm:cup-kunneth, ogni classe di $T^n$ è in modo unico $x \times 1 + y \times u$ con $x, y \in H^*(T^{n-1})$. Ora $x \times 1 = q^* x$ e $1 \times u = \alpha_n$. Le classi $q^* \alpha_S$ sono le $\alpha_S$ per $S \subseteq \{ 1, \ldots, n - 1 \}$, poiché $p_i \circ q$ è la $i$-esima proiezione. Quindi la base è data dalle $\alpha_S$ e dalle $\alpha_S \alpha_n = \alpha_{S \cup \{ n \}}$, che insieme sono tutte le $\alpha_S$.
:::

Per $n = 2$ questo è di nuovo la @prop:cup-torus, con $\alpha_1 \alpha_2$ generatore di $H^2(T^2)$. L'anello è l'algebra esterna della @def:wedge-exterior-algebra costruita su $\mathbb{Z}$ al posto di un campo: la base $e_S$ di $\Lambda V$ e i segni della parte 4 della @prop:wedge-product-rules corrispondono alle $\alpha_S$. La stessa dimostrazione con coefficienti in un anello $R$ dà $H^*(T^n; R) = \Lambda_R[\alpha_1, \ldots, \alpha_n]$.

::: check chk:cup-kunneth
1. Usa il @thm:cup-kunneth per determinare $H^*(S^2 \times S^4)$ con i suoi prodotti, e confrontalo con $H^*(S^6)$.
2. In $H^*(T^3)$, calcola $(\alpha_1 + \alpha_2)(\alpha_2 + \alpha_3)(\alpha_1 + \alpha_3)$.
3. Determina $H^*(\mathbb{R}P^2 \times \mathbb{R}P^2; \mathbb{Z}/2)$ come spazio vettoriale in ogni grado.
:::
