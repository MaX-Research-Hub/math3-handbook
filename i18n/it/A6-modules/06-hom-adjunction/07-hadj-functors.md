---
title: Che cosa dà l'aggiunzione
source: content/A6-modules/06-hom-adjunction/07-hadj-functors.md
source_hash: "2bdc436e"
translator: agent
reviewed_by: ""
---

## Riconoscere l'esattezza con Hom

Il Capitolo 5 ha dimostrato che il prodotto tensoriale è esatto a destra e conserva le somme dirette, lavorando con generatori e relazioni. Questa sezione dimostra di nuovo entrambi i risultati a partire dal @thm:hadj-adjunction. La dimostrazione usa solo l'aggiunzione, il @thm:hadj-left-exact e la @prop:hadj-sums-products, quindi vale per ogni costruzione con la stessa proprietà. Il primo passo riconosce l'esattezza e gli isomorfismi dalle applicazioni verso tutti i moduli.

::: proposition prop:hadj-left-adjoint (Che cosa dà l'aggiunzione)
Siano $R$ e $S$ anelli e $M$ un $(S, R)$-bimodulo.

1. Una successione $A \xrightarrow{f} B \xrightarrow{g} C \to 0$ di $S$-moduli sinistri è esatta se, per ogni $S$-modulo sinistro $P$, la successione $0 \to \operatorname{Hom}(C, P) \xrightarrow{g^*} \operatorname{Hom}(B, P) \xrightarrow{f^*} \operatorname{Hom}(A, P)$ è esatta.
2. Un omomorfismo $u: X \to Y$ di $S$-moduli sinistri è un isomorfismo se $u^*: \operatorname{Hom}(Y, P) \to \operatorname{Hom}(X, P)$ è iniettivo e suriettivo per ogni $S$-modulo sinistro $P$.
3. Per ogni successione esatta $N' \to N \to N'' \to 0$ di $R$-moduli sinistri, la successione $M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0$ è esatta.
4. Per ogni famiglia $(N_i)_{i \in I}$ di $R$-moduli sinistri, l'applicazione $u: \bigoplus_i (M \otimes_R N_i) \to M \otimes_R \bigoplus_i N_i$ con componenti $1 \otimes \iota_i$ è un isomorfismo.
:::

::: proof
1. Prendiamo $P = C/g(B)$ e l'applicazione quoziente $\pi: C \to P$. Allora $g^*(\pi) = \pi g = 0$, quindi $\pi = 0$ e $g$ è suriettiva. Prendiamo $P = C$. Allora $gf = f^*(g^*(1_C)) = 0$. Prendiamo $P = B/f(A)$ e l'applicazione quoziente $\pi: B \to P$. Allora $f^*(\pi) = \pi f = 0$, quindi $\pi = g^*(h) = hg$ per qualche $h: C \to P$. Se $g(b) = 0$, allora $\pi(b) = h(g(b)) = 0$, quindi $b \in f(A)$.

2. Prendiamo $P = X$. Esiste $v: Y \to X$ con $u^*(v) = vu = 1_X$. Allora $u^*(uv) = uvu = u = u^*(1_Y)$. Poiché $u^*$ è iniettiva per $P = Y$, si ha $uv = 1_Y$.

3. Siano $a: N' \to N$ e $b: N \to N''$ le applicazioni, sia $P$ un $S$-modulo sinistro e poniamo $H = \operatorname{Hom}_S(M, P)$. Per il @thm:hadj-left-exact, la successione $0 \to \operatorname{Hom}_R(N'', H) \to \operatorname{Hom}_R(N, H) \to \operatorname{Hom}_R(N', H)$ è esatta. Gli isomorfismi $\Phi$ del @thm:hadj-adjunction mandano la successione
$$ 0 \to \operatorname{Hom}_S(M \otimes N'', P) \xrightarrow{(1 \otimes b)^*} \operatorname{Hom}_S(M \otimes N, P) \xrightarrow{(1 \otimes a)^*} \operatorname{Hom}_S(M \otimes N', P) $$
sulla precedente, e per il punto 3 di tale teorema, con $v = 1_P$, trasformano $(1 \otimes b)^*$ in $b^*$ e $(1 \otimes a)^*$ in $a^*$. Quindi questa successione è anch'essa esatta, per ogni $P$. Il punto 1 dà la tesi.

4. Sia $P$ un $S$-modulo sinistro e $H = \operatorname{Hom}_S(M, P)$. Esistono biiezioni
$$ \operatorname{Hom}_S\bigl(M \otimes \textstyle\bigoplus_i N_i, P\bigr) \cong \operatorname{Hom}_R\bigl(\textstyle\bigoplus_i N_i, H\bigr) \cong \prod_i \operatorname{Hom}_R(N_i, H) \cong \prod_i \operatorname{Hom}_S(M \otimes N_i, P) \cong \operatorname{Hom}_S\bigl(\textstyle\bigoplus_i (M \otimes N_i), P\bigr) , $$
per il @thm:hadj-adjunction e la @prop:hadj-sums-products. Seguiamo $f$ attraverso queste biiezioni. Per il punto 3 del @thm:hadj-adjunction, $f$ va in $(\Phi(f)\iota_i)_i = (\Phi(f(1 \otimes \iota_i)))_i$, poi in $(f(1 \otimes \iota_i))_i$, e infine in $fu$. Quindi la composizione è $u^*$, e il punto 2 dà la tesi.
:::

::: lean prop:hadj-left-adjoint
:::

I punti 3 e 4 costituiscono la seconda metà del @thm:tnsm-right-exact e della @prop:tnsm-direct-sums. Le prime metà seguono nello stesso modo dall'aggiunzione per i moduli destri (@exr:hadj-right-adjunction). La dimostrazione non ha mai usato la costruzione di $M \otimes_R N$. Quindi gli stessi risultati valgono per l'estensione degli scalari e per i moduli indotti: $S \otimes_R -$ e $\operatorname{Ind}_H^G$ conservano conuclei e somme dirette.

## L'altro lato

L'aggiunzione non dà altro. Il prodotto tensoriale può non conservare le applicazioni iniettive: $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ diventa $0$ dopo il prodotto tensoriale con $\mathbb{Z}/2$ (@sec:tnsm-right-exact). Dall'altro lato dell'aggiunzione, $\operatorname{Hom}_S(M, -)$ conserva i nuclei (@thm:hadj-left-exact) e i prodotti (@prop:hadj-sums-products), ma non i conuclei né le somme dirette infinite (@sec:hadj-hom).

::: check chk:hadj-functors
1. Sia $\varphi: R \to S$ un omomorfismo di anelli. Dimostra che $S \otimes_R \bigl(\bigoplus_i N_i\bigr) \cong \bigoplus_i (S \otimes_R N_i)$.
2. Nel punto 2 della @prop:hadj-left-adjoint, perché basta usare $P = X$ e $P = Y$?
3. Usa il punto 3 della @prop:hadj-left-adjoint, con $R = S = \mathbb{Z}$ e $M = \mathbb{Z}/4$, per calcolare $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ dalla successione esatta $\mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$.
:::
