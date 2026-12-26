---
title: Contare le radici quadrate
source: content/A8-representations-of-finite-groups/10-frobenius-schur/04-fsi-square-roots.md
source_hash: "6ed04136"
translator: agent
reviewed_by: ""
---

## Il numero delle radici quadrate

Per $g \in G$ sia $r(g)$ il numero degli $x \in G$ con $x^2 = g$. Allora $r(1) - 1$ è il numero degli elementi di ordine $2$. Frobenius e Schur scoprirono che gli indicatori danno $r$ [@frobeniusschur1906].

::: theorem thm:fsi-square-roots (Contare le radici quadrate) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
Per ogni $g \in G$,
$$ r(g) = \sum_{\chi \in \operatorname{Irr}(G)} \nu(\chi)\,\chi(g). $$
:::

::: proof
Se $x^2 = g$, allora $(hxh^{-1})^2 = hgh^{-1}$. Quindi il coniugio per $h$ manda le radici quadrate di $g$ in biiezione su quelle di $hgh^{-1}$, e $r$ è una funzione di classe. Per il @thm:chor-basis, $r = \sum_\chi \langle r, \chi \rangle\chi$. Ogni $x \in G$ è radice quadrata di un solo $g$, cioè $g = x^2$. Quindi
$$ \langle r, \chi \rangle = \frac{1}{|G|}\sum_{g \in G} r(g)\overline{\chi(g)} = \frac{1}{|G|}\sum_{x \in G}\overline{\chi(x^2)} = \overline{\nu(\chi)} . $$
Per il @thm:fsi-indicator, $\nu(\chi)$ è un intero, quindi $\overline{\nu(\chi)} = \nu(\chi)$.
:::

Per $g = 1$ il teorema dà $r(1) = \sum_\chi \nu(\chi)\chi(1) \le \sum_\chi \chi(1)$, con uguaglianza esattamente quando tutti i tipi sono reali.

Per $Q_8$ gli indicatori sono $1, 1, 1, 1, -1$, quindi $r(1) = 1 + 1 + 1 + 1 - 2 = 2$ e $r(-1) = 1 + 1 + 1 + 1 + 2 = 6$. La @fig:fsi-squares mostra l'elevamento al quadrato in $Q_8$. Per $D_4$ tutti gli indicatori sono $1$, quindi $r(1) = 1 + 1 + 1 + 1 + 2 = 6$ e $r(r^2) = 4 - 2 = 2$, per le radici quadrate $r$ e $r^3$ di $r^2$.

::: figure fig:fsi-squares {fig=a8-fsi-squares width=0.8}
L'elevamento al quadrato in $Q_8$: sei elementi hanno quadrato $-1$, e $\pm 1$ hanno quadrato $1$. Quindi $r(1) = 2$, $r(-1) = 6$ e $r = 0$ negli altri elementi.
:::

## Verifica del conteggio

::: algorithm alg:fsi-count-roots (Radici quadrate e indicatori a confronto)
Ingressi: un gruppo $G$ di permutazioni, la sua tabella e gli indicatori $\nu(\chi)$. Output: una verifica del @thm:fsi-square-roots in ogni classe.

1. Per ogni classe, poni $r = 0$. Per ogni $x \in G$, calcola $x^2$ e, se è il rappresentante della sua classe, aggiungi $1$ a $r$ di quella classe.
2. Per ogni classe $C_t$, calcola $\sum_\chi \nu(\chi)\chi(g_t)$ e confrontalo con $r(g_t)$.
:::

```go file=examples/A8/indicator/indicator.go region=count-roots
for c := range cl.Rep {
    s := characters.Int(T[0][0].M, 0)
    for n, chi := range T {
        s = s.Add(chi[c].Scale(big.NewRat(nu[n], 1)))
    }
    if !characters.Equal(s, characters.Int(T[0][0].M, r[c])) {
        return fmt.Errorf("class %d: %d square roots, but the sum is %v", c, r[c], s.Reduce())
    }
}
```

Per gli undici gruppi del libro il test trova i due numeri uguali in ogni classe. Per esempio, $\mathrm{GL}_2(\mathbb{F}_3)$ ha $r(1) = 14$, e le sue righe con $\nu = 0$ sono le due righe con i valori $\pm i\sqrt 2$ della @sec:ctab-limits.

## Involuzioni nel gruppo simmetrico

La Sezione 8.6 ha trovato che $\sum_\lambda f^\lambda$ vale $1, 2, 4, 10, 26$ per $n = 1, \dots, 5$, con $f^\lambda$ il numero dei cammini verso $\lambda$ nel reticolo di Young (@sec:symr-lattice). Questa sezione usa due fatti del Capitolo 9. Per il @cor:ytab-rational, ogni carattere irriducibile di $S_n$ è il carattere di una rappresentazione su $\mathbb{Q}$. Per il @cor:ytab-dimension, $\chi^\lambda(1) = f^\lambda$.

::: corollary cor:fsi-symmetric-involutions (Involuzioni e reticolo di Young) {lean="none: the proof rests on the theorem that the Frobenius-Schur indicator gives the type, which is left to a later pass"}
Il numero delle permutazioni $\sigma \in S_n$ con $\sigma^2 = 1$ è $\sum_\lambda f^\lambda$, con la somma sulle partizioni $\lambda$ di $n$.
:::

::: proof
Una rappresentazione su $\mathbb{Q}$ è una rappresentazione con matrici reali. Quindi ogni $\chi^\lambda$ ha tipo reale, e $\nu(\chi^\lambda) = 1$ per il @thm:fsi-indicator. Per il @thm:fsi-square-roots, il @thm:symr-irreducibles e il @cor:ytab-dimension, $r(1) = \sum_\lambda \chi^\lambda(1) = \sum_\lambda f^\lambda$.
:::

L'@exr:fsi-young-real dimostra il tipo reale senza il Capitolo 9. Una permutazione con $\sigma^2 = 1$ o fissa $n$ o scambia $n$ con uno degli altri $n - 1$ punti. Quindi i numeri $a_n$ soddisfano $a_n = a_{n-1} + (n - 1)a_{n-2}$, e valgono $1, 2, 4, 10, 26, 76, 232, 764$ per $n = 1, \dots, 8$. La @fig:fsi-involutions confronta i due valori fino a $n = 10$, e i test li verificano per $n \le 8$.

::: figure fig:fsi-involutions {fig=a8-fsi-involutions width=0.9}
Le permutazioni di $n$ punti con quadrato $1$ (barre) e $\sum_\lambda f^\lambda$ (punti), su scala logaritmica per $n = 1, \dots, 10$. Entrambi i numeri valgono $1, 2, 4, 10, 26, 76, 232, 764, 2620, 9496$.
:::

::: check chk:fsi-square-roots
1. Usa il @thm:fsi-square-roots per trovare il numero degli elementi di ordine $2$ in $S_3$.
2. Trova $r(g)$ per ogni elemento $g$ di $C_4$ e confrontalo con gli indicatori dei suoi quattro caratteri.
3. Dimostra che $\sum_{g \in G} r(g) = |G|$.
:::
