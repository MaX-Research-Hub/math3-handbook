---
title: L'algebra di gruppo sui numeri complessi
source: content/A8-representations-of-finite-groups/02-maschke/06-msk-group-algebra.md
source_hash: "06e3cbb7"
translator: agent
reviewed_by: ""
---

A6 ha determinato la struttura di $\mathbb{C}[G]$ mediante la teoria degli anelli semisemplici: $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$, con $|G| = n_1^2 + \dots + n_r^2$ ed $r$ numero di classi di coniugio (@thm:artw-sum-of-squares). Dunque $G$ ha esattamente $r$ rappresentazioni irriducibili su $\mathbb{C}$, di gradi $n_1, \dots, n_r$. Ora vediamo gli stessi fatti all'interno della rappresentazione regolare, in cui $G$ agisce su $\mathbb{C}[G]$ per moltiplicazione a sinistra (@def:rgal-regular).

::: theorem thm:msk-regular (La rappresentazione regolare) {lean="none: the proof needs the decomposition of the regular representation into irreducible ones with their multiplicities, which is long and left to a later pass"}
Sia $W$ una rappresentazione irriducibile di $G$ su $\mathbb{C}$. Allora $\operatorname{Hom}_G(\mathbb{C}[G], W) \cong W$, quindi $W$ compare in $\mathbb{C}[G]$ esattamente $\dim W$ volte. Dunque $G$ ha un numero finito di rappresentazioni irriducibili $W_1, \dots, W_r$ a meno di equivalenza, e
$$ \mathbb{C}[G] \cong W_1^{\dim W_1} \oplus \dots \oplus W_r^{\dim W_r}, \qquad |G| = (\dim W_1)^2 + \dots + (\dim W_r)^2 . $$
:::

::: proof
A un'applicazione equivariante $f$ associamo $f(1) \in W$. Poiché $f(a) = f(a \cdot 1) = af(1)$, l'applicazione $f$ è determinata da $f(1)$. Per ogni $w \in W$, l'applicazione $a \mapsto aw$ è $G$-lineare e manda $1$ in $w$. Quindi $f \mapsto f(1)$ è un isomorfismo su $W$, e $m_W(\mathbb{C}[G]) = \dim W$ per la @prop:msk-multiplicity-hom. Ciascuna irriducibile $W$ compare dunque in $\mathbb{C}[G]$, che ha dimensione finita $|G|$, quindi sono in numero finito. Confrontando le dimensioni si ottiene la somma dei quadrati.
:::

Per $S_4$ i gradi sono $1, 1, 2, 3, 3$, e $24 = 1 + 1 + 4 + 9 + 9$, come nella @fig:msk-isotypic. Per $S_3$ i gradi sono $1, 1, 2$, e $6 = 1 + 1 + 4$. L'applicazione $a \mapsto (\varepsilon(a), \operatorname{sgn}(a), \rho(a))$ è l'isomorfismo $\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$ della @prop:artw-cs3. La @fig:msk-regular la mostra come matrice a blocchi.

::: figure fig:msk-regular {fig=a8-msk-regular width=0.95}
$\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$. Le immagini di $r$, di $s_3$ e di un elemento generico come matrici diagonali a blocchi di dimensioni $1$, $1$ e $2$.
:::

Per il gruppo ciclico $C_N$ con generatore $g$, tutte le $N$ rappresentazioni irriducibili hanno grado $1$: $g \mapsto \omega^k$ con $\omega = e^{2\pi i/N}$. Nella rappresentazione regolare $g$ è lo spostamento $Se_j = e_{j+1}$, con indici modulo $N$. La base di Fourier $f_k$ di A2 soddisfa $Sf_k = \omega^{-k}f_k$, quindi spezza $\mathbb{C}[C_N]$ in $N$ rette invarianti. Il cambio di base è la matrice unitaria $U$ con $U_{jk} = \omega^{jk}/\sqrt{N}$ (@prop:cip-dft-unitary), mostrata per $N = 8$ nella @fig:msk-dft.

::: figure fig:msk-dft {fig=a8-msk-dft width=0.95}
La matrice $U$ della base di Fourier di $\mathbb{C}[C_8]$. Il trattino in riga $j$ e colonna $k$ punta nella direzione di $\omega^{jk}$, con $\omega = e^{2\pi i/8}$.
:::

## La trasformata di Fourier

::: definition def:msk-fourier (Trasformata di Fourier su un gruppo finito)
Sia $f : G \to \mathbb{C}$. La **trasformata di Fourier su un gruppo finito** $G$ manda $f$ nella matrice $\hat{f}(\rho) = \sum_{g \in G} f(g)\rho(g)$ per ogni rappresentazione $\rho$ di $G$. La trasformata di Fourier di $f$ è l'elenco $\hat{f}(\rho_1), \dots, \hat{f}(\rho_r)$ sulle rappresentazioni irriducibili $\rho_i$ su $W_i$.
:::

::: lean def:msk-fourier
:::

Con $f$ vista come $a = \sum_g f(g)g$ in $\mathbb{C}[G]$, $\hat{f}(\rho) = \rho(a)$. Il prodotto in $\mathbb{C}[G]$ è la convoluzione $(f * h)(g) = \sum_{xy = g} f(x)h(y)$, quindi $\widehat{f * h}(\rho) = \hat{f}(\rho)\hat{h}(\rho)$. La trasformata di Fourier è un isomorfismo di algebre $\mathbb{C}[G] \to \prod_i \operatorname{End}(W_i)$. È iniettiva: se $\rho_i(a) = 0$ per ogni $i$, allora $a$ agisce come $0$ su $\mathbb{C}[G]$ per il @thm:msk-regular, quindi $a = a \cdot 1 = 0$. Entrambi i membri hanno dimensione $|G|$. Per $C_N$ e la rappresentazione $g \mapsto \omega^{-k}$, $\hat{f}$ è $\sqrt{N}X_k$ con $X$ la trasformata di Fourier discreta della @def:cip-dft. La Sezione 3.5 inverte la trasformata di Fourier mediante una formula.

::: check chk:msk-group-algebra
1. Perché nessun gruppo di ordine $6$ ha una rappresentazione irriducibile di grado $3$?
2. Un gruppo di ordine $8$ ha esattamente $4$ rappresentazioni di grado $1$. Quali sono gli altri gradi?
3. Sia $f(1) = 1$ e $f(g) = 0$ per $g \neq 1$. Calcola $\hat{f}(\rho)$.
:::
