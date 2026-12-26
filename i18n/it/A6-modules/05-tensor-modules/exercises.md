---
title: Esercizi
source: content/A6-modules/05-tensor-modules/exercises.md
source_hash: "e1d5aac0"
translator: agent
reviewed_by: ""
---

::: exercise exr:tnsm-cyclic-pairs {level=1}
1. Trova $\mathbb{Z}/8 \otimes \mathbb{Z}/12$, $\mathbb{Z}/9 \otimes \mathbb{Z}/10$ e $\mathbb{Z}/15 \otimes \mathbb{Z}/25$.
2. Trova l'ordine di $3 \otimes 5$ in $\mathbb{Z}/8 \otimes \mathbb{Z}/12$.
3. Quanti dei $96$ tensori puri $a \otimes b$ in $\mathbb{Z}/8 \otimes \mathbb{Z}/12$ che valgono $0$?
:::

::: exercise exr:tnsm-q-qz {level=1}
1. Dimostra che $\mathbb{Q} \otimes \mathbb{Q}/\mathbb{Z} = 0$, benché $\mathbb{Q}/\mathbb{Z}$ sia infinito.
2. Calcola $\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/7)$ e $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Z}/7$.
:::

::: exercise exr:tnsm-reals {level=1}
Facciamo agire $\mathbb{R}$ su $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$ attraverso il fattore di destra, $c(a \otimes b) = a \otimes cb$.

1. Dimostra che $\mathbb{R} \otimes_{\mathbb{Q}} \mathbb{R}$ non ha dimensione finita su $\mathbb{R}$. Usa il fatto che $\mathbb{R}$ ha dimensione infinita su $\mathbb{Q}$, poiché $\mathbb{Q}$ è numerabile e $\mathbb{R}$ no.
2. Dimostra che $\sqrt 2 \otimes 1 \neq 1 \otimes \sqrt 2$, mentre $2 \otimes 1 = 1 \otimes 2$.
:::

::: exercise exr:tnsm-pure-tensor {level=1}
In $\mathbb{Z}^2 \otimes \mathbb{Z}^2$, con la base $e_i \otimes f_j$ del @thm:tnsm-free:

1. Scrivi $2\, e_1 \otimes f_1 + 3\, e_1 \otimes f_2 + 4\, e_2 \otimes f_1 + 6\, e_2 \otimes f_2$ come tensore puro $x \otimes y$ con $x, y \in \mathbb{Z}^2$.
2. Dimostra che $e_1 \otimes f_2 + e_2 \otimes f_1$ non è un tensore puro.
3. Dimostra che $2\, e_1 \otimes f_1 + 2\, e_2 \otimes f_2$ non è un tensore puro in $\mathbb{Z}^2 \otimes \mathbb{Z}^2$, ma che la sua immagine in $(\mathbb{Z}/2)^2 \otimes (\mathbb{Z}/2)^2$ lo è.
:::

::: exercise exr:tnsm-base-change-group {level=1}
Sia $M = \mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}^2$. Calcola la dimensione del cambiamento di base di $M$ a $\mathbb{Q}$, a $\mathbb{F}_2$, a $\mathbb{F}_3$ e a $\mathbb{F}_5$.
:::

::: exercise exr:tnsm-poly-mod-n {level=2}
1. Dimostra che $\mathbb{Z}[x] \otimes_{\mathbb{Z}} \mathbb{Z}/n \cong (\mathbb{Z}/n)[x]$ come anelli.
2. Sia $A = \mathbb{Z}[x]/(x^2 + x + 1)$. Descrivi l'anello $A \otimes_{\mathbb{Z}} \mathbb{F}_p$ per $p = 2$, $3$ e $7$, come nell'@ex:tnsm-gaussian-mod-p. Per $p = 7$, scrivi i due idempotenti.
:::

::: exercise exr:tnsm-groups-two {level=2}
1. Usa l'@alg:tnsm-groups per trovare i fattori invarianti di $(\mathbb{Z}/6 \oplus \mathbb{Z}/36) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/24)$ e il suo ordine.
2. Siano $A$ e $B$ gruppi abeliani finiti. Dimostra che $A \otimes B = 0$ esattamente quando $|A|$ e $|B|$ sono coprimi.
3. Dimostra che $A \otimes A \cong A$ per un gruppo ciclico finito $A$, e trova un gruppo abeliano finito $A$ tale che $A \otimes A \not\cong A$.
:::

::: exercise exr:tnsm-qi-qi {level=2}
1. Dimostra che $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(i) \cong \mathbb{Q}(i) \times \mathbb{Q}(i)$, e trova i due idempotenti in termini di $1 \otimes 1$ e $i \otimes i$.
2. Dimostra che $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2)$ è un campo di grado $4$ su $\mathbb{Q}$.
3. Calcola $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$ e $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{C}$.
:::

::: exercise exr:tnsm-compute {level=2 compute=true}
Con `FieldFactors` in `examples/A6/tensor`, oppure con un programma tuo che segue l'@alg:tnsm-fields, scrivi ogni prodotto tensoriale come prodotto di campi, e indica lo spostamento $s$ e i fattori $h_i$.

1. $K \otimes_{\mathbb{Q}} K$ con $K = \mathbb{Q}(\sqrt[4]{2}) = \mathbb{Q}[x]/(x^4 - 2)$.
2. $K \otimes_{\mathbb{Q}} K$ con $K = \mathbb{Q}[x]/(x^4 + 1)$.
3. $\mathbb{Q}(\sqrt[3]{2}) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt{-3})$ e $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt[4]{2})$.
4. In quali dei quattro casi il prodotto tensoriale è un campo, e in quali è un prodotto di copie di un campo?
:::

::: exercise exr:tnsm-lean {level=2 lean=true}
In Mathlib, `TensorProduct.lid R M : R ⊗[R] M ≃ₗ[R] M` è l'isomorfismo della @prop:tnsm-unit, e `TensorProduct.lid_tmul` afferma che questo isomorfismo manda `r ⊗ₜ m` in `r • m`. Un gruppo abeliano è un $\mathbb{Z}$-modulo in Mathlib, tramite l'istanza `AddCommGroup.toIntModule`. Dimostra che $\mathbb{Z} \otimes_{\mathbb{Z}} M \cong M$ per ogni gruppo abeliano $M$, e che l'isomorfismo manda $3 \otimes m$ in $3m$.

```lean
open scoped TensorProduct

example (M : Type*) [AddCommGroup M] : ℤ ⊗[ℤ] M ≃ₗ[ℤ] M :=
  sorry

example (M : Type*) [AddCommGroup M] (m : M) :
    TensorProduct.lid ℤ M ((3 : ℤ) ⊗ₜ m) = (3 : ℤ) • m :=
  sorry
```
:::

::: exercise exr:tnsm-quaternions {level=3}
Sia $\mathbb{H}$ l'algebra dei quaternioni, un'$\mathbb{R}$-algebra con base $1, i, j, k$. Sia $\rho : \mathbb{H} \to M_2(\mathbb{C})$ l'applicazione $\mathbb{R}$-lineare tale che
$$ \rho(1) = I_2, \quad \rho(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \quad \rho(j) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \rho(k) = \rho(i)\rho(j) . $$

1. Dimostra che $\rho$ è un omomorfismo di $\mathbb{R}$-algebre.
2. Dimostra che esiste un omomorfismo di $\mathbb{R}$-algebre $h : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \to M_2(\mathbb{C})$ tale che $h(z \otimes q) = z\rho(q)$. Il punto 3 del @thm:tnsm-algebra non si applica, poiché $M_2(\mathbb{C})$ non è commutativo, quindi verifica direttamente il prodotto.
3. Dimostra che $h$ è un isomorfismo, cosicché $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong M_2(\mathbb{C})$.
:::

::: exercise exr:tnsm-number-fields-reals {level=3}
Sia $f \in \mathbb{Q}[x]$ monico e irriducibile di grado $n$, con $r$ radici reali e $2c$ radici non reali, e sia $K = \mathbb{Q}[x]/(f)$.

1. Dimostra che $K \otimes_{\mathbb{Q}} \mathbb{R} \cong \mathbb{R}^r \times \mathbb{C}^c$ come anelli.
2. Calcola $r$ e $c$ per $x^3 - 2$, $x^4 - 2$ e $x^4 + 1$.
:::

::: exercise exr:tnsm-whitney1938 {level=4 source=whitney1938}
Whitney definì il prodotto tensoriale di due gruppi abeliani tramite generatori e relazioni, come nella @def:tnsm-tensor-product. Un gruppo abeliano è privo di torsione quando il suo unico elemento di ordine finito è $0$.

1. Siano $A$ e $B$ gruppi abeliani finitamente generati, con rango $r$ e $s$ e parti di torsione $A_t$ e $B_t$. Dimostra che $A \otimes B \cong \mathbb{Z}^{rs} \oplus B_t^r \oplus A_t^s \oplus (A_t \otimes B_t)$.
2. Siano $A$ e $B$ gruppi abeliani qualsiasi e sia $x \in A \otimes B$. Dimostra che $x$ è l'immagine di qualche $x' \in A' \otimes B'$, con $A' \subseteq A$ e $B' \subseteq B$ finitamente generati. Dimostra inoltre che se $x'$ va in $0$ in $A \otimes B$, allora va in $0$ in $A'' \otimes B''$ per certi $A'' \supseteq A'$ e $B'' \supseteq B'$ finitamente generati, contenuti in $A$ e $B$.
3. Usa il punto 2 per dimostrare che $A \otimes B$ è privo di torsione quando $A$ e $B$ lo sono.
:::

::: exercise exr:tnsm-lam1999 {level=4 source=lam1999}
L'esempio della @sec:tnsm-right-exact mostra che $\mathbb{Z}/2$ non è piatto: il prodotto tensoriale con $\mathbb{Z}/2$ non conserva le applicazioni iniettive. Questo esercizio mostra che $\mathbb{Q}$ è piatto su $\mathbb{Z}$.

1. Dimostra che ogni elemento di $\mathbb{Q} \otimes N$ è della forma $\frac1n \otimes y$ per un certo $n \geq 1$ e $y \in N$.
2. Dimostra che $\frac1n \otimes y = 0$ in $\mathbb{Q} \otimes N$ esattamente quando $ky = 0$ per un certo $k \geq 1$. Per un verso usa la @prop:tnsm-q-torsion; per l'altro, costruisci il gruppo $N_{\mathbb{Q}}$ delle frazioni $y/n$, come $\mathbb{Q}$ è costruito da $\mathbb{Z}$, e un'applicazione bilineare $\mathbb{Q} \times N \to N_{\mathbb{Q}}$.
3. Sia $f : M \to N$ un omomorfismo iniettivo di gruppi abeliani. Dimostra che $1 \otimes f : \mathbb{Q} \otimes M \to \mathbb{Q} \otimes N$ è iniettivo.
:::
