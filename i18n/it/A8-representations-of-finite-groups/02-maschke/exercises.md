---
title: Esercizi
source: content/A8-representations-of-finite-groups/02-maschke/exercises.md
source_hash: "1e613d00"
translator: agent
reviewed_by: ""
---

::: exercise exr:msk-swap-average {level=1}
Il gruppo $C_2 = \{1, s\}$ agisce su $\mathbb{R}^2$ tramite lo scambio $s(x, y) = (y, x)$, e sia $W$ la retta di $(1, 1)$.

1. Trova la proiezione $\pi$ su $W$ lungo la retta di $(1, 2)$.
2. Calcola $\bar{\pi} = \frac{1}{2}(\pi + s\pi s)$ e verifica che il suo nucleo sia la retta di $(1, -1)$.
:::

::: exercise exr:msk-nilpotent-f3 {level=1}
In $\mathbb{F}_3[C_3]$ con $C_3 = \{1, g, g^2\}$, sia $N = 1 + g + g^2$. Dimostra che $N^2 = 0$ e che $gN = N$. Deduci che la retta di $N$ nella rappresentazione regolare non ha un complemento invariante.
:::

::: exercise exr:msk-regular-invariants {level=1}
Il gruppo $G$ agisce su $k[G]$ per moltiplicazione a sinistra. Dimostra che i vettori invarianti sono i multipli di $N = \sum_g g$, in ogni caratteristica. Quando $\operatorname{char} k \nmid |G|$, trova $\rho(e)$ applicato a $1$.
:::

::: exercise exr:msk-square-vertices {level=1}
Il gruppo $D_4$ agisce sui $4$ vertici di un quadrato. Conta i vertici fissati da ciascuno degli $8$ elementi. Usa questi numeri per trovare il numero di orbite sui vertici e sulle coppie ordinate di vertici. Deduci che $\mathbb{C}^4$ è una somma di tre rappresentazioni irriducibili non equivalenti.
:::

::: exercise exr:msk-converse-augmentation {level=2}
Sia $\operatorname{char} k = p$ che divide $|G|$. L'ideale di aumentazione $I = \ker\varepsilon$ è il nucleo di $\varepsilon(\sum_g a_g g) = \sum_g a_g$. Dai una seconda dimostrazione della @prop:msk-converse mostrando che $I$ non ha un complemento invariante in $k[G]$. Suggerimento: un complemento è una retta sulla quale ogni $g \in G$ agisce come identità.
:::

::: exercise exr:msk-invariants-dim {level=2}
Completa due passaggi legati alla @prop:msk-invariants-dim.

1. Sia $P$ una proiezione di uno spazio $V$ di dimensione finita. Dimostra che $V = \operatorname{im} P \oplus \ker P$ e che $\operatorname{tr} P = \operatorname{rank} P$ in $k$.
2. Usa l'@eq:msk-hom-dim e la @prop:msk-diagonalizable per dimostrare che $\dim\operatorname{Hom}_G(V, W) = \dim\operatorname{Hom}_G(W, V)$ su $\mathbb{C}$.
:::

::: exercise exr:msk-diagonalizable {level=2}
Dai una seconda dimostrazione della @prop:msk-diagonalizable: poni $\rho$ in forma unitaria e usa il teorema spettrale per operatori normali di A2, Capitolo 9. Poi dimostra che l'enunciato non vale per lo scorrimento su $\mathbb{F}_2$ e per la rotazione di $120^\circ$ su $\mathbb{R}$.
:::

::: exercise exr:msk-unitary-subgroup {level=2}
Sia $G$ un sottogruppo finito di $GL_n(\mathbb{C})$. Dimostra che esiste una $P$ invertibile tale che $PGP^{-1} \subseteq U(n)$, il gruppo delle matrici unitarie. Enuncia e dimostra lo stesso fatto per un sottogruppo finito di $GL_n(\mathbb{R})$ e il gruppo ortogonale $O(n)$.
:::

::: exercise exr:msk-integers {level=2}
Il gruppo $\mathbb{Z}$ agisce su $\mathbb{C}^2$ tramite $\rho(n) = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$.

1. Verifica che $\rho$ è una rappresentazione e trova tutte le rette invarianti.
2. Dimostra che $\rho$ non è completamente riducibile e che non esiste un prodotto scalare invariante.
3. Quale passaggio della dimostrazione del @thm:msk-maschke non funziona?
:::

::: exercise exr:msk-c2-reps {level=2}
Sia $\operatorname{char} k \neq 2$ e $C_2 = \{1, g\}$. Poni $e_{\pm} = \frac{1}{2}(1 \pm g)$.

1. Dimostra che $e_+ + e_- = 1$, $e_+e_- = 0$ e $e_{\pm}^2 = e_{\pm}$.
2. Dimostra che ogni rappresentazione $V$ è $V_+ \oplus V_-$, dove $g$ agisce come $\pm 1$ su $V_{\pm}$.
3. Dimostra che $k[C_2] \cong k \times k$ come algebre.
:::

::: exercise exr:msk-s4-complement {level=2 compute=true}
Scrivi un programma che costruisca le $24$ matrici di permutazione di $S_4$ su $\mathbb{Q}^4$. Sia $\pi(x) = x_4(1, 1, 1, 1)$, la proiezione sulla retta di $(1, 1, 1, 1)$ lungo il sottospazio generato da $e_1, e_2, e_3$. Fai la media di $\pi$ su $S_4$ con l'@alg:msk-complement, stampa $\bar{\pi}$ e verifica che il suo nucleo sia lo spazio $V_0$ dei vettori di somma $0$.
:::

::: exercise exr:msk-lean {level=2 lean=true}
Mathlib enuncia il teorema di Maschke per un modulo `V` sull'algebra di gruppo `MonoidAlgebra k G`. L'ipotesi `NeZero (Nat.card G : k)` afferma che $|G| \neq 0$ in $k$. Dimostra l'enunciato con `MonoidAlgebra.Submodule.exists_isCompl`.

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  sorry
```
:::

::: lean exr:msk-lean
:::

::: exercise exr:msk-regular-wedderburn {level=3}
Dai una seconda dimostrazione del @thm:msk-regular dal @thm:artw-sum-of-squares. Dimostra che $M_n(\mathbb{C})$, come modulo sinistro su sé stesso, è la somma di $n$ copie dello spazio delle colonne $\mathbb{C}^n$. Dimostra che gli spazi delle colonne degli $r$ fattori sono irriducibili, non equivalenti a due a due, e che ogni rappresentazione irriducibile è una di essi.
:::

::: exercise exr:msk-maschke-hom {level=3}
Dimostra il teorema di Maschke seguendo la via dell'@exr:ssm-maschke1899, nel linguaggio della @sec:msk-averaging. Sia $W \subseteq V$ e sia $q : V \to W$ lineare con $q|_W = \mathrm{id}_W$.

1. Dimostra che la restrizione $\operatorname{Hom}(V, W) \to \operatorname{End}(W)$ è un'applicazione equivariante suriettiva.
2. Applica l'operatore di media su $\operatorname{Hom}(V, W)$ a $q$. Dimostra che il risultato è un'applicazione equivariante che coincide con l'identità su $W$ e che è uguale a $\bar{\pi}$ dell'@eq:msk-average-projection.
:::

::: exercise exr:msk-multiplicity {level=3}
Siano $V$ e $V'$ rappresentazioni su $\mathbb{C}$, con molteplicità $m_i$ e $m'_i$ delle irriducibili $W_i$.

1. Dimostra che $\dim\operatorname{Hom}_G(V, V') = \sum_i m_im'_i$.
2. Dimostra che $V \cong V'$ esattamente quando $\dim\operatorname{Hom}_G(W_i, V) = \dim\operatorname{Hom}_G(W_i, V')$ per ogni $i$.
3. Trova $\dim\operatorname{End}_G(\mathbb{C}[G])$ in termini dei gradi.
:::

::: exercise exr:msk-quadrics {level=3}
Il gruppo $S_3$ permuta $x_1, x_2, x_3$ nello spazio di dimensione $6$ dei polinomi omogenei di grado $2$. Trova le tracce, le molteplicità delle rappresentazioni banale, segno e piano, e una base di ogni componente isotipica.
:::

::: exercise exr:msk-maschke1899 {level=4 source=maschke1899}
Maschke enunciò il suo teorema per matrici con un blocco di coefficienti nulli. Sia $\rho(g) = \begin{pmatrix} A(g) & B(g) \\ 0 & D(g) \end{pmatrix}$ una rappresentazione matriciale su $\mathbb{C}$.

1. Dimostra che $A$ e $D$ sono rappresentazioni e che $B(gh) = A(g)B(h) + B(g)D(h)$.
2. Poni $X = \frac{1}{|G|}\sum_h B(h)D(h)^{-1}$. Dimostra che $A(g)X - XD(g) = -B(g)$.
3. Deduci che $P = \begin{pmatrix} I & -X \\ 0 & I \end{pmatrix}$ rende ogni $P\rho(g)P^{-1}$ a blocchi diagonali.
:::

::: exercise exr:msk-weyl-compact {level=4 source=weyl1925}
Sia $T$ il gruppo circolare dei numeri complessi di valore assoluto $1$ e sia $\rho : T \to GL_n(\mathbb{C})$ continua. Per una funzione continua $f$ su $T$ poni $\int f = \frac{1}{2\pi}\int_0^{2\pi} f(e^{i\theta})\,d\theta$.

1. Dimostra che $\int f(zw)\,dz = \int f(z)\,dz$ per ogni $w \in T$.
2. Fai la media di un prodotto scalare con $\int$ e deduci che $\rho$ è completamente riducibile.
3. Dimostra che ogni rappresentazione continua irriducibile di $T$ ha grado $1$.
4. Spiega perché lo stesso metodo non funziona per $\mathbb{Z}$ nell'@exr:msk-integers.
:::
