---
title: Quali torsioni danno lo stesso gruppo
source: content/A3-groups/07-products/04-sdp-classify.md
source_hash: "bfcc4f77"
translator: agent
reviewed_by: ""
---

Un prodotto semidiretto $N \rtimes_\varphi H$ dipende dall'azione $\varphi$, e azioni diverse possono dare lo stesso gruppo. Prendiamo $N = \mathbb{Z}/7$ e $H = \mathbb{Z}/3$. Un'azione è determinata da $\varphi_1 = \mu_a$, la moltiplicazione per un elemento invertibile $a$, e deve soddisfare $\mu_a^3 = \mu_{a^3} = \mu_1$. Quindi $a^3 \equiv 1 \pmod 7$, il che dà $a = 1$, $2$ oppure $4$. L'elemento invertibile $a = 1$ dà il prodotto diretto $\mathbb{Z}/7 \times \mathbb{Z}/3 \cong \mathbb{Z}/21$. Gli elementi invertibili 2 e 4 danno due gruppi di ordine 21 non abeliani. Questa sezione mostra che questi due sono isomorfi e classifica i gruppi di ordine $pq$.

## Cambiare la torsione

::: proposition prop:sdp-isomorphic-twists (Torsioni isomorfe)
Siano $\varphi, \psi \colon H \to \operatorname{Aut}(N)$ omomorfismi. Supponiamo che esistano automorfismi $\alpha$ di $H$ e $\beta$ di $N$ tali che
$$ \psi_{\alpha(h)} = \beta \circ \varphi_h \circ \beta^{-1} \quad \text{per ogni } h \in H . $$ {#eq:sdp-twist}
Allora $F(n, h) = (\beta(n), \alpha(h))$ è un isomorfismo da $N \rtimes_\varphi H$ a $N \rtimes_\psi H$.
:::

::: proof
L'applicazione $F$ è una biiezione, poiché $\alpha$ e $\beta$ lo sono. Per due elementi,
$$ F\big((n_1, h_1)(n_2, h_2)\big) = F(n_1 \varphi_{h_1}(n_2), h_1 h_2) = (\beta(n_1) \, \beta(\varphi_{h_1}(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
In $N \rtimes_\psi H$,
$$ F(n_1, h_1) F(n_2, h_2) = (\beta(n_1) \, \psi_{\alpha(h_1)}(\beta(n_2)), \ \alpha(h_1) \alpha(h_2)) . $$
Per l'@eq:sdp-twist, $\psi_{\alpha(h_1)}(\beta(n_2)) = \beta(\varphi_{h_1}(n_2))$, quindi le due espressioni coincidono.
:::

I casi più usati sono due. Con $\beta$ l'identità, $\psi = \varphi \circ \alpha^{-1}$: si rinominano gli elementi di $H$. Con $\alpha$ l'identità, ogni $\psi_h$ è il coniugato di $\varphi_h$ per $\beta$ in $\operatorname{Aut}(N)$: si rinominano gli elementi di $N$.

Sia $H = \mathbb{Z}/m$. Un omomorfismo $\varphi \colon \mathbb{Z}/m \to \operatorname{Aut}(N)$ è determinato dall'automorfismo $a = \varphi_1$, che deve soddisfare $a^m = \mathrm{id}$, e allora $\varphi_h = a^h$. Sia $\psi_1 = a^k$ con $\gcd(k, m) = 1$, e sia $l$ un inverso di $k$ modulo $m$. L'automorfismo $\alpha(h) = lh$ di $\mathbb{Z}/m$ dà $\psi_{\alpha(1)} = a^{kl} = a = \varphi_1$. Quindi l'@eq:sdp-twist vale con $\beta = \mathrm{id}$. A parole: i generatori $a$ e $a^k$ dello stesso sottogruppo ciclico di $\operatorname{Aut}(N)$ danno prodotti isomorfi. Per $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ si ha $4 = 2^2$ e $\gcd(2, 3) = 1$, quindi gli elementi invertibili 2 e 4 danno lo stesso gruppo.

## Gruppi di ordine pq

Il Capitolo 5 ha dimostrato che un gruppo di ordine $pq$, con primi $p < q$ e $p \nmid q - 1$, è ciclico (@prop:syl-order-pq-cyclic). I prodotti semidiretti risolvono l'altro caso.

::: proposition prop:sdp-order-pq (Gruppi di ordine pq)
Siano $p < q$ primi con $p \mid q - 1$. A meno di isomorfismo esistono esattamente due gruppi di ordine $pq$: il gruppo ciclico $\mathbb{Z}/pq$ e un gruppo $\mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$ non abeliano, con $\varphi_1 = \mu_b$ per ogni $b$ di ordine $p$ in $U(q)$.
:::

::: proof
Sia $|G| = pq$. Il numero $n_q$ di $q$-sottogruppi di Sylow divide $p$ ed è $1$ modulo $q$, per i teoremi di Sylow del Capitolo 5. Poiché $p < q$, si ha $n_q = 1$ e il $q$-sottogruppo di Sylow $Q$ è normale. Sia $P$ un $p$-sottogruppo di Sylow. Per il teorema di Lagrange $P \cap Q = \{e\}$, e $|P| \cdot |Q| = pq$, quindi $P$ è un complemento di $Q$. Entrambi sono ciclici di ordine primo (@cor:cos-prime-order). Per il @thm:sdp-internal-semidirect, $G \cong \mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$ per un opportuno $\varphi$.

Per la @prop:hom-aut-cyclic, $\operatorname{Aut}(\mathbb{Z}/q) = \{\mu_a : a \in U(q)\} \cong U(q)$. Quindi $\varphi_1 = \mu_a$ con $a^p = 1$ in $U(q)$. Se $a = 1$, allora $G \cong \mathbb{Z}/q \times \mathbb{Z}/p \cong \mathbb{Z}/pq$ per il @thm:sdp-crt.

Sia $a \neq 1$. Gli elementi $x$ di $U(q)$ con $x^p = 1$ sono radici del polinomio $x^p - 1$ sul campo $\mathbb{Z}/q$. Un polinomio di grado $p$ su un campo ha al più $p$ radici, per il teorema del fattore, come su $\mathbb{R}$. Poiché $p$ divide $|U(q)| = q - 1$, il teorema di Cauchy (@thm:act-cauchy) dà un elemento $b$ di ordine $p$ in $U(q)$. Le sue $p$ potenze sono radici, quindi le radici sono esattamente gli elementi di $\langle b \rangle$. Perciò $a = b^k$ con $0 < k < p$, e $\gcd(k, p) = 1$. Per la discussione dopo la @prop:sdp-isomorphic-twists, $a$ e $b$ danno prodotti isomorfi. Quindi $G$ è isomorfo al prodotto per $b$.

Questo prodotto non è abeliano: $(0, 1)(1, 0) = (b, 1)$, mentre $(1, 0)(0, 1) = (1, 1)$, e $b \neq 1$. Quindi i due gruppi non sono isomorfi, ed entrambi esistono.
:::

::: example ex:sdp-order-pq (Ordini piccoli)
1. Ordine 6, con $p = 2$ e $q = 3$: i gruppi sono $\mathbb{Z}/6$ e $\mathbb{Z}/3 \rtimes \mathbb{Z}/2 \cong S_3$.
2. Ordine $2q$ per un primo dispari $q$: l'elemento di ordine 2 in $U(q)$ è $-1$, quindi i gruppi sono $\mathbb{Z}/2q$ e il gruppo diedrale $D_q$, per la @prop:sdp-dihedral.
3. Ordine 21: i gruppi sono $\mathbb{Z}/21$ e $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ con $\varphi_1 = \mu_2$. Il secondo ha un elemento di ordine 1, sei di ordine 7 e quattordici di ordine 3. È il sottogruppo del gruppo affine di $\mathbb{Z}/7$ formato dalle applicazioni $x \mapsto ax + b$ con $a \in \{1, 2, 4\}$.
4. Ordine $39 = 3 \cdot 13$: qui $3 \mid 12$, quindi esistono due gruppi di ordine 39. Ordine $35 = 5 \cdot 7$: qui $5 \nmid 6$, quindi ogni gruppo di ordine 35 è ciclico.
:::

## Sedici elementi

La proposizione non afferma che torsioni diverse diano sempre gruppi diversi, né che gruppi uguali richiedano torsioni correlate dall'@eq:sdp-twist. Per i casi piccoli un computer può confrontare i gruppi. Sia $N = \mathbb{Z}/8$ e $H = \mathbb{Z}/2$. Qui $\operatorname{Aut}(\mathbb{Z}/8) \cong U(8) = \{1, 3, 5, 7\}$, e ogni elemento di $U(8)$ elevato al quadrato dà 1. Quindi ogni $a \in U(8)$ dà un'azione $\varphi_1 = \mu_a$, e ci sono quattro prodotti semidiretti $G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$. Il gruppo $U(8)$ è abeliano, quindi il coniugio in $\operatorname{Aut}(N)$ non cambia nulla, e $\operatorname{Aut}(\mathbb{Z}/2)$ è banale. Perciò la @prop:sdp-isomorphic-twists non ne mette in relazione nessuna coppia.

Il pacchetto `products` costruisce i quattro gruppi e conta:

| $a$ | centro | elementi di ordine 2 | elementi di ordine 8 | il gruppo |
| --- | --- | --- | --- | --- |
| 1 | 16 | 3 | 8 | $\mathbb{Z}/8 \times \mathbb{Z}/2$ |
| 3 | 2 | 5 | 4 | non abeliano |
| 5 | 4 | 3 | 8 | non abeliano |
| 7 | 2 | 9 | 4 | $D_8$ |

Due gruppi con conteggi diversi non sono isomorfi, poiché un isomorfismo conserva i centri e gli ordini. Quindi i quattro gruppi sono a due a due non isomorfi (@exr:sdp-eight-by-two). L'ultima riga è il gruppo diedrale dell'ottagono, per la @prop:sdp-dihedral. I quattro prodotti sono quattro dei quattordici gruppi di ordine 16.

::: check chk:sdp-classify
1. Elenca gli $a \in U(13)$ con $a^3 = 1$ e indica quali di essi danno prodotti isomorfi $\mathbb{Z}/13 \rtimes \mathbb{Z}/3$.
2. Quanti gruppi di ordine 15 esistono? Di ordine 57?
3. In $G_7 = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$, calcola $(1, 1)^2$ e $(0, 1)(1, 0)(0, 1)^{-1}$.
:::
