---
title: Esercizi
source: content/A7-commutative-algebra/02-localization/exercises.md
source_hash: "e4a6ccad"
translator: agent
reviewed_by: ""
---

::: exercise exr:lclz-z6 {level=1}
Sia $S = \{1, 2, 4\}$ in $\mathbb{Z}/6$. Dimostra che l'applicazione $S^{-1}(\mathbb{Z}/6) \to \mathbb{Z}/3$ del @thm:lclz-universal è un isomorfismo. Trova $1/2$ e $5/4$ come elementi di $\mathbb{Z}/3$.
:::

::: exercise exr:lclz-odd {level=1}
Sia $S$ l'insieme dei numeri dispari. Dimostra che $S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$ e trova i suoi ideali primi con il @thm:lclz-prime-correspondence.
:::

::: exercise exr:lclz-nilpotent {level=1}
Dimostra che $A_f = 0$ esattamente quando $f$ è nilpotente.
:::

::: exercise exr:lclz-residue {level=1}
Trova i campi residui dei primi $(0)$, $(3)$, $(x)$ e $(3, x)$ di $\mathbb{Z}[x]$.
:::

::: exercise exr:lclz-away-quotient {level=2}
Dimostra la @prop:lclz-away-quotient. Costruisci l'applicazione inversa a partire dall'applicazione $A[x] \to A_f$ che manda $x$ in $1/f$.
:::

::: exercise exr:lclz-z12 {level=2}
Dimostra che $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ per un primo $p \mid n$, dove $p^e$ è la più grande potenza di $p$ che divide $n$. Elenca le localizzazioni di $\mathbb{Z}/12$ in tutti i suoi primi.
:::

::: exercise exr:lclz-radical {level=2}
Dimostra il punto 4 della @prop:lclz-operations: $S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$.
:::

::: exercise exr:lclz-support-qz {level=2}
Dimostra che $\operatorname{Supp}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z})$ è l'insieme dei primi non nulli e che questo insieme non è chiuso in $\operatorname{Spec}\mathbb{Z}$. Trova $\operatorname{Ann}(\mathbb{Q}/\mathbb{Z})$.
:::

::: exercise exr:lclz-ann-local {level=2}
Sia $M$ un $A$-modulo finitamente generato. Dimostra che $S^{-1}\operatorname{Ann}(M) = \operatorname{Ann}(S^{-1}M)$. Dimostra che questo non vale per $M = \mathbb{Q}/\mathbb{Z}$ e $S = \mathbb{Z} \setminus \{0\}$.
:::

::: exercise exr:lclz-domain-not-local {level=2}
Sia $k$ un campo. Dimostra che ogni localizzazione di $k \times k$ in un primo è un campo e che $k \times k$ non è un dominio d'integrità. Quindi essere un dominio d'integrità non è una proprietà locale.
:::

::: exercise exr:lclz-prime-correspondence {level=3}
Dimostra il @thm:lclz-prime-correspondence. Per un primo $\mathfrak{p}$ che non interseca $S$, mostra che $a/s \in S^{-1}\mathfrak{p}$ implica $a \in \mathfrak{p}$ e che $S^{-1}\mathfrak{p}$ è primo.
:::

::: exercise exr:lclz-fitting-generators {level=3}
Dimostra la @prop:lclz-fitting-generators nei due passi indicati dopo l'enunciato.
:::

::: exercise exr:lclz-product-fields {level=3}
Sia $A = \prod_{n \ge 1} \mathbb{F}_2$.

1. Dimostra che ogni elemento di $A$ è idempotente e che $A$ non è noetheriano.
2. Dimostra che ogni primo di $A$ è massimale e che $A_{\mathfrak{p}} \cong A/\mathfrak{p} \cong \mathbb{F}_2$ per ogni primo $\mathfrak{p}$.
:::

::: exercise exr:lclz-sqrt-5 {level=3}
Trova le fibre di $\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$ sopra $2$, $3$ e $5$, con i loro anelli delle fibre. Quali fibre contengono un nilpotente non nullo? Dimostra che il punto sopra $2$ è l'ideale $(2, 1 + \sqrt{-5})$.
:::

::: exercise exr:lclz-krull {level=4 source=krull1938}
Krull chiamò un anello noetheriano con un unico ideale massimale uno *Stellenring*, cioè anello di un luogo, e costruì la teoria della dimensione su questi anelli.

1. Dimostra che $\dim A = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$, dove l'estremo superiore è preso sugli ideali massimali $\mathfrak{m}$ di $A$.
2. Per $A = k[x_1, \dots, x_n]$ e l'ideale massimale $\mathfrak{m}$ di un punto $a \in k^n$, descrivi gli elementi di $A_{\mathfrak{m}}$ come funzioni vicino a $a$. Spiega perché il nome è appropriato.
:::

::: exercise exr:lclz-chevalley {level=4 source=chevalley1943}
Sia $V$ una varietà affine su un campo algebricamente chiuso $k$, con anello delle coordinate $A$, e sia $P$ un punto con ideale massimale $\mathfrak{m}$. Supponi che $A$ sia un dominio d'integrità con campo delle frazioni $K$. Una funzione razionale $f \in K$ è definita in $P$ quando $f = g/h$ con $g, h \in A$ e $h(P) \neq 0$.

1. Dimostra che $A_{\mathfrak{m}}$ è l'anello delle funzioni razionali definite in $P$. Questo è l'anello locale di $V$ in $P$, e fu Chevalley a chiamare locali questi anelli.
2. Dimostra che $\bigcap_{\mathfrak{m}} A_{\mathfrak{m}} = A$ dentro $K$: una funzione definita in ogni punto appartiene ad $A$.
:::

::: exercise exr:lclz-compute-360 {level=2 compute=true}
Usa l'@alg:lclz-zn-local e l'@alg:lclz-fraction per trovare le localizzazioni di $\mathbb{Z}/360$ nei suoi primi. Verifica che l'applicazione $\mathbb{Z}/360 \to \prod_p (\mathbb{Z}/360)_{(p)}$ è una biiezione e trova l'immagine di $100$.
:::

::: exercise exr:lclz-lean {level=2 lean=true}
In Mathlib la localizzazione di `R` in un primo `P` è `Localization.AtPrime P`. Dimostra la @prop:lclz-local cioè che questo anello è locale.

```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  sorry
```
:::
