---
title: Lo spazio cotangente di Zariski
label: sec:rlr-cotangent
source: content/A7-commutative-algebra/11-regular-local-rings/02-rlr-cotangent.md
source_hash: "da60e120"
translator: agent
reviewed_by: ""
---

## Termini lineari senza coordinate

Sia $(A, \mathfrak{m}, k)$ un anello locale. Il quoziente $\mathfrak{m}/\mathfrak{m}^2$ è un $A$-modulo annullato da $\mathfrak{m}$, quindi è uno spazio vettoriale su $k = A/\mathfrak{m}$. È il cambiamento di base $\mathfrak{m} \otimes_A k$ di A6.

::: definition def:rlr-cotangent (Spazio cotangente di Zariski)
Lo **spazio cotangente di Zariski** di un anello locale $(A, \mathfrak{m}, k)$ è lo spazio vettoriale su $k$ dato da $\mathfrak{m}/\mathfrak{m}^2$.
:::

::: lean def:rlr-cotangent
:::

Un elemento $f \in \mathfrak{m}$ è una funzione che si annulla nel punto. La sua classe $\bar f \in \mathfrak{m}/\mathfrak{m}^2$ è il suo termine lineare, come mostra la @fig:rlr-cotangent per il piano. Se $g \in A$ ha valore $c \in k$ nel punto, allora $\overline{gf} = c\bar f$. Lo spazio duale è lo spazio tangente, che G7 studia.

::: figure fig:rlr-cotangent {fig=a7-rlr-cotangent width=0.62}
I monomi di $k[x, y]$ per esponente. La regione indicata con $\mathfrak{m}^2$ contiene i monomi di $\mathfrak{m}^2$, e $1$ non appartiene a $\mathfrak{m}$. In mezzo stanno $x$ e $y$, le cui classi formano una base del livello $\mathfrak{m}/\mathfrak{m}^2$.
:::

::: definition def:rlr-edim (Dimensione di immersione)
La **dimensione di immersione** di un anello locale noetheriano $(A, \mathfrak{m}, k)$ è $\operatorname{edim} A = \dim_k \mathfrak{m}/\mathfrak{m}^2$.
:::

::: lean def:rlr-edim
:::

::: proposition prop:rlr-dim-edim (Dimensione e dimensione di immersione)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano.

1. Gli elementi $x_1, \dots, x_r \in \mathfrak{m}$ generano $\mathfrak{m}$ esattamente quando le loro classi generano $\mathfrak{m}/\mathfrak{m}^2$. Quindi $\operatorname{edim} A$ è finito, ed è il numero minimo di generatori di $\mathfrak{m}$.
2. $\dim A \le \operatorname{edim} A$.
:::

::: proof
1. Questo è il lemma di Nakayama per $M = \mathfrak{m}$ (@prop:jrad-minimal-generators).
2. Per il punto 1, $\mathfrak{m}$ ha $\operatorname{edim} A$ generatori. Quindi la tesi è la limitazione dell'@eq:hsam-embedding, oppure il teorema dell'altezza di Krull (@cor:kpit-local-finite).
:::

::: lean prop:rlr-dim-edim
:::

A6 ha introdotto il numero $\dim_k \mathfrak{m}/\mathfrak{m}^2$ alla fine del capitolo sul lemma di Nakayama. Lì conta i generatori. Qui misura anche quante coordinate servono in un punto.

## Dividere per un elemento

::: lemma lem:rlr-cut (Lo spazio cotangente di un quoziente)
Sia $(A, \mathfrak{m}, k)$ un anello locale noetheriano e $I \subseteq \mathfrak{m}$ un ideale. Sia $W$ l'immagine di $I$ in $\mathfrak{m}/\mathfrak{m}^2$. Allora $\operatorname{edim} A/I = \operatorname{edim} A - \dim_k W$. Se $I = (x)$, si ha $\operatorname{edim} A - 1$ per $x \notin \mathfrak{m}^2$ e $\operatorname{edim} A$ per $x \in \mathfrak{m}^2$.
:::

::: proof
L'ideale massimale di $A/I$ è $\mathfrak{m}/I$, e il suo quadrato è $(\mathfrak{m}^2 + I)/I$. Quindi lo spazio cotangente di $A/I$ è $\mathfrak{m}/(\mathfrak{m}^2 + I)$, il quoziente di $\mathfrak{m}/\mathfrak{m}^2$ per $W$. Se $I = (x)$, allora $W$ è generato da $\bar x$.
:::

::: lean lem:rlr-cut
:::

## La dimensione letta dalle equazioni

Sia $P = k[x_1, \dots, x_n]$ per un campo $k$. La *parte lineare* di un polinomio $f$ con $f(0) = 0$ è la somma dei suoi termini di grado $1$. È un vettore nello spazio $\langle x_1, \dots, x_n \rangle$ delle forme lineari.

::: lemma lem:rlr-linear (Parti lineari)
Sia $I = (f_1, \dots, f_m)$ un ideale di $P$ con $f_i(0) = 0$ per ogni $i$. Sia $A$ la localizzazione di $P/I$ nell'ideale massimale $(x_1, \dots, x_n)$. Allora
$$ \operatorname{edim} A = n - r , $$ {#eq:rlr-linear}
dove $r$ è la dimensione del sottospazio generato dalle parti lineari di $f_1, \dots, f_m$.
:::

::: proof
Poniamo $\mathfrak{n} = (x_1, \dots, x_n)$. Il modulo $\mathfrak{n}/(\mathfrak{n}^2 + I)$ è annullato da $\mathfrak{n}$, quindi gli elementi di $P \setminus \mathfrak{n}$ vi agiscono come elementi invertibili. La localizzazione non lo cambia, ed è lo spazio cotangente di $A$. La parte lineare definisce un'applicazione suriettiva da $\mathfrak{n}$ allo spazio $n$-dimensionale delle forme lineari, con nucleo $\mathfrak{n}^2$. La parte lineare di $\sum_i g_i f_i$ è la somma delle parti lineari degli $f_i$ moltiplicate per $g_i(0)$, perché $f_i(0) = 0$. Quindi l'immagine di $I$ è il sottospazio generato dalle parti lineari degli $f_i$, e il quoziente ha dimensione $n - r$.
:::

::: lean lem:rlr-linear
:::

::: example ex:rlr-edim (Quattro anelli locali nell'origine)
- La retta $y = 0$ nel piano ha $r = 1$ e $\operatorname{edim} = 1$.
- Il nodo $y^2 = x^2 + x^3$ e la cuspide $y^2 = x^3$ non hanno parte lineare. Quindi $r = 0$ e $\operatorname{edim} = 2$, mentre la dimensione è $1$.
- Il cono $xz = y^2$ in $k^3$ ha $r = 0$ e $\operatorname{edim} = 3$, e la sua dimensione è $2$.
- La cubica gobba, definita da $y - x^2$ e $z - x^3$, ha le parti lineari $y$ e $z$. Quindi $\operatorname{edim} = 3 - 2 = 1$.

Le dimensioni delle ipersuperfici derivano dalla @prop:hsam-plane-curve.
:::

Tutto si riduce al rango di una matrice, che il computer può calcolare con frazioni esatte. Il programma lavora con coefficienti interi, quindi prima si eliminano i denominatori.

::: algorithm alg:rlr-edim (Dimensione di immersione nell'origine)
Ingressi: polinomi $f_1, \dots, f_m$ su $\mathbb{Q}$ in $n$ variabili che si annullano nell'origine. Uscita: $\operatorname{edim}$ dell'anello locale di $\mathbb{Q}[x_1, \dots, x_n]/(f_1, \dots, f_m)$ nell'origine.

```go file=examples/A7/regular/regular.go region=edim
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat)
    }
    for _, t := range f {
        if degree, j := linear(t); degree == 1 {
            m[i][j].Add(m[i][j], big.NewRat(t.C, 1)) // the term t is C * x_j
        }
    }
}
return n - Rank(m)
```
:::

I test in `examples/A7/regular` trovano $2$ per il nodo e la cuspide, $3$ per il cono e $1$ per la cubica gobba.

::: check chk:rlr-cotangent
1. Trova una base di $\mathfrak{m}/\mathfrak{m}^2$ per $\mathbb{Z}_{(p)}$, e la coordinata della classe di $p(p + 1)$ rispetto a essa.
2. Qual è la dimensione di immersione dell'anello locale di $k[x, y]/(x + y^2, xy)$ nell'origine?
3. Quali anelli locali noetheriani hanno dimensione di immersione $0$?
:::
