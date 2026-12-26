---
title: Teorema di Maschke
source: content/A8-representations-of-finite-groups/02-maschke/02-msk-maschke.md
source_hash: "f58fa3ae"
translator: agent
reviewed_by: ""
---

Lo scambio della @sec:msk-opening si è spezzato perché abbiamo potuto dividere per $|C_2| = 2$. La stessa divisione funziona per ogni gruppo finito il cui ordine sia invertibile in $k$. Questo è il **teorema di Maschke**, il primo traguardo del libro.

::: theorem thm:msk-maschke (Teorema di Maschke)
Sia $G$ un gruppo finito e $k$ un campo la cui caratteristica non divida $|G|$. Sia $V$ una rappresentazione di $G$ su $k$ e $W$ una sottorappresentazione di $V$. Allora $W$ ammette un complemento invariante. Quindi ogni rappresentazione di $G$ su $k$ è completamente riducibile.
:::

::: proof
Poiché $\operatorname{char} k$ non divide $|G|$, l'elemento $|G| = 1 + \dots + 1$ di $k$ non è $0$, e $1/|G|$ esiste in $k$. Scegliamo un complemento qualsiasi $U_0$ di $W$ come spazio vettoriale, e sia $\pi$ la proiezione su $W$ lungo $U_0$. Poniamo
$$ \bar{\pi} = \frac{1}{|G|} \sum_{g \in G} \rho(g)\,\pi\,\rho(g)^{-1} . $$ {#eq:msk-average-projection}
Innanzitutto, l'immagine di $\bar{\pi}$ sta in $W$, poiché $\pi$ manda ogni vettore in $W$ e ogni $\rho(g)$ manda $W$ in $W$. In secondo luogo, sia $w \in W$. Allora $\rho(g)^{-1}w \in W$, quindi $\pi\rho(g)^{-1}w = \rho(g)^{-1}w$, e ogni termine della somma manda $w$ in $w$. Quindi $\bar{\pi}w = \frac{1}{|G|} \cdot |G|w = w$. Dunque $\bar{\pi}$ è una proiezione su $W$. In terzo luogo, per $h \in G$,
$$ \rho(h)\,\bar{\pi}\,\rho(h)^{-1} = \frac{1}{|G|} \sum_{g \in G} \rho(hg)\,\pi\,\rho(hg)^{-1} = \bar{\pi} , $$
poiché $hg$ percorre $G$ al variare di $g$. Quindi $\bar{\pi}$ è un'applicazione equivariante, e $U = \ker\bar{\pi}$ è una sottorappresentazione per la @prop:rgal-kernel-image. Ogni $v \in V$ è $\bar{\pi}v + (v - \bar{\pi}v)$, con la prima parte in $W$ e la seconda in $U$, e $W \cap U = 0$ poiché $\bar{\pi}$ è l'identità su $W$. Quindi $V = W \oplus U$.

Per l'ultima affermazione, procediamo per induzione su $\dim V$. Se $V = 0$, è la somma vuota. Altrimenti sia $W$ una sottorappresentazione non nulla di dimensione minima, che è irriducibile. Allora $V = W \oplus U$ con $\dim U < \dim V$, e $U$ è una somma diretta di sottorappresentazioni irriducibili per induzione.
:::

::: lean thm:msk-maschke
:::

Nel linguaggio dei moduli, questo è il passo dell'@exr:ssm-maschke1899: la media di una proiezione è $k[G]$-lineare. Così si mantiene la promessa di A6, che rimandava a questo libro la dimostrazione del teorema di Maschke.

::: example ex:msk-s3-line (Un complemento in $k^3$)
Il gruppo $S_3$ permuta le coordinate di $k^3$. Supponiamo $\operatorname{char} k \ne 2, 3$, e sia $W$ la retta di $(1, 1, 1)$. Prendiamo $\pi(x) = x_1(1, 1, 1)$, la proiezione su $W$ lungo il sottospazio generato da $e_2$ e $e_3$. Poiché $\rho(g)^{-1}x$ ha prima coordinata $x_{g(1)}$, e $\rho(g)$ fissa $(1, 1, 1)$, il coniugato $\rho(g)\pi\rho(g)^{-1}$ manda $x$ in $x_{g(1)}(1, 1, 1)$. Al variare di $g$ in $S_3$, $g(1)$ assume ciascuno dei valori $1, 2, 3$ due volte. Quindi
$$ \bar{\pi}(x) = \frac{x_1 + x_2 + x_3}{3}\,(1, 1, 1), $$
e il complemento $\ker\bar{\pi}$ è il piano $x_1 + x_2 + x_3 = 0$, la rappresentazione standard $V_0$. Lo stesso calcolo per $S_n$ dà il complemento $V_0$ della retta di $(1, \dots, 1)$ quando $\operatorname{char} k$ non divide $n$.
:::

Il sottospazio $W$ deve essere invariante. Se non lo è, la media di una proiezione su $W$ è comunque un'applicazione equivariante, ma non è necessariamente una proiezione.

::: pitfall
Il gruppo $C_4 = \langle R \rangle$ agisce su $\mathbb{R}^2$ tramite la rotazione $R$ di $90^\circ$, e sia $\pi = \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix}$ la proiezione sull'asse $x$ lungo la retta di $(1, 1)$. L'asse $x$ non è invariante. I quattro coniugati $R^j\pi R^{-j}$ sono proiezioni sull'asse $x$ e sull'asse $y$ a turno (@fig:msk-average), e la loro media è $\tfrac{1}{2}(I + R)$. Questa commuta con $R$, ma ruota il piano di $45^\circ$ e lo riduce di un fattore $1/\sqrt{2}$, quindi non è una proiezione. Infatti questo piano non ha alcuna retta invariante su $\mathbb{R}$.
:::

::: figure fig:msk-average {fig=a8-msk-average width=0.95}
La proiezione $\pi$ sull'asse $x$ lungo la retta di $(1, 1)$, e i suoi coniugati per le rotazioni $R$, $R^2$, $R^3$ di $C_4$. Ogni pannello mostra la retta immagine, la retta nucleo (tratteggiata) e un vettore $v$ con la sua immagine. L'ultimo pannello mostra la media $\bar{\pi} = \tfrac{1}{2}(I + R)$, che sposta $v$ di $45^\circ$ e non è una proiezione.
:::

## Calcolo di un complemento

::: algorithm alg:msk-complement (Complementare invariante per media)
Ingressi: le matrici $\rho(g)$ di una rappresentazione di $G$ su $k^n$ per ogni $g \in G$, dove $k = \mathbb{Q}$ oppure $k = \mathbb{F}_p$ con $p \nmid |G|$, e una base $w_1, \dots, w_m$ di una sottorappresentazione $W$. Output: una base di un complemento invariante di $W$.

1. Estendi $w_1, \dots, w_m$ con vettori della base standard a una base di $k^n$, e sia $B$ la matrice con queste colonne.
2. Poni $\pi = B D B^{-1}$, dove $D$ è diagonale con $m$ elementi $1$ seguiti da zeri.
3. Poni $\bar{\pi} = \frac{1}{|G|}\sum_g \rho(g)\pi\rho(g^{-1})$.
4. Restituisci una base del nucleo di $\bar{\pi}$, trovata riducendo per righe.
:::

La matrice $\pi$ è la proiezione su $W$ lungo i vettori standard aggiunti, quindi la dimostrazione del @thm:msk-maschke mostra che l'output genera un complemento invariante. Il costo è $2|G|$ prodotti di matrici $n \times n$. Il programma lavora con frazioni esatte, e con $p > 0$ riduce ogni elemento modulo $p$.

```go file=examples/A8/maschke/maschke.go region=complement
cols := [][]int{}
cols = append(cols, W...)
for j := 0; j < n && len(cols) < n; j++ {
    e := make([]int, n)
    e[j] = 1
    try := append(append([][]int{}, cols...), e)
    if Rank(FromInt(fingroup.Mat(try), p), p) == len(try) {
        cols = try
    }
}
B := zeros(n, n) // the columns of B are the new basis
for j, v := range cols {
    for i := range v {
        B[i][j] = norm(big.NewRat(int64(v[i]), 1), p)
    }
}
Binv := inverse(B, p)
D := zeros(n, n) // the projection onto W in the new basis
for i := range W {
    D[i][i].SetInt64(1)
}
pi := Mul(Mul(B, D, p), Binv, p)
bar, err := Conjugate(G, mats, pi, p)
if err != nil {
    return nil, err
}
```

I test lo eseguono su tre casi. Per $S_4$ su $\mathbb{Q}^4$ con $W$ la retta di $(1, 1, 1, 1)$, l'output è tre vettori indipendenti con somma delle coordinate $0$, una base di $V_0$. Per lo scambio è la retta di $(1, -1)$. Per lo scorrimento su $\mathbb{F}_2$ restituisce l'errore «la caratteristica divide $|G|$».

## L'algebra di gruppo semisemplice

::: corollary cor:msk-semisimple (L'algebra di gruppo è semisemplice)
Se $\operatorname{char} k$ non divide $|G|$, allora $k[G]$ è un anello semisemplice. Quindi ogni $k[G]$-modulo è semisemplice e proiettivo.
:::

::: proof
La rappresentazione regolare è $k[G]$ come modulo su sé stesso, e ha dimensione finita $|G|$. Per il @thm:msk-maschke è una somma diretta di sottomoduli semplici, quindi $k[G]$ è un anello semisemplice (@def:ssm-semisimple-ring). Il resto è il @thm:ssm-ring-modules.
:::

::: lean cor:msk-semisimple
:::

La condizione sulla caratteristica non si può eliminare per nessun gruppo.

::: proposition prop:msk-converse (Il viceversa del teorema di Maschke) {lean="none: the proof needs a submodule of the regular module with no complement in characteristic p, which is long and left to a later pass"}
Se $\operatorname{char} k$ divide $|G|$, allora $k[G]$ non è semisemplice. L'elemento $N = \sum_{g \in G} g$ genera una sottorappresentazione $kN$ della rappresentazione regolare senza complemento invariante, e $N^2 = 0$.
:::

::: proof
Per $h \in G$, $hN = \sum_g hg = N$, quindi $kN$ è un ideale sinistro, e ogni $g \in G$ vi agisce come l'identità. Inoltre $N^2 = \sum_h hN = |G|N = 0$, poiché $|G| = 0$ in $k$. Supponiamo che $k[G] = kN \oplus L$ per un ideale sinistro $L$. Scriviamo $1 = cN + l$ con $c \in k$ e $l \in L$. Moltiplichiamo a sinistra per $N$: $N = cN^2 + Nl = Nl$. Poiché $L$ è un ideale sinistro, $Nl \in L$, quindi $N \in kN \cap L = 0$. Ma $N \neq 0$, poiché i suoi coefficienti sono tutti $1$. Quindi $kN$ non ha complemento, e $k[G]$ non è semisemplice per il @thm:ssm-equivalent.
:::

Per $C_2$ su $\mathbb{F}_2$, la rappresentazione regolare nella base $1 + g, 1$ ha la matrice $A$ dello scorrimento, e $N = 1 + g$ è il vettore $e_1$ che genera la sua retta invariante (@fig:msk-converse). Questo è la @prop:ssm-f2-c2.

::: figure fig:msk-converse {fig=a8-msk-converse width=0.85}
L'elemento $N = 1 + g$ di $\mathbb{F}_2[C_2]$ che agisce per moltiplicazione a sinistra sui quattro elementi $0, 1, g, 1 + g$. Manda $1$ e $g$ in $1 + g$, e $1 + g$ in $0$. La sua immagine e il suo nucleo sono la stessa retta, quindi $N^2 = 0$.
:::

::: check chk:msk-maschke
1. Dove la dimostrazione del @thm:msk-maschke usa che $W$ è invariante?
2. Il gruppo $G = C_3$ agisce su $\mathbb{F}_2^3$ tramite lo spostamento ciclico. La retta di $(1, 1, 1)$ ha un complemento invariante?
3. In $\mathbb{F}_3[S_3]$, quanto vale $N^2$, e quale rappresentazione di $S_3$ porta $kN$?
:::
