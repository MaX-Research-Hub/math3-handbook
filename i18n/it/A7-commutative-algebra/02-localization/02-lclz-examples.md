---
title: Localizzazione rispetto a un elemento e rispetto a un primo
source: content/A7-commutative-algebra/02-localization/02-lclz-examples.md
source_hash: "8d074989"
translator: agent
reviewed_by: ""
---

Due tipi di insieme moltiplicativo ricorrono continuamente: le potenze di un elemento e il complementare di un primo.

::: definition def:lclz-away (Localizzazione rispetto a un elemento)
Sia $f \in A$ e $S = \{1, f, f^2, \dots\}$. L'anello $A_f = S^{-1}A$ è la localizzazione di $A$ rispetto all'elemento $f$. I suoi elementi sono le frazioni $a/f^n$.
:::

::: lean def:lclz-away
:::

Se $f$ è nilpotente, con $f^n = 0$, allora $0 \in S$ e $A_f = 0$. L'@exr:lclz-nilpotent dimostra il viceversa. L'anello $A_f$ ha anche una presentazione con una variabile in più.

::: proposition prop:lclz-away-quotient (Invertire un elemento)
Per $f \in A$ esiste un isomorfismo $A[x]/(fx - 1) \to A_f$ che è l'applicazione canonica su $A$ e manda $x$ in $1/f$.
:::

::: lean prop:lclz-away-quotient
:::

La dimostrazione è nell'@exr:lclz-away-quotient. In $B = A[x]/(fx - 1)$ la classe di $f$ è invertibile con inverso $x$, quindi il @thm:lclz-universal fornisce un'applicazione inversa. Così $k[x]_x \cong k[x, y]/(xy - 1)$, l'anello dell'iperbole, e $k[x, y]_x \cong k[x, y, z]/(xz - 1)$, una superficie nello spazio. Lo spettro di $k[x, y]_x$ è $D(x)$, il piano senza una retta (@fig:lclz-away), come dimostra la @sec:lclz-ideals.

::: figure fig:lclz-away {fig=a7-lclz-away width=0.55}
L'aperto principale $D(x)$ nei punti reali del piano. La retta $V(x)$ è rimossa. L'anello delle funzioni su ciò che resta è $k[x, y]_x$, in cui $x$ ha l'inverso $1/x$.
:::

Per un primo $\mathfrak{p}$ l'insieme $A \setminus \mathfrak{p}$ è moltiplicativo. Contiene $1$ e se $s, t \notin \mathfrak{p}$ allora $st \notin \mathfrak{p}$, poiché $\mathfrak{p}$ è primo.

::: definition def:lclz-at-prime (Localizzazione rispetto a un ideale primo)
Sia $\mathfrak{p}$ un primo di $A$ e $S = A \setminus \mathfrak{p}$. L'anello $A_{\mathfrak{p}} = S^{-1}A$ è la localizzazione di $A$ rispetto al primo $\mathfrak{p}$. I suoi elementi sono le frazioni $a/s$ con $s \notin \mathfrak{p}$.
:::

::: lean def:lclz-at-prime
:::

Gli elementi esterni a $\mathfrak{p}$ sono le funzioni che non si annullano nel punto $\mathfrak{p}$. Quindi $A_{\mathfrak{p}}$ ammette come denominatori tutte le funzioni non nulle in $\mathfrak{p}$. Per $A = \mathbb{Z}$ e $\mathfrak{p} = (p)$ si ottiene $\mathbb{Z}_{(p)}$, le frazioni $a/b$ con $p \nmid b$ di A4 (@prop:idom-local). Per un dominio e $\mathfrak{p} = (0)$ si ottiene il campo delle frazioni. In $k[x, y]_{(x, y)}$ i denominatori sono i polinomi $h$ con $h(0, 0) \neq 0$. I suoi elementi sono le funzioni razionali definite nell'origine. La @sec:lclz-ideals determina i primi di $A_{\mathfrak{p}}$: sono i primi contenuti in $\mathfrak{p}$. Per $\mathbb{Z}_{(5)}$ sono $(0)$ e $(5)$ (@fig:lclz-z-p).

::: pitfall
Le due notazioni differiscono per una coppia di parentesi. $\mathbb{Z}_2$ è $\mathbb{Z}$ con $2$ invertito, le frazioni $a/2^n$. $\mathbb{Z}_{(2)}$ è $\mathbb{Z}$ con ogni numero dispari invertito, le frazioni $a/b$ con $b$ dispari. La loro intersezione è $\mathbb{Z}$, e il loro unico primo comune è $(0)$. La teoria dei numeri scrive anche $\mathbb{Z}_2$ per gli interi $2$-adici, un terzo anello, che il Capitolo 8 costruisce.
:::

::: figure fig:lclz-z-p {fig=a7-lclz-z-p width=0.9}
Lo spettro di $\mathbb{Z}_{(5)}$ sopra lo spettro di $\mathbb{Z}$. Di tutti i punti di $\operatorname{Spec}\mathbb{Z}$, la localizzazione mantiene il punto chiuso $(5)$ e il punto generico $(0)$.
:::

Anche l'insieme dei non divisori dello zero di $A$ è moltiplicativo. L'**anello totale delle frazioni** $Q(A)$ è $S^{-1}A$ per questo insieme $S$. Per l'@eq:lclz-kernel l'applicazione canonica $A \to Q(A)$ è iniettiva, e $S$ è il più grande insieme moltiplicativo con questa proprietà. Per un dominio $Q(A) = \operatorname{Frac} A$. In un anello finito ogni non divisore dello zero $s$ è invertibile, poiché $a \mapsto sa$ è iniettiva e quindi suriettiva. Così $Q(\mathbb{Z}/12) = \mathbb{Z}/12$.

L'anello $\mathbb{Z}/12$ ha due primi, $(2)$ e $(3)$, e i suoi anelli locali sono piccoli.

::: proposition prop:lclz-z12 (Gli anelli locali di $\mathbb{Z}/12$)
$(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$ e $(\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$.
:::

::: proof
Nel primo $(2)$ l'insieme $S$ è formato dalle classi dispari. L'applicazione $\mathbb{Z}/12 \to \mathbb{Z}/4$ manda le classi dispari in elementi invertibili, quindi il @thm:lclz-universal dà $\psi(a/s) = as^{-1}$, che è suriettiva. Se $as^{-1} = 0$ in $\mathbb{Z}/4$, allora $4 \mid a$, quindi $3a = 0$ in $\mathbb{Z}/12$. Poiché $3 \in S$, $a/s = 0$ e $\psi$ è iniettiva. Nel primo $(3)$, lo stesso ragionamento funziona con $\mathbb{Z}/3$, usando che $4 \notin (3)$ annulla ogni multiplo di $3$.
:::

::: lean prop:lclz-z12
:::

Il nucleo di $\mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)}$ è $(4)$: il fattore $3$ di $12$ diventa un elemento invertibile, e resta solo il fattore $4$. Allo stesso modo $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$, dove $p^e$ è la più grande potenza di $p$ che divide $n$ (@exr:lclz-z12).

::: algorithm alg:lclz-zn-local (Gli anelli locali di $\mathbb{Z}/n$)
Ingressi: $n \ge 2$. Uscita: per ogni primo $p \mid n$, l'anello $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$.

1. Scomponi $n$ in fattori e per ogni primo $p \mid n$ trova l'esponente $e$ con $p^e \mid n$ e $p^{e + 1} \nmid n$.
2. Riporta $\mathbb{Z}/p^e$. L'applicazione $\mathbb{Z}/n \to (\mathbb{Z}/n)_{(p)}$ è $a \mapsto a \bmod p^e$.
:::

```go file=examples/A7/localize/localize.go region=zn-local
var out []Local
for _, p := range rings.PrimeFactors(n) {
    e, q := 0, 1
    for m := n; m%p == 0; m /= p {
        e, q = e+1, q*p // q = p^e is the largest power of p that divides n
    }
    out = append(out, Local{p, e, q}) // the other factors of n are units at p, so (Z/n)_(p) = Z/q
}
return out
```

I test confrontano questi anelli con gli anelli delle frazioni costruiti dall'@alg:lclz-fraction. Per $n = 360$ entrambi danno $\mathbb{Z}/8$, $\mathbb{Z}/9$ e $\mathbb{Z}/5$. Verificano anche che $a \mapsto (a \bmod 8, a \bmod 9, a \bmod 5)$ è iniettiva su $\mathbb{Z}/360$. La @sec:lclz-local spiega perché un anello si immerge sempre nel prodotto dei suoi anelli locali.

::: check chk:lclz-examples
1. Trova $\mathbb{Z}_6$, la localizzazione di $\mathbb{Z}$ rispetto all'elemento $6$, come sottoanello di $\mathbb{Q}$.
2. Trova $(\mathbb{Z}/12)_4$.
3. Quali polinomi sono elementi invertibili in $k[x, y]_{(x, y)}$?
:::
