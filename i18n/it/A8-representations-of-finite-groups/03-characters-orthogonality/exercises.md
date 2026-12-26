---
title: Esercizi
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/exercises.md
source_hash: "f210501d"
translator: agent
reviewed_by: ""
---

::: exercise exr:chor-regular-character {level=1}
Sia $\chi_{\mathrm{reg}}$ il carattere della rappresentazione regolare di $G$.

1. Usa le matrici dell'@alg:rgal-regular per dimostrare che $\chi_{\mathrm{reg}}(1) = |G|$ e $\chi_{\mathrm{reg}}(g) = 0$ per $g \ne 1$.
2. Per $S_3$, calcola $\langle \chi_{\mathrm{reg}}, \chi \rangle$ per i tre caratteri irriducibili, e verifica il risultato in ogni classe.
3. Dimostra che $\langle \chi_{\mathrm{reg}}, \chi_{\mathrm{reg}} \rangle = |G|$.
:::

::: exercise exr:chor-s3-permutation {level=1}
Sia $\pi$ il carattere di $S_3$ su $\{1, 2, 3\}$. Dimostra che $\langle \pi, \pi \rangle = 2$ e $\langle \pi, 1 \rangle = 1$, e deduci che $\pi - 1$ è il carattere del piano.
:::

::: exercise exr:chor-s4-exterior {level=1}
Sia $V$ la rappresentazione standard di $S_4$.

1. Usa gli autovalori della @fig:chor-eigenvalues per calcolare $\sum_{i<j}\lambda_i\lambda_j$ in ogni classe.
2. Verifica il risultato con la @prop:chor-sym-alt.
3. Dimostra che $\Lambda^2 V$ è irriducibile, e che il suo carattere è $\chi_3'$.
:::

::: exercise exr:chor-c4-table {level=1}
Sia $C_4 = \langle g \rangle$, e sia $\chi_k(g^j) = i^{kj}$ per $k = 0, 1, 2, 3$.

1. Dimostra che i $\chi_k$ sono ortonormali.
2. La rotazione del piano di un angolo retto dà una rappresentazione di $C_4$. Trova il suo carattere e scrivilo come somma dei $\chi_k$.
:::

::: exercise exr:chor-basic-proof {level=2}
Questo esercizio dimostra i punti 2 e 3 della @prop:chor-basic con un prodotto scalare.

1. Sia $(u, v)$ un prodotto scalare hermitiano su $V$. Dimostra che $\langle u, v \rangle_G = \sum_g (\rho(g)u, \rho(g)v)$ è un prodotto scalare hermitiano con $\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$.
2. Deduci che in una base ortonormale rispetto a $\langle \cdot, \cdot \rangle_G$, ogni $\rho(g)$ è una matrice unitaria.
3. Deduci che $\rho(g)$ è diagonalizzabile con autovalori di valore assoluto $1$, e che $\chi(g^{-1}) = \overline{\chi(g)}$.
:::

::: exercise exr:chor-sym-alt-proof {level=2}
Dimostra la @prop:chor-sym-alt senza autovalori. Sia $T$ lo scambio su $\mathbb{C}^n \otimes \mathbb{C}^n$, e sia $A$ una matrice $n \times n$.

1. Dimostra che $\operatorname{tr}((A \otimes A)T) = \operatorname{tr}(A^2)$.
2. Dimostra che $\frac{1}{2}(1 + T)$ è la proiezione su $\mathrm{Sym}$ lungo $\mathrm{Alt}$, e che commuta con $A \otimes A$.
3. Deduci la traccia di $A \otimes A$ su $\mathrm{Sym}$ e su $\mathrm{Alt}$, e quindi la proposizione.
:::

::: exercise exr:chor-kernel {level=2}
Sia $\rho$ una rappresentazione con carattere $\chi$.

1. Dimostra che $\chi(g) = \chi(1)$ esattamente quando $\rho(g) = I$.
2. Deduci che $\ker\rho = \{g : \chi(g) = \chi(1)\}$, così che il carattere determina il nucleo.
3. Trova i nuclei dei cinque caratteri irriducibili di $S_4$.
:::

::: exercise exr:chor-sum-squares-proof {level=2}
1. Dimostra il @cor:chor-sum-squares a partire dal @thm:chor-basis: conta una base di $\mathcal{C}(G)$, e sviluppa $\chi_{\mathrm{reg}}$ nella base $\operatorname{Irr}(G)$.
2. I gruppi $D_4$ e $Q_8$ hanno ordine $8$ e $5$ classi. Trova i gradi dei loro caratteri irriducibili.
:::

::: exercise exr:chor-dihedral-count {level=2}
Sia $D_n = \langle r, s \rangle$ di ordine $2n$, con $r^n = s^2 = 1$ e $srs^{-1} = r^{-1}$, per $n \ge 3$.

1. Trova le classi di $D_n$, e dimostra che ce ne sono $(n + 3)/2$ per $n$ dispari e $(n + 6)/2$ per $n$ pari.
2. Sia $\rho_k$ che manda $r$ nella rotazione di angolo $2\pi k/n$ e $s$ in una riflessione. Dimostra che le $\rho_k$ con $0 < k < n/2$ sono irriducibili e a due a due non equivalenti.
3. Usa il @cor:chor-sum-squares per trovare il numero dei caratteri lineari e i gradi di tutti i caratteri irriducibili di $D_n$.
:::

::: exercise exr:chor-s3-class-sums {level=2}
In $\mathbb{C}[S_3]$ sia $z_1 = 1$, $z_2$ la somma delle tre riflessioni, e $z_3 = r + r^2$.

1. Dimostra che $z_2^2 = 3z_1 + 3z_3$, $z_2z_3 = 2z_2$ e $z_3^2 = 2z_1 + z_3$.
2. Verifica che i tre caratteri centrali della Sezione 3.6 rispettano questi prodotti.
3. Scrivi i tre idempotenti centrali in termini di $z_1, z_2, z_3$, e verifica $e_\chi^2 = e_\chi$ per il piano usando il punto 1.
:::

::: exercise exr:chor-cube-compute {level=2 compute=true}
Costruisci le $24$ rotazioni del cubo come nell'@exr:rgal-cube-diagonals, come permutazioni dei $26$ vettori non nulli di $\{-1, 0, 1\}^3$. I $6$ vettori con una sola componente non nulla sono i centri delle facce, i $12$ con due sono i punti medi degli spigoli, e gli $8$ con tre sono i vertici. Usa l'azione sulle diagonali per associare ogni rotazione alla sua classe in $S_4$. Poi calcola i caratteri di permutazione sulle facce, sugli spigoli e sui vertici, e decomponili con l'@alg:chor-decompose.
:::

::: exercise exr:chor-lean-char-one {level=2 lean=true}
Mathlib definisce il carattere di una rappresentazione $\rho$ di dimensione finita come `ρ.character`, la funzione $g \mapsto \operatorname{tr}\rho(g)$. Dimostra la prima affermazione della @prop:chor-basic, $\chi(1) = \dim V$, con `Representation.char_one`, oppure svolgendo la definizione.

```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [FiniteDimensional k V] (ρ : Representation k G V) :
    ρ.character 1 = Module.finrank k V := by
  sorry
```
:::

::: lean exr:chor-lean-char-one
:::

::: exercise exr:chor-orthogonality-proof {level=3}
Dimostra il @thm:chor-orthogonality tramite gli invarianti.

1. Per una rappresentazione $U$, dimostra che $p = \frac{1}{|G|}\sum_g \rho_U(g)$ è una proiezione su $U^G$, così che $\dim U^G = \frac{1}{|G|}\sum_g \chi_U(g)$.
2. Deduci che $\dim \operatorname{Hom}_G(V, W) = \langle \chi_W, \chi_V \rangle$.
3. Usa il lemma di Schur per trovare $\dim \operatorname{Hom}_G(V, W)$ per $V$ e $W$ irriducibili, e concludi.
:::

::: exercise exr:chor-idempotents-proof {level=3}
Dimostra i punti 1 e 3 del @thm:chor-central-idempotents calcolando in $\mathbb{C}[G]$.

1. Usa le relazioni tra gli elementi delle matrici nella dimostrazione del @thm:chor-orthogonality per mostrare che, per $\chi, \psi \in \operatorname{Irr}(G)$ e $g \in G$,
$$ \frac{1}{|G|}\sum_{h \in G}\chi(h)\psi(h^{-1}g) = \begin{cases} \chi(g)/\chi(1) & \text{se } \psi = \chi, \\ 0 & \text{altrimenti.} \end{cases} $$
2. Deduci che $e_\chi e_\psi = 0$ per $\psi \ne \chi$ e $e_\chi^2 = e_\chi$.
3. Usa il @cor:chor-regular per dimostrare che $\sum_\chi e_\chi = 1$.
4. Dimostra che $e_\chi$ è centrale.
:::

::: exercise exr:chor-fourier-proof {level=3}
1. Sia $f$ una funzione di classe e $\rho$ irriducibile con carattere $\chi$. Dimostra che $\hat{f}(\rho)$ è lo scalare $\frac{|G|}{\chi(1)}\langle f, \overline{\chi} \rangle$.
2. Deduci che per le funzioni di classe la formula di inversione del @thm:chor-fourier-inversion è $f = \sum_{\chi}\langle f, \chi \rangle\chi$.
3. Verifica la formula di Plancherel per la funzione su $S_3$ che vale $1$ sulle riflessioni e $0$ altrove.
:::

::: exercise exr:chor-virtual-proof {level=3}
1. Dimostra che una funzione di classe $\theta$ appartiene a $R(G)$ esattamente quando $\langle \theta, \chi \rangle \in \mathbb{Z}$ per ogni $\chi \in \operatorname{Irr}(G)$.
2. Sia $\theta \in R(G)$ con $\langle \theta, \theta \rangle = 2$. Dimostra che $\theta = \pm\chi \pm \psi$ per due caratteri irriducibili distinti.
3. Per $S_4$, dimostra che $\theta = \chi_3^2 - 1 - \chi_2 - \chi_3$ è un carattere irriducibile, usando solo la @prop:chor-virtual-irreducible e i valori di $\chi_2$ e $\chi_3$.
:::

::: exercise exr:chor-group-determinant {level=4 source=frobenius1896b}
Prendi una variabile $x_g$ per ogni $g \in G$. Il determinante di gruppo è $\Theta(G) = \det(x_{gh^{-1}})_{g, h \in G}$.

1. Dimostra che la matrice $(x_{gh^{-1}})$ è $\sum_g x_g\rho_{\mathrm{reg}}(g)$.
2. Usa il @cor:chor-regular per dimostrare che $\Theta(G) = \prod_\rho \det\bigl(\sum_g x_g\rho(g)\bigr)^{d_\rho}$, con una $\rho$ per ogni classe di rappresentazioni irriducibili.
3. Deduci il risultato di Dedekind: per $G$ abeliano, $\Theta(G)$ è il prodotto delle forme lineari $\sum_g \lambda(g)x_g$ sui caratteri lineari $\lambda$.
4. Per $S_3$, trova i fattori di $\Theta(S_3)$ e i loro gradi. Dimostra che il fattore di grado $2$ diventa $(x_1 + \omega x_r + \omega^2 x_{r^2})(x_1 + \omega^2 x_r + \omega x_{r^2})$ quando $x_g = 0$ per ogni riflessione $g$.
:::

::: exercise exr:chor-basis-fourier {level=4 source=serre1977}
Dimostra il @thm:chor-basis senza A6.

1. Sia $\varphi \in \mathcal{C}(G)$ e sia $\rho$ irriducibile di grado $n$ con carattere $\chi$. Dimostra che $\rho_\varphi = \sum_g \overline{\varphi(g)}\rho(g)$ è lo scalare $\frac{|G|}{n}\langle \chi, \varphi \rangle$.
2. Supponi che $\varphi$ sia ortogonale a ogni carattere irriducibile. Dimostra che $\sum_g \overline{\varphi(g)}\sigma(g) = 0$ per ogni rappresentazione $\sigma$.
3. Applica il punto 2 alla rappresentazione regolare e al vettore $1 \in \mathbb{C}[G]$, e concludi che $\operatorname{Irr}(G)$ genera $\mathcal{C}(G)$.
:::
