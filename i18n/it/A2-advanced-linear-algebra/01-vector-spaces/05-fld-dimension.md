---
title: Dimensione
source: content/A2-advanced-linear-algebra/01-vector-spaces/05-fld-dimension.md
source_hash: "755fafa9"
translator: agent
reviewed_by: ""
---

A1 ha dimostrato che due basi di uno spazio a dimensione finita hanno lo stesso numero di vettori (@thm:dimension-well-defined). La dimostrazione usava il lemma di scambio (@thm:exchange), che somma, sottrae e divide per scalari non nulli e quindi funziona su qualsiasi campo. Questa sezione estende il risultato a basi infinite, con la cardinalità al posto del numero di vettori, e poi conta i sottospazi degli spazi su un campo finito.

## Due basi hanno la stessa cardinalità

::: theorem thm:fld-dimension-invariant (Invarianza della dimensione)
Due basi qualsiasi di uno spazio vettoriale hanno la stessa cardinalità.
:::

::: proof
Siano $(b_i)_{i \in I}$ e $(c_j)_{j \in J}$ basi di $V$. Se una di esse è finita, allora $V$ è a dimensione finita, l'altra ha al massimo tanti vettori per il lemma di scambio, e A1 dà il risultato. Quindi supponiamo che sia $I$ sia $J$ siano infiniti.

Ogni $c_j$ è una combinazione di un numero finito di $b_i$. Sia $I_j$ l'insieme finito degli $i$ che vi compaiono. Affermiamo che l'unione degli insiemi $I_j$ è tutto $I$. Sia $i_0$ un indice esterno all'unione. Ogni $c_j$ sta nel sottospazio generato dai $b_i$ con $i \neq i_0$. Lo sta anche il sottospazio generato da tutti i $c_j$, che è $V$, e quindi lo sta pure $b_{i_0}$. Allora $b_{i_0}$ è una combinazione di altri vettori della base, il che contraddice l'indipendenza.

Dunque $I$ è l'unione degli insiemi finiti $I_j$ al variare di $j$ in $J$. Numeriamo gli elementi di ogni $I_j$ come $1, 2, \dots$. Per ogni $i$ in $I$ scegli un $j$ tale che $i$ stia in $I_j$, e sia $m$ il numero degli $i$ in $I_j$. L'applicazione $i \mapsto (j, m)$ da $I$ a $J \times \mathbb{N}$ è iniettiva, quindi la cardinalità di $I$ è al massimo quella di $J \times \mathbb{N}$. Per un insieme infinito $J$, l'insieme $J \times \mathbb{N}$ ha la stessa cardinalità di $J$. Per un $J$ numerabile è la @prop:card-product-countable. Per insiemi più grandi è un teorema della teoria degli insiemi che usa di nuovo l'assioma di scelta, e lo diamo per buono. Quindi $|I| \le |J|$. Per simmetria $|J| \le |I|$, e il teorema di Schröder-Bernstein (@thm:schroeder-bernstein) dà $|I| = |J|$.
:::

::: lean thm:fld-dimension-invariant
:::

La cardinalità comune è la dimensione $\dim V$ di $V$, come nella @def:dimension. Uno spazio è a **dimensione infinita** quando le sue basi sono infinite. Allora $\dim V$ è una cardinalità infinita: $F[x]$ ha dimensione numerabile, pari alla cardinalità di $\mathbb{N}$, mentre per la @prop:fld-sequences-no-countable-basis lo spazio $\mathbb{Q}^{\mathbb{N}}$ no. La maggior parte di questo volume lavora in dimensione finita, e lì la dimensione è un numero $n$ e $V$ è una copia di $F^n$.

La dimensione dipende dal campo. Come spazio su $\mathbb{C}$, $\mathbb{C}$ ha per base $1$, quindi la sua dimensione è 1. Come spazio su $\mathbb{R}$, ha per base $1$, $i$ e dimensione 2. Quando il campo conta lo scriviamo come pedice:
$$ \dim_{\mathbb{C}} \mathbb{C} = 1 , \qquad \dim_{\mathbb{R}} \mathbb{C} = 2 , \qquad \dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2}) = 2 . $$

## I numeri reali sui razionali

Lo spazio $\mathbb{R}$ su $\mathbb{Q}$ è a dimensione infinita, e vale anche qualcosa di più.

::: proposition prop:fld-r-over-q (I reali hanno dimensione non numerabile sui razionali)
Ogni base di $\mathbb{R}$ su $\mathbb{Q}$ è non numerabile.
:::

::: proof
Supponiamo che $\mathbb{R}$ abbia una base finita o numerabile su $\mathbb{Q}$. Allora la dimostrazione della @prop:fld-sequences-no-countable-basis mostra che $\mathbb{R}$ è numerabile. Le combinazioni dei primi $n$ vettori formano un insieme numerabile per ogni $n$, e $\mathbb{R}$ è l'unione numerabile di questi insiemi. Ma $\mathbb{R}$ è non numerabile per l'argomento diagonale di Cantor (@thm:cantor-diagonal).
:::

::: lean prop:fld-r-over-q
:::

Un numero finito di numeri reali genera solo una piccola parte di $\mathbb{R}$, ma quella parte può essere densa. La @fig:fld-q-span lo mostra per il sottospazio generato da $1$ e $\sqrt{2}$.

::: figure fig:fld-q-span {fig=a2-fld-q-span width=0.95}
I numeri $a + b\sqrt{2}$ in $[0, 1]$ con $a$ e $b$ interi e $|b| \le 1$, $3$, $8$ e $20$, una riga per ciascun limite. I numeri si infittiscono sempre di più. Il sottospazio generato da $1$ e $\sqrt{2}$ su $\mathbb{Q}$ è denso nella retta, ma è numerabile, quindi lascia fuori quasi tutti i numeri reali.
:::

## Contare i sottospazi su un campo finito

Su un campo $\mathbb{F}_q$ con $q$ elementi, lo spazio $\mathbb{F}_q^n$ è finito, con $q^n$ vettori, e possiamo contare i suoi sottospazi. Le rette del piano su $\mathbb{F}_3$ erano un primo caso: $\mathbb{F}_3^2$ ha 4 sottospazi di dimensione 1.

::: proposition prop:fld-count-subspaces (Il numero dei sottospazi) {lean="none: Mathlib has no count of the subspaces of a given dimension of a finite vector space, the Gaussian binomial coefficient"}
Sia $q$ il numero di elementi di un campo finito $F$. Il numero dei sottospazi di dimensione $k$ in $F^n$ è
$$ \binom{n}{k}_{q} = \frac{(q^n - 1)(q^n - q) \cdots (q^n - q^{k - 1})}{(q^k - 1)(q^k - q) \cdots (q^k - q^{k - 1})} . $$ {#eq:fld-gaussian-binomial}
:::

::: proof
Contiamo in due modi le liste $(v_1, \dots, v_k)$ di vettori indipendenti in $F^n$. Primo, direttamente. Il vettore $v_1$ può essere uno qualsiasi dei $q^n - 1$ vettori non nulli. Quando $v_1, \dots, v_j$ sono scelti e indipendenti, il sottospazio che generano ha $q^j$ vettori, e $v_{j + 1}$ può essere un vettore qualsiasi fuori di esso, quindi ci sono $q^n - q^j$ scelte. Questo dà il numeratore.

Secondo, ogni lista indipendente di $k$ vettori è una base del sottospazio che genera, un sottospazio di dimensione $k$. Ogni sottospazio di dimensione $k$ è una copia di $F^k$, quindi con lo stesso conteggio con $n = k$ ha come numero di basi ordinate il denominatore. Quindi il numero delle liste è il numero dei sottospazi moltiplicato per il denominatore.
:::

Il numero @eq:fld-gaussian-binomial è il [coefficiente binomiale gaussiano]{.idx}. È un polinomio in $q$, e per $q = 1$ diventa il coefficiente binomiale ordinario $\binom{n}{k}$ [@stanley2012, Sezione 1.7]. Per $n = 4$, $k = 2$ e $q = 2$:
$$ \binom{4}{2}_{2} = \frac{(16 - 1)(16 - 2)}{(4 - 1)(4 - 2)} = \frac{15 \cdot 14}{3 \cdot 2} = 35 . $$
Dunque $\mathbb{F}_2^4$ ha 35 piani per l'origine. Il codice Go calcola la formula e la verifica per forza bruta: scorre tutte le liste di $k$ vettori, tiene quelle di rango $k$ e conta le loro forme ridotte per righe distinte. Due liste generano lo stesso sottospazio esattamente quando le loro matrici hanno la stessa forma ridotta.

```go file=examples/A2/field/count.go region=gaussian
num, den := int64(1), int64(1)
qn, qk, qi := pow(q, n), pow(q, k), int64(1)
for i := 0; i < k; i++ {
    num *= qn - qi // choices for the next vector of a basis of the subspace
    den *= qk - qi // bases of one subspace of dimension k
    qi *= q
}
return num / den
```

```go file=examples/A2/field/count.go region=count
seen := map[string]bool{}
total := pow(p, n*k) // the number of lists of k vectors in F_p^n
for code := int64(0); code < total; code++ {
    a := make([][]int64, k)
    c := code
    for i := range a { // read the list from the digits of code in base p
        a[i] = make([]int64, n)
        for j := range a[i] {
            a[i][j] = c % p
            c /= p
        }
    }
    r, piv := RREF[int64](f, a)
    if len(piv) == k {
        seen[fmt.Sprint(r)] = true
    }
}
return len(seen)
```

La forza bruta esamina $q^{nk}$ liste, $2^{18}$ per $q = 2$, $n = 6$ e $k = 3$, mentre la formula costa $k$ passi. I test confrontano le due per undici terne $(q, n, k)$.

::: check chk:fld-dimension
1. Quanto vale $\dim_{\mathbb{R}} \mathbb{C}^3$? Quanto vale $\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2$?
2. Quante rette per l'origine ha $\mathbb{F}_2^3$? Quanti piani?
3. L'insieme dei numeri $a + b\sqrt{2}$ con $a$ e $b$ razionali è numerabile?
:::
