---
title: Esercizi
source: content/A9-lie-algebras/01-lie-algebras/exercises.md
source_hash: "cf06c988"
translator: agent
reviewed_by: ""
---

::: exercise exr:lalg-cross-basis {level=1}
Calcola i tre termini dell'identità di Jacobi per il prodotto vettoriale su $(\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3)$ e su $(\mathbf{e}_1, \mathbf{e}_1, \mathbf{e}_2)$. Spiega perché la @prop:lalg-jacobi-basis rende sufficiente il primo test.
:::

::: exercise exr:lalg-b2-table {level=1}
In $\mathfrak{b}_2$ prendi la base $a = E_{11}$, $n = E_{12}$, $d = E_{22}$.

1. Scrivi la tabella completa delle parentesi $[u, v]$ per $u, v \in \{a, n, d\}$.
2. Elenca le costanti di struttura non nulle nella base $x_1 = a$, $x_2 = n$, $x_3 = d$.
3. Trova l'algebra derivata $[\mathfrak{b}_2, \mathfrak{b}_2]$ e il centro $Z(\mathfrak{b}_2)$.
:::

::: exercise exr:lalg-dimensions {level=1}
Usa la @prop:lalg-classical-dimensions per trovare le dimensioni di $\mathfrak{so}_n$ e di $\mathfrak{sp}_{2n}$ per $n = 2$, $3$ e $4$. Verifica che $\mathfrak{so}_5$ e $\mathfrak{sp}_4$ hanno la stessa dimensione, e allo stesso modo $\mathfrak{so}_6$ e $\mathfrak{sl}_4$.
:::

::: exercise exr:lalg-dual-module {level=1}
Supponiamo che $\mathfrak{gl}_n$ agisca su $V = k^n$ per moltiplicazione per matrici, e su $V^*$ tramite $(x\varphi)(v) = -\varphi(xv)$, come nella @prop:lalg-new-modules.

1. Dimostra che la matrice di $x$ su $V^*$ nella base duale è $-x^{\mathsf T}$.
2. Verifica che $x \mapsto -x^{\mathsf T}$ è un omomorfismo $\mathfrak{gl}_n \to \mathfrak{gl}_n$, mentre $x \mapsto x^{\mathsf T}$ non lo è per $n = 2$ quando la caratteristica di $k$ non è $2$.
:::

::: exercise exr:lalg-dim-two {level=2}
Dai una seconda dimostrazione della @prop:lalg-dim-two usando l'algebra derivata. Sia $L$ di dimensione $2$ non abeliana.

1. Dimostra che $[L, L]$ è una retta $ky$.
2. Scegli $x$ in modo che $x, y$ sia una base. Dimostra che $[x, y] = cy$ con $c \ne 0$.
3. Sostituisci $x$ con un suo multiplo per ottenere $[x, y] = y$.
4. Usa la dimensione di $[L, L]$ per dimostrare di nuovo che $L$ non è isomorfa all'algebra abeliana.
:::

::: exercise exr:lalg-so3-cross {level=2}
Dai una seconda dimostrazione di $\widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}]$ nella @prop:lalg-so3-cross usando $\hat{\mathbf{v}} \mathbf{u} = \mathbf{v} \times \mathbf{u}$ e l'@eq:lalg-cross-jacobi. Dimostra che entrambe le matrici mandano ogni $\mathbf{u}$ in $(\mathbf{v} \times \mathbf{w}) \times \mathbf{u}$.
:::

::: exercise exr:lalg-derived-gl {level=2}
1. Dimostra che $[\mathfrak{sl}_n, \mathfrak{sl}_n] = \mathfrak{sl}_n$ per $n \ge 3$ su ogni campo. Usa $[E_{ij}, E_{jl}] = E_{il}$ per $i$, $j$, $l$ distinti.
2. Dimostra che $[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$ quando la caratteristica di $k$ non è $2$, e che è la retta $kh$ in caratteristica $2$.
3. Dimostra che $Z(\mathfrak{sl}_n)$ è $0$ quando la caratteristica non divide $n$, ed è $kI$ quando la divide. Osserva quali unità matriciali $E_{ij}$ usa la dimostrazione della @prop:lalg-derived-gl.
:::

::: exercise exr:lalg-heisenberg-center {level=2}
Sia $L$ l'algebra di Heisenberg con base $x, y, z$.

1. Dimostra che $Z(L) = [L, L] = kz$.
2. Sia $L$ che $\mathfrak{b}_2$ hanno un centro e un'algebra derivata di dimensione $1$. Dimostra che non sono isomorfe.
:::

::: exercise exr:lalg-der-two {level=2}
Sia $L$ con base $x, y$ e $[x, y] = y$. Dimostra che $\operatorname{Der} L$ ha dimensione $2$ e che ogni derivazione è interna.
:::

::: exercise exr:lalg-gl-split {level=2}
1. Supponi che la caratteristica di $k$ non divida $n$. Dimostra che l'applicazione $\mathfrak{gl}_n \to \mathfrak{sl}_n \times k$, $x \mapsto \left(x - \tfrac{1}{n}(\operatorname{tr} x) I, \ \operatorname{tr} x\right)$, è un isomorfismo di algebre di Lie, con $k$ abeliana.
2. Sia $k$ di caratteristica $2$. Usa le algebre derivate per dimostrare che $\mathfrak{gl}_2 \not\cong \mathfrak{sl}_2 \times k$.
:::

::: exercise exr:lalg-sl2-simple {level=3}
Dai una seconda dimostrazione del @thm:lalg-sl2-simple usando gli autovettori di $\operatorname{ad} h$.

1. Sia la caratteristica di $k$ diversa da $2$. Dimostra che $\operatorname{ad} h$ ha gli autovettori $e$, $h$, $f$ con i tre autovalori distinti $2$, $0$, $-2$.
2. Sia $I$ un ideale e $x = ae + bh + cf \in I$. Calcola $[h, x]$ e $[h, [h, x]]$. Dimostra che $ae$, $bh$ e $cf$ appartengono a $I$.
3. Concludi che un ideale non nullo contiene $e$, $h$ oppure $f$, e quindi che è $\mathfrak{sl}_2$.
4. Ora sia la caratteristica $2$. Dimostra che $x = e$, $y = f$, $z = h$ soddisfano le parentesi dell'algebra di Heisenberg.
:::

::: exercise exr:lalg-so4 {level=3}
Dai una seconda dimostrazione che $\mathfrak{so}_4 \cong \mathfrak{sl}_2 \times \mathfrak{sl}_2$ su $\mathbb{C}$. Sia $W = M_2(\mathbb{C})$.

1. Per $(a, b) \in \mathfrak{sl}_2 \times \mathfrak{sl}_2$ e $M \in W$ poni $\rho(a, b)M = aM - Mb$. Dimostra che $\rho$ è una rappresentazione di $\mathfrak{sl}_2 \times \mathfrak{sl}_2$ su $W$.
2. Poni $\beta(M, N) = \operatorname{tr} M \operatorname{tr} N - \operatorname{tr}(MN)$. Dimostra che $\beta$ è una forma bilineare simmetrica non degenere, con $\beta(M, M) = 2 \det M$.
3. Per matrici $2 \times 2$, $\operatorname{adj} N = (\operatorname{tr} N) I - N$ e $N \operatorname{adj} N = (\operatorname{adj} N) N = (\det N) I$. Dimostra che $\beta(M, N) = \operatorname{tr}(M \operatorname{adj} N)$, e quindi che $\beta(\rho(a, b)M, M) = 0$ per ogni $M$.
4. Deduci che $\rho$ è un isomorfismo di $\mathfrak{sl}_2 \times \mathfrak{sl}_2$ su $\mathfrak{so}(W, \beta)$, e che quest'algebra è una copia di $\mathfrak{so}_4$.
:::

::: exercise exr:lalg-heisenberg-der {level=3}
Sia $L$ l'algebra di Heisenberg con base $x, y, z$. Dimostra che $\operatorname{Der} L$ ha dimensione $6$ e che le derivazioni interne formano un sottospazio di dimensione $2$. Poi dimostra che l'applicazione che manda $D$ nell'applicazione indotta su $L/kz$ è suriettiva su $\mathfrak{gl}_2$, con le derivazioni interne come nucleo.
:::

::: exercise exr:lalg-so3-sl2r {level=3}
Dimostra che le algebre di Lie reali $\mathfrak{so}_3$ e $\mathfrak{sl}_2(\mathbb{R})$ non sono isomorfe.

1. Per un isomorfismo $\phi : L \to L'$, dimostra che $\operatorname{ad} x$ e $\operatorname{ad} \phi(x)$ hanno gli stessi autovalori.
2. Osserva che $\operatorname{ad} h$ ha l'autovalore $2$ in $\mathfrak{sl}_2(\mathbb{R})$.
3. Usa la @prop:lalg-so3-cross per dimostrare che in $\mathfrak{so}_3$ nessuna applicazione $\operatorname{ad} x$ ha un autovalore reale diverso da $0$. Suggerimento: $\mathbf{v} \times \mathbf{w}$ è ortogonale a $\mathbf{w}$.
:::

::: exercise exr:lalg-dim-three {level=4 source=erdmannwildon2006}
Dimostra che ogni algebra di Lie $L$ di dimensione $3$ su $\mathbb{C}$ è isomorfa esattamente a una delle seguenti.

1. L'algebra abeliana.
2. L'algebra di Heisenberg.
3. Il prodotto $L_2 \times \mathbb{C}$, dove $L_2$ ha base $x, y$ con $[x, y] = y$.
4. L'algebra con base $x, y, z$ e $[x, y] = y$, $[x, z] = y + z$, $[y, z] = 0$.
5. L'algebra $L_a$ con base $x, y, z$ e $[x, y] = y$, $[x, z] = az$, $[y, z] = 0$, per $a \ne 0$. Qui $L_a \cong L_b$ esattamente quando $b = a$ oppure $b = 1/a$.
6. $\mathfrak{sl}_2$.

Lavora per dimensione di $L' = [L, L]$. Per $\dim L' = 2$, dimostra prima che $L'$ è abeliana, usando $\operatorname{tr} \operatorname{ad}[u, v] = 0$ (@prop:lalg-adjoint). Per $\dim L' = 3$, dimostra che $Z(L) = 0$ e che qualche $\operatorname{ad} x$ ha un autovalore non nullo.
:::

::: exercise exr:lalg-su2 {level=4 source=stillwell2008}
Sia $SU(2)$ il gruppo delle matrici complesse $g$ di ordine $2$ con $g^{*} g = I$ e $\det g = 1$, dove $g^{*}$ è la trasposta coniugata. Sia $\mathfrak{su}_2$ lo spazio reale di quelle $x$ con $x^{*} = -x$ e $\operatorname{tr} x = 0$.

1. Dimostra che $e^{tx} \in SU(2)$ per $x \in \mathfrak{su}_2$ e $t \in \mathbb{R}$, e che $\mathfrak{su}_2$ è un'algebra di Lie reale di dimensione $3$.
2. Siano $\sigma_1$, $\sigma_2$, $\sigma_3$ le matrici con righe $(0, 1), (1, 0)$, righe $(0, -i), (i, 0)$ e righe $(1, 0), (0, -1)$. Poni $u_k = -\tfrac{i}{2} \sigma_k$. Dimostra che $[u_1, u_2] = u_3$, $[u_2, u_3] = u_1$ e $[u_3, u_1] = u_2$.
3. Deduci che $\mathfrak{su}_2 \cong \mathfrak{so}_3$ come algebre di Lie reali.
4. Dimostra che $-I$ appartiene al centro di $SU(2)$, mentre il centro di $SO(3)$ è $\{I\}$. Quindi i gruppi non sono isomorfi.
:::

::: exercise exr:lalg-sl3-compute {level=2 compute=true}
Usa l'@alg:lalg-structure-constants per calcolare le costanti di struttura di $\mathfrak{sl}_3$ nella base dei sei elementi $E_{ij}$ con $i \ne j$, seguiti da $h_1 = E_{11} - E_{22}$ e $h_2 = E_{22} - E_{33}$. Quante delle $64$ coppie ordinate hanno parentesi non nulla, quante delle $512$ costanti sono non nulle, e quali valori compaiono? Esegui l'@alg:lalg-jacobi sulla tabella.
:::

::: exercise exr:lalg-cross-lean {level=2 lean=true}
In Mathlib il prodotto vettoriale di due vettori `u v : Fin 3 → R` è `u ⨯₃ v`. Dimostra l'identità di Jacobi @eq:lalg-cross-jacobi in questa forma con `jacobi_cross`.

```lean
import Mathlib

open Matrix

example (u v w : Fin 3 → ℝ) :
    u ⨯₃ (v ⨯₃ w) + v ⨯₃ (w ⨯₃ u) + w ⨯₃ (u ⨯₃ v) = 0 := by
  sorry
```
:::
