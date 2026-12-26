---
title: L'indicatore di Frobenius-Schur
source: content/A8-representations-of-finite-groups/10-frobenius-schur/03-fsi-indicator.md
source_hash: "174bcba3"
translator: agent
reviewed_by: ""
---

## L'indicatore

La Sezione 4.8 ha notato che la tabella non riporta l'applicazione di elevamento al quadrato, che manda la classe di $g$ nella classe di $g^2$ (@sec:ctab-limits). Il numero che segue usa la tabella insieme all'elevamento al quadrato.

::: definition def:fsi-indicator (Indicatore di Frobenius-Schur)
Sia $\chi$ un carattere di $G$. Il suo **indicatore di Frobenius-Schur** è
$$ \nu(\chi) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2). $$
:::

::: lean def:fsi-indicator
:::

Con le classi $C_1, \dots, C_r$ e $g_t \in C_t$, si ha $\nu(\chi) = \frac{1}{|G|}\sum_t |C_t|\,\chi(g_t^2)$, e $\chi(g_t^2)$ è l'elemento nella colonna della classe di $g_t^2$.

::: theorem thm:fsi-indicator (L'indicatore determina il tipo) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
Sia $\chi$ un carattere irriducibile di $G$. Allora
$$ \nu(\chi) = \begin{cases} 1 & \text{se } \chi \text{ è di tipo reale,} \\ 0 & \text{se } \chi \text{ è di tipo complesso,} \\ -1 & \text{se } \chi \text{ è di tipo quaternionico.} \end{cases} $$
:::

::: proof
Sia $V$ la rappresentazione con carattere $\chi$, e siano $a$ e $b$ le dimensioni degli spazi delle forme simmetriche e alternanti invarianti su $V$. Una forma $B$ è un'applicazione lineare $\beta : V \otimes V \to \mathbb{C}$ con $\beta(u \otimes v) = B(u, v)$. È invariante esattamente quando $\beta$ è un'applicazione equivariante verso la rappresentazione banale, con $g(u \otimes v) = gu \otimes gv$.

La forma $B$ è simmetrica esattamente quando $\beta$ si annulla sui tensori $u \otimes v - v \otimes u$, che generano $\mathrm{Alt}$. La @prop:wedge-tensor-square dà $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$, ed entrambe le parti sono sottorappresentazioni, poiché lo scambio dei fattori commuta con $g$. Quindi le forme simmetriche invarianti corrispondono alle applicazioni equivarianti $\mathrm{Sym} \to \mathbb{C}$. Poiché $\mathrm{Sym} \cong S^2 V$, la @prop:chor-hom-dim dà $a = \langle \chi_{S^2 V}, 1 \rangle$. Allo stesso modo $b = \langle \chi_{\Lambda^2 V}, 1 \rangle$. Per la @prop:chor-sym-alt,
$$ a - b = \frac{1}{|G|}\sum_{g \in G}\bigl(\chi_{S^2 V}(g) - \chi_{\Lambda^2 V}(g)\bigr) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2) = \nu(\chi). $$
Per la @prop:fsi-form-type, la coppia $(a, b)$ è $(0, 0)$, $(1, 0)$ oppure $(0, 1)$. È $(0, 0)$ esattamente quando $\chi$ ha tipo complesso, per la @prop:fsi-self-dual. Per il @thm:fsi-real-realizable è $(1, 0)$ nel tipo reale e $(0, 1)$ nel tipo quaternionico.
:::

La @fig:fsi-types mette i tre casi uno accanto all'altro. Una rappresentazione di tipo quaternionico è un modulo su $\mathbb{H}$, quindi il suo grado è pari (@exr:fsi-quaternionic-even). Dunque un carattere irriducibile a valori reali di grado dispari ha tipo reale.

::: figure fig:fsi-types {fig=a8-fsi-types width=0.95}
I tre tipi, con esempi da $D_4$, $C_3$ e $Q_8$. Reale: $\nu = 1$ e una forma simmetrica. Complesso: $\nu = 0$ e nessuna forma. Quaternionico: $\nu = -1$, una forma alternante e un'azione di $\mathbb{H}$.
:::

## L'algoritmo

L'algoritmo della @sec:ctab-dixon dà la tabella e l'elevamento al quadrato sulle classi, e poi $\nu$ è una somma.

::: algorithm alg:fsi-indicator (L'indicatore di Frobenius-Schur da una tabella)
Ingressi: le classi $C_t$ con le loro dimensioni, la classe di $g_t^2$ per ogni $t$, e un carattere $\chi$. Output: $\nu(\chi)$.

1. Poni $s = 0$.
2. Per ogni classe $C_t$, aggiungi a $s$ il prodotto di $|C_t|$ per il valore di $\chi$ sulla classe di $g_t^2$.
3. Restituisci $s / |G|$.
:::

```go file=examples/A8/indicator/indicator.go region=indicator
s := characters.Int(chi[0].M, 0)
for c, size := range cl.Size {
    s = s.Add(chi[cl.Square(c)].Scale(big.NewRat(int64(size), 1)))
}
s = s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

I valori sono numeri esatti di $\mathbb{Q}(\zeta_e)$, come nell'@alg:ctab-dixon. I test verificano che $\nu$ sia un intero per ogni gruppo del libro, e che valga $0$ esattamente sulle righe che non sono reali.

## Cinque tabelle

Per $S_3$ le classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$ hanno dimensioni $1$, $3$, $2$, e i quadrati stanno nelle classi di $1$, $1$ e $(1\ 2\ 3)$. Quindi
$$ \nu(\chi) = \tfrac{1}{6}\bigl(4\chi(1) + 2\chi((1\ 2\ 3))\bigr) , $$
che vale $1$ per ciascuno dei tre caratteri irriducibili. Per $D_4$ i quadrati di $1$, $r^2$, $r$, $s$, $rs$ sono $1$, $1$, $r^2$, $1$, $1$. Quindi $\nu(\chi) = \frac{1}{8}(6\chi(1) + 2\chi(r^2))$, e ogni carattere irriducibile di $D_4$ ha $\nu = 1$. Per $Q_8$ i quadrati di $1$, $-1$, $i$, $j$, $k$ sono $1$, $1$, $-1$, $-1$, $-1$. Quindi $\nu(\chi) = \frac{1}{8}(2\chi(1) + 6\chi(-1))$. Questo vale $1$ per i quattro caratteri lineari e $\frac{1}{8}(4 - 12) = -1$ per $\psi$.

Per $A_4$ (@sec:ctab-small), $(1\ 2)(3\ 4)$ ha quadrato $1$, e $(1\ 2\ 3)$ ha quadrato $(1\ 3\ 2)$. Quindi $\nu(\chi) = \frac{1}{12}(4\chi(1) + 4\chi((1\ 2\ 3)) + 4\chi((1\ 3\ 2)))$. Questo dà $1$, $0$, $0$, $1$ per i caratteri $1$, $\chi_2$, $\chi_3$ e $\psi$, poiché $1 + \omega + \omega^2 = 0$. Per $A_5$ ogni carattere irriducibile ha $\nu = 1$ (@exr:fsi-a5). La @fig:fsi-indicator-tables mostra le cinque tabelle con la colonna $\nu$.

::: figure fig:fsi-indicator-tables {fig=a8-fsi-indicator-tables width=0.95}
Le tabelle di $S_3$, $D_4$, $Q_8$, $A_4$ e $A_5$, con l'elevamento al quadrato sotto le classi e $\nu$ a destra. Qui $\varphi = (1 + \sqrt 5)/2$ e $\varphi' = 1 - \varphi$.
:::

::: check chk:fsi-indicator
1. Calcola $\nu(1)$ per il carattere banale di un gruppo qualsiasi.
2. Dimostra che $\nu(\overline{\chi}) = \nu(\chi)$.
3. Per $\chi$ irriducibile, dimostra che $\sum_g \chi(g^2)$ vale $|G|$, $0$ oppure $-|G|$.
:::
