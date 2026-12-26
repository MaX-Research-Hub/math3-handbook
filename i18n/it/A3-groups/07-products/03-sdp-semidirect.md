---
title: Prodotti semidiretti
source: content/A3-groups/07-products/03-sdp-semidirect.md
source_hash: "c2a98e68"
translator: agent
reviewed_by: ""
---

Il gruppo $S_3$ ha il sottogruppo normale $N = A_3 = \langle (1\ 2\ 3) \rangle$ e il sottogruppo $H = \langle (1\ 2) \rangle$. La loro intersezione è $\{e\}$ e $NH = S_3$, ma $H$ non è normale, quindi $S_3$ non è il loro prodotto diretto. Ciononostante, ogni elemento di $S_3$ è un prodotto $nh$ in modo unico, e sappiamo moltiplicare questi prodotti. Spostiamo $h_1$ a destra di $n_2$:
$$ (n_1 h_1)(n_2 h_2) = n_1 (h_1 n_2 h_1^{-1}) \, h_1 h_2 . $$ {#eq:sdp-move}
Poiché $N$ è normale, $h_1 n_2 h_1^{-1}$ appartiene a $N$. Quindi il prodotto è determinato quando conosciamo $N$, $H$ e come $H$ agisce su $N$ per coniugio. In $S_3$ la trasposizione inverte il 3-ciclo: $(1\ 2)(1\ 2\ 3)(1\ 2)^{-1} = (1\ 3\ 2)$. Questo è il triangolo esterno invertito nel pannello destro della @fig:sdp-opening. Questa sezione costruisce un prodotto a partire da un'azione qualsiasi di questo tipo.

## Complementi

::: definition def:sdp-complement (Complemento)
Sia $N$ un sottogruppo normale di un gruppo $G$. Un **complemento** di $N$ è un sottogruppo $H$ di $G$ tale che $N \cap H = \{e\}$ e $NH = G$.
:::

Se $H$ è un complemento di $N$, allora ogni elemento di $G$ è un prodotto $nh$ con $n \in N$ e $h \in H$ in modo unico. Se $n_1 h_1 = n_2 h_2$, allora $n_2^{-1} n_1 = h_2 h_1^{-1}$ appartiene a $N \cap H = \{e\}$. L'applicazione $G/N \to H$ che manda la classe laterale $nhN = hN$ in $h$ è ben definita ed è un isomorfismo. Quindi un complemento è una copia di $G/N$ dentro $G$.

Per ogni $h \in H$, il coniugio per $h$ (@def:hom-conjugation) manda $N$ in $N$, poiché $N$ è normale. La sua restrizione
$$ \varphi_h \colon N \to N, \qquad \varphi_h(n) = h n h^{-1} $$
è un automorfismo di $N$. Inoltre $\varphi_{h_1 h_2} = \varphi_{h_1} \circ \varphi_{h_2}$, quindi $h \mapsto \varphi_h$ è un omomorfismo da $H$ a $\operatorname{Aut}(N)$. Con questa notazione, l'@eq:sdp-move diventa $(n_1 h_1)(n_2 h_2) = n_1 \varphi_{h_1}(n_2) \, h_1 h_2$.

## La costruzione

Ora partiamo da due gruppi e un omomorfismo, e costruiamo il gruppo.

::: definition def:sdp-semidirect (Prodotto semidiretto)
Siano $N$ e $H$ due gruppi, e sia $\varphi \colon H \to \operatorname{Aut}(N)$, $h \mapsto \varphi_h$, un omomorfismo. Il **prodotto semidiretto** $N \rtimes_\varphi H$ è l'insieme $N \times H$ con il prodotto
$$ (n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), \ h_1 h_2) . $$ {#eq:sdp-semidirect}
:::

Se ogni $\varphi_h$ è l'identità, allora l'@eq:sdp-semidirect è il prodotto della @def:sdp-direct-product, e $N \rtimes_\varphi H = N \times H$. Il simbolo $\rtimes$ unisce $\times$ al triangolo di $N \trianglelefteq G$, e la punta del triangolo è dal lato del fattore normale $N$. Quando $\varphi$ è chiaro dal contesto, scriviamo $N \rtimes H$.

::: theorem thm:sdp-semidirect-group (Il prodotto semidiretto è un gruppo)
Sia $G = N \rtimes_\varphi H$. Allora
1. $G$ è un gruppo, con elemento neutro $(e, e)$ e $(n, h)^{-1} = (\varphi_{h^{-1}}(n^{-1}), h^{-1})$;
2. $\hat N = \{(n, e)\}$ è un sottogruppo normale isomorfo a $N$, e $\hat H = \{(e, h)\}$ è un sottogruppo isomorfo a $H$ e complemento di $\hat N$;
3. il coniugio per $(e, h)$ agisce su $\hat N$ tramite $\varphi_h$: $(e, h)(n, e)(e, h)^{-1} = (\varphi_h(n), e)$.
:::

::: proof
Per l'associatività, moltiplichiamo tre elementi in entrambi i modi:
$$ \big((n_1, h_1)(n_2, h_2)\big)(n_3, h_3) = (n_1 \varphi_{h_1}(n_2) \varphi_{h_1 h_2}(n_3), \ h_1 h_2 h_3) , $$
$$ (n_1, h_1)\big((n_2, h_2)(n_3, h_3)\big) = (n_1 \varphi_{h_1}(n_2 \varphi_{h_2}(n_3)), \ h_1 h_2 h_3) . $$
Poiché $\varphi_{h_1}$ è un omomorfismo, $\varphi_{h_1}(n_2 \varphi_{h_2}(n_3)) = \varphi_{h_1}(n_2) \varphi_{h_1}(\varphi_{h_2}(n_3))$. Poiché $\varphi$ è un omomorfismo, $\varphi_{h_1} \circ \varphi_{h_2} = \varphi_{h_1 h_2}$. Quindi i due risultati coincidono. L'elemento $(e, e)$ è l'elemento neutro, poiché $\varphi_e$ è l'applicazione identità e $\varphi_h(e) = e$. Per l'inverso,
$$ (n, h)(\varphi_{h^{-1}}(n^{-1}), h^{-1}) = (n \varphi_h(\varphi_{h^{-1}}(n^{-1})), e) = (n n^{-1}, e) = (e, e) , $$
e un inverso destro in un insieme con un prodotto associativo e un elemento neutro è un inverso bilatero quando ogni elemento ne ha uno.

L'applicazione $(n, h) \mapsto h$ è un omomorfismo da $G$ su $H$, per la seconda componente dell'@eq:sdp-semidirect. Il suo nucleo è $\hat N$, quindi $\hat N$ è normale. Su $\hat N$ il prodotto è $(n_1, e)(n_2, e) = (n_1 n_2, e)$, e su $\hat H$ è $(e, h_1)(e, h_2) = (e, h_1 h_2)$. Quindi questi sono sottogruppi isomorfi a $N$ e $H$. La loro intersezione è $(e, e)$, e $(n, e)(e, h) = (n, h)$, quindi $\hat N \hat H = G$. Infine,
$$ (e, h)(n, e) = (\varphi_h(n), h) = (\varphi_h(n), e)(e, h) , $$
che è la terza affermazione.
:::

La costruzione percorre al contrario l'analisi della prima parte della sezione.

::: theorem thm:sdp-internal-semidirect (Gruppi con un complemento)
Sia $N$ un sottogruppo normale di $G$ con un complemento $H$, e sia $\varphi_h(n) = h n h^{-1}$. Allora l'applicazione $N \rtimes_\varphi H \to G$, $(n, h) \mapsto nh$, è un isomorfismo.
:::

::: proof
L'applicazione è una biiezione, per la scomposizione unica $g = nh$. È un omomorfismo per l'@eq:sdp-move: il prodotto $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$ viene mandato in $n_1 h_1 n_2 h_1^{-1} h_1 h_2 = (n_1 h_1)(n_2 h_2)$.
:::

Quindi un gruppo con un sottogruppo normale $N$ e un complemento $H$ è determinato, a meno di isomorfismo, da $N$, $H$ e dall'azione di $H$ su $N$. Il prodotto diretto è il caso in cui ogni $\varphi_h$ è l'identità, cioè quando $H$ è anch'esso normale (@exr:sdp-projection).

## Calcoli in un prodotto semidiretto

Un programma può moltiplicare in $N \rtimes_\varphi H$ a partire dalle tabelle di $N$ e $H$ e da una tabella degli automorfismi $\varphi_h$.

::: algorithm alg:sdp-multiply (Moltiplicazione in un prodotto semidiretto)
Ingressi: le tabelle di Cayley di $N$ e $H$, una tabella $\Phi$ con $\Phi[h][n] = \varphi_h(n)$, e due coppie $(n_1, h_1)$ e $(n_2, h_2)$. Output: il loro prodotto.

1. Cerca $m = \Phi[h_1][n_2]$, l'immagine $\varphi_{h_1}(n_2)$.
2. Restituisci $(n_1 m, \ h_1 h_2)$, con entrambi i prodotti letti dalle tabelle.
:::

```go file=examples/A3/products/products.go region=multiply
n := s.N[x.N][s.Phi[x.H][y.N]] // n1 phi_h1(n2)
h := s.H[x.H][y.H]             // h1 h2
return Pair{n, h}
```

Il pacchetto `products` verifica che una tabella $\Phi$ sia un'azione per automorfismi prima di costruire il gruppo. Per esempio, $h \mapsto \mu_{2^h}$, la moltiplicazione per $2^h$, non è un'azione di $\mathbb{Z}/2$ su $\mathbb{Z}/7$, poiché $\mu_2 \circ \mu_2 = \mu_4$ non è l'identità. I test costruiscono $\mathbb{Z}/n \rtimes \mathbb{Z}/2$ per $n \leq 10$ e lo confrontano con il gruppo diedrale, come nel risultato seguente.

## Esempi

::: proposition prop:sdp-dihedral (Il gruppo diedrale)
Sia $n \geq 3$, e facciamo agire $\mathbb{Z}/2 = \{0, 1\}$ su $\mathbb{Z}/n$ tramite $\varphi_1(x) = -x$. Allora $D_n \cong \mathbb{Z}/n \rtimes_\varphi \mathbb{Z}/2$.
:::

::: proof
In $D_n$ il sottogruppo $N = \langle r \rangle$ delle rotazioni ha indice 2, quindi è normale per la @prop:hom-index-two. Il sottogruppo $H = \{e, s\}$ lo interseca in $\{e\}$, poiché $s$ non è una rotazione, e $|N| \cdot |H| = 2n$. Quindi $H$ è un complemento di $N$. Per la @prop:grp-dihedral-relations, $s r^k s^{-1} = r^{-k}$. Con l'isomorfismo $\mathbb{Z}/n \to N$, $k \mapsto r^k$, il coniugio per $s$ diventa $k \mapsto -k$. Applichiamo ora il @thm:sdp-internal-semidirect.
:::

La @fig:sdp-dihedral-twist mostra l'azione per il triangolo. La riflessione $s$ è uno specchio, e in uno specchio una rotazione antioraria diventa oraria.

::: figure fig:sdp-dihedral-twist {fig=a3-sdp-dihedral-twist width=0.9}
A sinistra: la rotazione $r$ sposta i vertici del triangolo in senso antiorario, $p_1 \to p_2 \to p_3$. A destra: dopo il coniugio per la riflessione $s$ rispetto alla retta tratteggiata, la rotazione li sposta in senso orario, $p_1 \to p_3 \to p_2$. Quindi $s r s^{-1} = r^{-1}$, e $\mathbb{Z}/2$ agisce su $\mathbb{Z}/3$ tramite $x \mapsto -x$.
:::

::: example ex:sdp-examples (Prodotti semidiretti)
1. *Il gruppo simmetrico.* Per $n \geq 2$, $A_n$ è normale in $S_n$ (@def:alt-alternating-group), e $\langle (1\ 2) \rangle$ è un complemento, poiché $(1\ 2)$ è una trasposizione. Quindi $S_n \cong A_n \rtimes \mathbb{Z}/2$, dove $\mathbb{Z}/2$ agisce su $A_n$ per coniugio con $(1\ 2)$. Per $n = 3$ si ritrova $D_3$.
2. *Il gruppo affine di $\mathbb{Z}/p$.* Sia $p$ un primo. Le applicazioni $f_{a,b}(x) = ax + b$ di $\mathbb{Z}/p$, con $a \in U(p)$ e $b \in \mathbb{Z}/p$, formano un gruppo con la composizione:
$$ f_{a_1, b_1} \circ f_{a_2, b_2} = f_{a_1 a_2, \ a_1 b_2 + b_1} . $$
Scriviamo $f_{a,b}$ come la coppia $(b, a)$. Allora la regola diventa $(b_1, a_1)(b_2, a_2) = (b_1 + a_1 b_2, a_1 a_2)$, che è l'@eq:sdp-semidirect per $\mathbb{Z}/p \rtimes U(p)$ con $\varphi_a = \mu_a$, moltiplicazione per $a$. Le traslazioni $f_{1,b}$ formano il fattore normale, e le applicazioni $f_{a,0}$ formano un complemento. Il gruppo ha ordine $p(p-1)$. La @fig:sdp-affine-line mostra tre dei suoi 20 elementi per $p = 5$.
3. *Le isometrie del piano.* Sia $E$ l'insieme delle applicazioni $x \mapsto Ax + b$ di $\mathbb{R}^2$, con $A$ una matrice ortogonale (@def:orthogonal-matrix) e $b \in \mathbb{R}^2$. Esse conservano le distanze. La composizione dà
$$ A_1(A_2 x + b_2) + b_1 = A_1 A_2 x + (A_1 b_2 + b_1) , $$
lo stesso schema del gruppo affine. Quindi $E \cong \mathbb{R}^2 \rtimes \mathrm{O}(2)$, dove $\mathrm{O}(2)$ agisce sul gruppo $\mathbb{R}^2$ delle traslazioni tramite $\varphi_A(b) = Ab$. Le traslazioni formano il fattore normale. Il coniugio della traslazione per $b$ con $x \mapsto Ax$ dà la traslazione per $Ab$. La @fig:sdp-plane-isometries mostra un elemento. G2 dimostra che ogni applicazione del piano che conserva le distanze ha questa forma.
:::

::: figure fig:sdp-affine-line {fig=a3-sdp-affine-line width=0.95}
Tre elementi del gruppo affine di $\mathbb{Z}/5$, con una freccia da $x$ alla sua immagine. La traslazione $x \mapsto x + 1$ è un 5-ciclo. La moltiplicazione $x \mapsto 2x$ fissa 0 ed è un 4-ciclo sugli altri. L'applicazione $x \mapsto 2x + 1$ fissa 4 e sposta gli altri resti nel 4-ciclo $(0\ 1\ 3\ 2)$.
:::

::: figure fig:sdp-plane-isometries {fig=a3-sdp-plane-isometries width=0.65}
L'isometria $x \mapsto Ax + b$ con $A$ la rotazione di un quarto di giro e $b = (3, 1)$. Il punto $x$ viene prima ruotato rispetto all'origine (tratteggiata) e poi traslato di $b$.
:::

::: check chk:sdp-semidirect
1. In $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ con $\varphi_1 = \mu_2$, calcola $(1, 1)(3, 1)$ e $(3, 1)(1, 1)$.
2. Nel gruppo affine di $\mathbb{Z}/5$, trova l'inverso di $x \mapsto 2x + 1$.
3. Per quali $a \in U(9)$ l'applicazione $h \mapsto \mu_{a^h}$ è un'azione di $\mathbb{Z}/3$ su $\mathbb{Z}/9$?
:::
