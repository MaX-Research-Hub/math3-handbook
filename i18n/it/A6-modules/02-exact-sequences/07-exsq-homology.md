---
title: Complessi e omologia
source: content/A6-modules/02-exact-sequences/07-exsq-homology.md
source_hash: "0571d557"
translator: agent
reviewed_by: ""
---

## Complessi di catene

In una successione esatta l'immagine di ogni applicazione è il nucleo della successiva. Spesso sappiamo solo che l'immagine è contenuta nel nucleo, e la differenza tra le due porta informazioni.

::: definition def:exsq-chain-complex (Complesso di catene e omologia)
Un **complesso di catene** $C$ di $R$-moduli sinistri è una successione di moduli e omomorfismi
$$ \cdots \to C_{k+1} \xrightarrow{d_{k+1}} C_k \xrightarrow{d_k} C_{k-1} \to \cdots $$
con $d_k d_{k+1} = 0$ per ogni $k$. Le applicazioni $d_k$ sono i *applicazioni bordo*. Poiché $\operatorname{im} d_{k+1} \subseteq \ker d_k$, possiamo formare il quoziente
$$ H_k(C) = \ker d_k / \operatorname{im} d_{k+1}, $$ {#eq:exsq-homology}
l'**omologia di un complesso** $C$ in grado $k$. Un'*applicazione di catene* $f: A \to B$ tra complessi è una famiglia di omomorfismi $f_k: A_k \to B_k$ con $d_k f_k = f_{k-1} d_k$ per ogni $k$.
:::

::: lean def:exsq-chain-complex
:::

Un complesso è esatto in $C_k$ esattamente quando $H_k(C) = 0$. Un'applicazione di catene manda $\ker d_k$ in $\ker d_k$ e $\operatorname{im} d_{k+1}$ in $\operatorname{im} d_{k+1}$, quindi induce un omomorfismo $H_k(f): H_k(A) \to H_k(B)$, con $H_k(f)[x] = [f_k(x)]$. Nella maggior parte dei complessi seguenti, $C_k = 0$ per $k < 0$ e per $k$ sufficientemente grande.

## La circonferenza e il triangolo

I primi complessi provengono da figure. Prendiamo il triangolo con vertici $v_0, v_1, v_2$, spigoli $e_{01}, e_{02}, e_{12}$, dove $e_{ij}$ va da $v_i$ a $v_j$, e una faccia $f$. Sia $C_0 = \mathbb{Z}^3$ con base i vertici, $C_1 = \mathbb{Z}^3$ con base gli spigoli, e $C_2 = \mathbb{Z}$ con base $f$. Il bordo di uno spigolo è il suo arrivo meno la sua partenza, e il bordo della faccia è la somma dei suoi spigoli, ciascuno con il segno della sua orientazione attorno alla faccia:
$$ d_1(e_{ij}) = v_j - v_i, \qquad d_2(f) = e_{12} - e_{02} + e_{01}. $$ {#eq:exsq-triangle}
Allora $d_1 d_2(f) = (v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$, quindi questo è un complesso. La @fig:exsq-triangle mostra il triangolo e le sue matrici. Senza la faccia, $C_2 = 0$, e il complesso è la *circonferenza*: i tre spigoli e i vertici del triangolo formano un cammino chiuso.

::: figure fig:exsq-triangle {fig=a6-exsq-triangle width=0.9}
Il triangolo con vertici $v_0, v_1, v_2$, spigoli $e_{ij}$ da $v_i$ a $v_j$ per $i < j$, e faccia $f$. Le sue matrici bordo sono $d_1(e_{ij}) = v_j - v_i$ e $d_2(f) = e_{12} - e_{02} + e_{01}$.
:::

::: proposition prop:exsq-circle-homology (La circonferenza e il triangolo) {lean="none: the homology needs the cellular chain complex of the circle and its maps, which are not in Lean yet"}
La circonferenza ha $H_0 \cong \mathbb{Z}$ e $H_1 \cong \mathbb{Z}$, con $H_1$ generato dalla classe del cammino chiuso $z = e_{01} + e_{12} - e_{02}$. Il triangolo pieno ha $H_0 \cong \mathbb{Z}$, $H_1 = 0$ e $H_2 = 0$.
:::

::: proof
*Grado 0.* L'immagine di $d_1$ è generata da $v_1 - v_0$ e $v_2 - v_0$, poiché $v_2 - v_1$ è la loro differenza. L'applicazione $\varepsilon: \mathbb{Z}^3 \to \mathbb{Z}$, $\varepsilon(a v_0 + b v_1 + c v_2) = a + b + c$, è suriettiva e annulla entrambi. Il suo nucleo è $\operatorname{im} d_1$: se $a + b + c = 0$, allora $a v_0 + b v_1 + c v_2 = b(v_1 - v_0) + c(v_2 - v_0)$. Quindi $H_0 = \mathbb{Z}^3 / \operatorname{im} d_1 \cong \mathbb{Z}$ in entrambi i complessi.

*Grado 1.* Sia $x = a e_{01} + b e_{02} + c e_{12}$. Allora $d_1(x) = -(a + b) v_0 + (a - c) v_1 + (b + c) v_2$, che è $0$ esattamente quando $c = a$ e $b = -a$. Quindi $\ker d_1 = \mathbb{Z} z$. Per la circonferenza $\operatorname{im} d_2 = 0$ e $H_1 = \mathbb{Z} z \cong \mathbb{Z}$. Per il triangolo, $d_2(f) = z$, quindi $H_1 = 0$.

*Grado 2.* Per il triangolo, $d_2$ è iniettiva, quindi $H_2 = \ker d_2 = 0$.
:::

Il generatore di $H_1$ della circonferenza è il giro completo lungo di essa. Riempire il triangolo rende il giro un bordo, e la classe si annulla. Ecco come l'omologia conta i buchi, e la topologia algebrica di G5 si basa su questo.

## Omologia dalla forma normale di Smith

Su $\mathbb{Z}$ l'omologia di un complesso di moduli liberi di rango finito si può leggere dalle forme normali di Smith delle sue matrici (@thm:snf-smith).

::: proposition prop:exsq-homology-smith (Omologia dalle forme normali di Smith) {lean="none: the proof needs the Smith form of a matrix as a product with invertible matrices, which Mathlib does not have"}
Sia $C$ un complesso con $C_k = \mathbb{Z}^{n_k}$, e sia $r_k$ il rango di $d_k$. Siano $s_1, \dots, s_{r_{k+1}}$ gli elementi diagonali non nulle della forma normale di Smith di $d_{k+1}$. Allora
$$ H_k(C) \cong \mathbb{Z}^{\,n_k - r_k - r_{k+1}} \oplus \mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}}. $$ {#eq:exsq-homology-smith}
:::

::: proof
L'immagine di $d_k$ è un sottomodulo di $\mathbb{Z}^{n_{k-1}}$, quindi è libera (@thm:snf-submodule-free), di rango $r_k$. La successione $0 \to \ker d_k \to C_k \to \operatorname{im} d_k \to 0$ termina con un modulo libero, quindi si spezza (@prop:modh-free-splits): $C_k = \ker d_k \oplus W$ con $W \cong \mathbb{Z}^{r_k}$. Poiché $\operatorname{im} d_{k+1} \subseteq \ker d_k$,
$$ C_k / \operatorname{im} d_{k+1} \cong H_k(C) \oplus \mathbb{Z}^{r_k}. $$
La forma normale di Smith dà una base $e_1, \dots, e_{n_k}$ di $C_k$ tale che $s_1 e_1, \dots, s_{r_{k+1}} e_{r_{k+1}}$ è una base di $\operatorname{im} d_{k+1}$. Per il @cor:snf-quotient-of-stacked, il membro sinistro è $\mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}} \oplus \mathbb{Z}^{n_k - r_{k+1}}$. Confrontiamo i due membri con il @thm:snf-uniqueness. La torsione di $H_k(C)$ è la somma dei $\mathbb{Z}/s_i$, e il suo rango è $n_k - r_{k+1} - r_k$.
:::

Gli elementi $s_i = 1$ danno addendi nulli. Il numero $n_k - r_k - r_{k+1}$ è il $k$-esimo *numero di Betti* di $C$.

::: algorithm alg:exsq-homology (Omologia di un complesso di moduli liberi su ℤ) {lean="none: the proof that the method is correct rests on homology from the Smith form, which is not in Lean yet"}
Ingressi: i ranghi $n_0, \dots, n_t$ e le matrici a coefficienti interi di $d_1, \dots, d_t$, dove $d_k$ ha $n_{k-1}$ righe e $n_k$ colonne. Uscita: il numero di Betti e la torsione di ogni $H_k$.

1. Controlla le dimensioni e verifica che $d_{k-1} d_k = 0$ per ogni $k$.
2. Per ogni $k$, calcola la forma normale di Smith di $d_k$. Registra il suo rango $r_k$ e le sue elementi diagonali maggiori di $1$.
3. Per ogni $k$, restituisci il numero di Betti $n_k - r_k - r_{k+1}$, con $r_0 = r_{t+1} = 0$, e gli elementi di $d_{k+1}$ trovati nel passo 2 come torsione di $H_k$.
:::

I passi 2 e 3 in `examples/A6/exact`, che chiama la forma normale di Smith di `examples/A4/smith`:

```go file=examples/A6/exact/exact.go region=homology
rank := make([]int, top+2) // rank[k] is the rank of d_k
torsion := make([][]int64, top+2)
for k := 1; k <= top; k++ {
    if dims[k] == 0 || dims[k-1] == 0 {
        continue // the zero map has rank 0
    }
    s := smith.Smith(smith.Int{}, smith.Ints(d[k-1]))
    rank[k] = s.Rank
    for _, t := range s.Diagonal() {
        if t.Cmp(big.NewInt(1)) > 0 {
            torsion[k] = append(torsion[k], t.Int64())
        }
    }
}
h := make([]Homology, top+1)
for k := 0; k <= top; k++ {
    h[k] = Homology{Betti: dims[k] - rank[k] - rank[k+1], Torsion: torsion[k+1]}
}
```

I test eseguono la circonferenza, il triangolo e due complessi con un vertice o due: un toro, con $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2$, $H_2 = \mathbb{Z}$, e un piano proiettivo, con $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$, $H_2 = 0$. L'@exr:exsq-compute-homology chiede gli stessi numeri a mano. Una coppia di matrici con $d_1 d_2 \neq 0$ viene rifiutata.

## La successione esatta lunga

Una successione esatta breve di complessi è una coppia di applicazioni di catene $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ tale che $0 \to A_k \to B_k \to C_k \to 0$ è esatta per ogni $k$.

::: theorem thm:exsq-long-exact (La successione esatta lunga dell'omologia)
Una successione esatta breve di complessi $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ dà una successione esatta
$$ \cdots \to H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\ \delta\ } H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) \to \cdots $$ {#eq:exsq-long-exact}
dove le applicazioni senza nome sono $H(f)$ e $H(g)$.
:::

::: proof
Per un complesso $X$ scriviamo $\bar X_k = X_k / \operatorname{im} d_{k+1}$ e $Z_{k-1} X = \ker d_{k-1}$. L'applicazione $d_k$ annulla $\operatorname{im} d_{k+1}$ e ha immagine in $\ker d_{k-1}$, quindi induce $\bar d_k: \bar X_k \to Z_{k-1} X$. Il suo nucleo è $\ker d_k / \operatorname{im} d_{k+1} = H_k(X)$, e il suo conucleo è $\ker d_{k-1} / \operatorname{im} d_k = H_{k-1}(X)$.

Applichiamo ora il lemma del serpente al diagramma con le righe
$$ \bar A_k \to \bar B_k \to \bar C_k \to 0 \quad \text{e} \quad 0 \to Z_{k-1} A \to Z_{k-1} B \to Z_{k-1} C $$
e le applicazioni verticali $\bar d_k$. I quadrati commutano perché $f$ e $g$ sono applicazioni di catene. La riga superiore è esatta. L'applicazione in $\bar C_k$ è suriettiva perché $g_k$ è suriettiva. Se $g(b) \in \operatorname{im} d_{k+1}$, diciamo $g(b) = d(g(b'))$, allora $g(b - d b') = 0$, quindi $b - d b' = f(a)$, e la classe di $b$ è l'immagine della classe di $a$. La riga inferiore è esatta. L'applicazione $f$ è iniettiva, e se $b \in Z_{k-1} B$ ha $g(b) = 0$, allora $b = f(a)$ con $f(da) = d f(a) = 0$, quindi $da = 0$ e $a \in Z_{k-1} A$.

Per il @thm:exsq-snake la successione
$$ H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\delta} H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) $$
è esatta. Le applicazioni tra i nuclei e tra i conuclei sono le applicazioni indotte da $f$ e $g$. Le successioni per $k$ e $k + 1$ si sovrappongono in tre termini, e insieme danno l'esattezza in ogni posizione dell'@eq:exsq-long-exact.
:::

::: lean thm:exsq-long-exact
:::

I quattro passi della @sec:exsq-snake danno $\delta$ direttamente. Per una classe $[z] \in H_k(C)$, solleva $z$ a un $y \in B_k$, applica $d$, e trova l'$x \in A_{k-1}$ con $f(x) = d y$; allora $\delta[z] = [x]$. La successione esatta lunga è lo strumento principale dell'omologia. L'@exr:exsq-mod-two la usa per calcolare l'omologia modulo $2$, e A10 dimostra le sue versioni per Ext e Tor.

::: check chk:exsq-homology
1. Calcola l'omologia del complesso $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$, con $C_1 = C_0 = \mathbb{Z}$.
2. Un complesso ha $n_0 = n_1 = n_2 = 2$, $d_1 = 0$, e $d_2 = \operatorname{diag}(2, 0)$. Trova $H_0$, $H_1$ e $H_2$.
3. Perché una successione esatta breve $0 \to A \to B \to C \to 0$, letta come complesso, ha omologia nulla?
:::
