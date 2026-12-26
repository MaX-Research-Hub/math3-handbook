---
title: La matrice di decomposizione
source: content/A8-representations-of-finite-groups/11-modular-representations/05-modr-decomposition.md
source_hash: "511ac526"
translator: agent
reviewed_by: ""
---

D'ora in poi $k \supseteq F$ è algebricamente chiuso e $S_1, \dots, S_l$ sono i $k[G]$-moduli semplici, con caratteri di Brauer $\varphi_1, \dots, \varphi_l$. Per il @thm:modr-number-simples, $l$ è il numero di classi $p$-regolari.

::: theorem thm:modr-brauer-basis (I caratteri di Brauer formano una base) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Le funzioni $\varphi_1, \dots, \varphi_l$ sono una base dello spazio delle funzioni di classe complesse sugli elementi $p$-regolari di $G$.
:::

::: proof
Sono linearmente indipendenti per il @thm:modr-brauer-nesbitt, e questo spazio ha dimensione $l$.
:::

La dimostrazione si basa sul @thm:modr-brauer-nesbitt, che non abbiamo dimostrato.

## La matrice $D$

::: definition def:modr-decomposition (Matrice di decomposizione) {lean="none: the definition counts the composition factors of a reduction modulo p, and Mathlib has no such counts for representations, so it is left to a later pass"}
Per $\chi \in \operatorname{Irr}(G)$, sia $d_{\chi j}$ il numero di volte in cui $S_j$ compare come fattore di composizione di una riduzione di $\chi$ modulo $p$. La **matrice di decomposizione** di $G$ in $p$ è $D = (d_{\chi j})$, con una riga per ogni $\chi$ e una colonna per ogni $S_j$.
:::

Per il @thm:modr-brauer-nesbitt, $d_{\chi j}$ non dipende dalla riduzione. Per la @prop:modr-reduction-character, è dato dall'equazione
$$ \chi(g) = \sum_{j=1}^l d_{\chi j}\varphi_j(g) \qquad (g \text{ è } p\text{-regolare}) . $$
Quindi una riga di $D$ è la restrizione di $\chi$ alle classi $p$-regolari, espressa nella base del @thm:modr-brauer-basis.

::: algorithm alg:modr-brauer (Matrici di decomposizione)
Ingressi: matrici intere per i generatori di $G$ in una rappresentazione, e un primo $p$. Output: i caratteri di Brauer dei fattori di composizione modulo $p$, la matrice $D$ e la matrice $C$ della @sec:modr-cartan.

1. Riduci le matrici modulo $p$ e trova i fattori di composizione con l'@alg:modr-spin. Questo passo lavora su $\mathbb{F}_p$, quindi richiede che ogni modulo semplice sia definito su $\mathbb{F}_p$. Questo vale per i gruppi simmetrici.
2. Per ogni fattore e ogni classe $p$-regolare, di ordine $e$, calcola il valore di Brauer. Se $\Phi_d$ è irriducibile modulo $p$ per ogni $d \mid e$, le sue radici in $F$ sono gli autovalori di ordine $d$. Si sollevano a tutte le radici primitive $d$-esime dell'unità, la cui somma è $r_d(1)$ della @prop:bpq-primitive-sums.
3. Abbina i fattori con caratteri di Brauer uguali, che sono moduli uguali per il @thm:modr-brauer-nesbitt, e contali.
:::

Nel passo 2, sia $n_d$ la dimensione del nucleo di $\Phi_d(A)$, dove $A$ è la matrice dell'elemento. Ogni radice di $\Phi_d$ è quindi autovalore con molteplicità $n_d/\phi(d)$, e il valore di Brauer è la somma dei $r_d(1)n_d/\phi(d)$.

```go file=examples/A8/modular/modular.go region=brauer
for d := 1; d <= m; d++ {
    if m%d != 0 {
        continue
    }
    if orderMod(p, d) != totient(d) {
        return 0, false
    }
    f := cyclotomic(d)
    fa := make(fingroup.Mat, n) // Phi_d(a), by Horner's rule
    for i := range fa {
        fa[i] = make([]int, n)
    }
    for k := len(f) - 1; k >= 0; k-- {
        fa = fingroup.MulMod(fa, a, p)
        for i := range fa {
            fa[i][i] = mod(fa[i][i]+f[k], p)
        }
    }
    nd := n - rank(fa, p)
    val += mobius(d) * nd / totient(d)
}
```

Il programma rifiuta una classe quando un $\Phi_d$ è riducibile modulo $p$, come $\Phi_7$ modulo $2$. Per i gruppi seguenti ciò non accade.

::: proposition prop:modr-small (Piccole matrici di decomposizione) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
Con i caratteri ordinati come $1, \operatorname{sgn}, \chi_2$ per $S_3$ e $1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$ per $S_4$, come nel Capitolo 4, le matrici sono
$$ D_{S_3, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad D_{S_3, 3} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad D_{S_4, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}, $$
e $D_{S_4, 3}$ ha le righe $(1, 0, 0, 0)$, $(0, 1, 0, 0)$, $(1, 1, 0, 0)$, $(0, 0, 1, 0)$ e $(0, 0, 0, 1)$.
:::

::: proof
I moduli semplici sono quelli della @sec:modr-count. Per $S_3$ in $p = 2$ e per $S_4$ in $p = 2$, prendiamo le classi di $1$ e $(1\,2\,3)$. Il modulo $V_0$ è la riduzione del reticolo di somma $0$ in $\mathbb{Z}^3$, quindi $\varphi_{V_0}$ è $\chi_2$ di $S_3$ su queste classi, $(2, -1)$, e $\varphi_1 = (1, 1)$. Per $S_4$, $\chi_2 = (2, -1)$ e lì $\chi_3 = \chi_3' = (3, 0) = \varphi_1 + \varphi_{V_0}$. Per $S_3$ in $p = 3$, prendiamo $1$ e $(1\,2)$: $\chi_2 = (2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$. Per $S_4$ in $p = 3$, $W$ è la riduzione del reticolo di somma $0$ in $\mathbb{Z}^4$, quindi $\varphi_W = \chi_3$ e $\varphi_{W \otimes \operatorname{sgn}} = \chi_3'$, sulle classi $p$-regolari. Sulle classi di $1$, $(1\,2)$, $(1\,2)(3\,4)$ e $(1\,2\,3\,4)$, $\chi_2 = (2, 0, 2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$.
:::

I test del pacchetto trovano queste matrici, e quelle di $S_5$ nell'@exr:modr-specht. La @fig:modr-decomposition disegna le due matrici di $S_4$.

::: figure fig:modr-decomposition {fig=a8-modr-decomposition width=0.9}
Le matrici di decomposizione di $S_4$ in $p = 2$ e $p = 3$ come griglie. Una riga è un carattere, una colonna è un modulo semplice e una casella piena è un elemento $1$.
:::

::: corollary cor:modr-coprime (Il caso coprimo) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Se $p \nmid |G|$, la riduzione di ogni $\chi \in \operatorname{Irr}(G)$ è semplice, e $\chi \mapsto \bar\chi$ è una biiezione sui moduli semplici. Quindi $D$ è l'identità, per un opportuno ordine delle colonne.
:::

::: proof
Qui $k[G]$ è semisemplice per il @thm:msk-maschke, quindi $k[G] \cong \bigoplus_j S_j^{n_j}$ con $n_j = \dim S_j$ e $\sum_j n_j^2 = |G|$ (@cor:artw-closed). Inoltre $k[G]$ è la riduzione del reticolo $R[G]$ della rappresentazione regolare, il cui carattere è $\sum_\chi \chi(1)\chi$. Confrontando i caratteri di Brauer, $n_j = \sum_\chi d_{\chi j}\chi(1)$. Ciascuna riga di $D$ ha un elemento non nullo. Quindi
$$ |G| = \sum_j n_j^2 \ge \sum_j\sum_\chi d_{\chi j}^2\chi(1)^2 \ge \sum_\chi \chi(1)^2 = |G| . $$
L'uguaglianza impone a ogni riga di avere esattamente un elemento non nullo, uguale a $1$, e a ogni colonna di avere al più un elemento non nullo. Poiché ogni classe è $p$-regolare, $D$ è quadrata, quindi è una matrice di permutazione.
:::

::: check chk:modr-decomposition
1. Ricava le dimensioni dei moduli semplici di $S_4$ in $p = 2$ dalla prima colonna di caratteri e da $D_{S_4, 2}$.
2. Perché la somma di ogni riga di $D$, pesata con $\dim S_j$, è uguale a $\chi(1)$?
3. Qual è $D$ per $C_3$ in $p = 3$?
:::
