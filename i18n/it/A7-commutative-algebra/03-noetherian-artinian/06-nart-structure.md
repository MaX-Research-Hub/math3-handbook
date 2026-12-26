---
title: Il teorema di struttura
source: content/A7-commutative-algebra/03-noetherian-artinian/06-nart-structure.md
source_hash: "c7242f70"
translator: agent
reviewed_by: ""
---

$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$, e ogni fattore ha un solo ideale primo. Ogni anello artiniano si spezza in questo modo. I fattori sono gli anelli locali del Capitolo 2 nei punti dello spettro.

::: theorem thm:nart-structure (Teorema di struttura per gli anelli artiniani)
Sia $A$ un anello artiniano con ideali massimali $\mathfrak{m}_1, \dots, \mathfrak{m}_r$. Allora l'applicazione naturale
$$ A \longrightarrow A_{\mathfrak{m}_1} \times A_{\mathfrak{m}_2} \times \dots \times A_{\mathfrak{m}_r} $$ {#eq:nart-structure}
è un isomorfismo, e ogni $A_{\mathfrak{m}_i}$ è un anello locale artiniano. Se $A \cong B_1 \times \dots \times B_s$ con anelli locali artiniani $B_j$, allora $s = r$ e, dopo aver cambiato la numerazione, $B_i \cong A_{\mathfrak{m}_i}$.
:::

::: lean thm:nart-structure
:::

Questo è il **teorema di struttura per gli anelli artiniani**. Ecco la dimostrazione della prima parte; l'unicità è l'@exr:nart-structure-unique.

::: proof
Per il @cor:nart-artinian-radical, $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$ per un opportuno $N$, quindi $\mathfrak{m}_1^N \mathfrak{m}_2^N \cdots \mathfrak{m}_r^N = 0$. Ideali massimali distinti sono coprimi, e lo sono anche le loro potenze (@lem:rcrt-coprime-product). Il teorema cinese dei resti (@thm:rcrt-crt) dà
$$ A \cong A/\mathfrak{m}_1^N \times \dots \times A/\mathfrak{m}_r^N . $$
Un primo di $A/\mathfrak{m}_i^N$ deriva da un primo di $A$ che contiene $\mathfrak{m}_i^N$, quindi da $\mathfrak{m}_i$. Dunque $A/\mathfrak{m}_i^N$ ha l'unico primo $\mathfrak{m}_i/\mathfrak{m}_i^N$; è un anello locale e artiniano come quoziente di $A$.

Resta identificare $A/\mathfrak{m}_i^N$ con $A_{\mathfrak{m}_i}$. La localizzazione in $\mathfrak{m}_i$ commuta con i prodotti finiti. Per $j \neq i$ scegliamo $s \in \mathfrak{m}_j^N$ con $s \notin \mathfrak{m}_i$. Agisce come $0$ su $A/\mathfrak{m}_j^N$ e diventa invertibile nella localizzazione in $\mathfrak{m}_i$, quindi $(A/\mathfrak{m}_j^N)_{\mathfrak{m}_i} = 0$. Nell'anello locale $A/\mathfrak{m}_i^N$ ogni elemento fuori da $\mathfrak{m}_i$ è già un elemento invertibile, quindi $(A/\mathfrak{m}_i^N)_{\mathfrak{m}_i} = A/\mathfrak{m}_i^N$. Così $A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$. La composizione $A \to A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$ manda $a$ nella sua classe, quindi è la proiezione sul quoziente. Perciò l'applicazione dell'@eq:nart-structure è l'isomorfismo di sopra.
:::

Viceversa, un prodotto finito di anelli artiniani è artiniano, con lo stesso ragionamento del punto 4 della @prop:nart-stability, applicato alle catene decrescenti. Quindi gli anelli artiniani sono esattamente i prodotti finiti di anelli locali artiniani.

## Idempotenti

Un anello locale ha come unici idempotenti $0$ e $1$. Se $e^2 = e$, allora $e(1 - e) = 0$, e $e$ e $1 - e$ non possono stare entrambi nell'ideale massimale, perché la loro somma è $1$. Uno di essi è invertibile, quindi l'altro è $0$. Dunque gli idempotenti di $\prod_{i = 1}^r A_{\mathfrak{m}_i}$ sono le $2^r$ tuple di zeri e uni. Questo è coerente con la @prop:prsp-idempotents: lo spettro è discreto con $r$ punti, e ha $2^r$ sottoinsiemi, tutti aperti e chiusi.

::: example ex:nart-z360 (Gli idempotenti di $\mathbb{Z}/360$)
Qui $360 = 8 \cdot 9 \cdot 5$ e $\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$. L'idempotente che è $1$ in $\mathbb{Z}/8$ e $0$ negli altri fattori è $225$. Infatti $225 = 28 \cdot 8 + 1$ e $225 = 45 \cdot 5 = 25 \cdot 9$. Allo stesso modo $280$ corrisponde a $\mathbb{Z}/9$ e $216$ a $\mathbb{Z}/5$. Le loro somme danno gli altri cinque idempotenti $0$, $145$, $81$, $136$, $1$ (@fig:nart-structure).
:::

::: figure fig:nart-structure {fig=a7-nart-structure width=0.7}
Gli otto idempotenti di $\mathbb{Z}/360$ come vertici di un cubo. I tre spigoli che partono da $0$ conducono a $225$, $280$ e $216$, gli idempotenti dei fattori $\mathbb{Z}/8$, $\mathbb{Z}/9$ e $\mathbb{Z}/5$. Ogni vertice è la somma degli idempotenti dei fattori in cui vale $1$, modulo $360$.
:::

::: algorithm alg:nart-split-zn (I fattori locali di $\mathbb{Z}/n$)
Ingressi: $n \ge 2$. Uscita: per ogni primo $p \mid n$, la più grande potenza $q = p^e$ che divide $n$, e l'idempotente del fattore $\mathbb{Z}/q$.

1. Scomponi $n$ in potenze di primi $q_1, \dots, q_r$.
2. Per ogni $q = q_i$, poni $m = n/q$ e trova $u$ con $mu \equiv 1 \pmod q$, con l'algoritmo di Euclide.
3. L'idempotente è $e = mu \bmod n$. È $1$ modulo $q$ e $0$ modulo $m$.
4. I $2^r$ idempotenti di $\mathbb{Z}/n$ sono le somme dei sottoinsiemi di $\{e_1, \dots, e_r\}$.
:::

```go file=examples/A7/artinian/artinian.go region=split-zn
for i, q := range rings.PrimePowers(n) {
    e := 0
    for r := q; r > 1; r /= ps[i] {
        e++
    }
    m := n / q           // the product of the other prime powers
    u := inverse(m%q, q) // m u = 1 modulo q, by the Euclidean algorithm
    idem := m * u % n    // 1 modulo q and 0 modulo m
    fs = append(fs, Factor{P: ps[i], E: e, Q: q, Idem: idem})
}
```

## Anelli polinomiali modulo $f$

Sia $k$ un campo e $f \in k[x]$ monico di grado $d \ge 1$, con la scomposizione $f = g_1^{e_1} \cdots g_r^{e_r}$ in irriducibili monici distinti. Gli ideali massimali di $k[x]/(f)$ sono i $(g_i)$, e il teorema cinese dei resti dà
$$ k[x]/(f) \cong k[x]/(g_1^{e_1}) \times \dots \times k[x]/(g_r^{e_r}) . $$ {#eq:nart-split-poly}
Il fattore $k[x]/(g_i^{e_i})$ è locale con campo residuo $k[x]/(g_i)$. Quindi la struttura di $k[x]/(f)$ dipende da come $f$ si scompone su $k$.

::: example ex:nart-x4 (L'anello $k[x]/(x^4 - 1)$ su tre campi)
Su $\mathbb{Q}$, $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, quindi $\mathbb{Q}[x]/(x^4 - 1) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$, un prodotto di campi. Su $\mathbb{F}_5$ il polinomio ha le quattro radici $1, 2, 3, 4$, quindi l'anello è $\mathbb{F}_5^4$. Su $\mathbb{F}_2$, $x^4 - 1 = (x + 1)^4$, quindi $\mathbb{F}_2[x]/(x^4 - 1)$ è locale, con ideale massimale $(x + 1)$ e come unici idempotenti $0$ e $1$.
:::

::: algorithm alg:nart-split-poly (I fattori locali di $\mathbb{F}_p[x]/(f)$)
Ingressi: un primo $p$ e un polinomio monico $f \in \mathbb{F}_p[x]$ di grado almeno $1$. Uscita: i fattori $g^e$ dell'@eq:nart-split-poly, ciascuno con il proprio idempotente.

1. Per $d = 1, 2, \dots$ fintanto che $2d$ è al più il grado di ciò che resta di $f$, dividi ogni monico $g$ di grado $d$ quante volte possibile. Un tale $g$ è irriducibile, perché i suoi fattori di grado minore sono già stati eliminati.
2. Se resta una parte di grado almeno $1$, è irriducibile, con esponente $1$.
3. Per ogni fattore $q = g^e$, poni $m = f/q$. Allora $e_q = m \cdot (m^{-1} \bmod q) \bmod f$ è $1$ modulo $q$ e $0$ modulo $m$.
:::

```go file=examples/A7/artinian/artinian.go region=split-poly
rest := f
for d := 1; 2*d <= len(rest)-1; d++ {
    pd := 1
    for i := 0; i < d; i++ {
        pd *= p
    }
    for c := 0; c < pd; c++ { // every monic g of degree d; one that divides rest is irreducible
        g, e := monic(d, c, p), 0
        for {
            q, r := divmod(rest, g, p)
            if len(r) > 0 {
                break
            }
            rest, e = q, e+1
        }
        if e > 0 {
            fs = append(fs, PolyFactor{G: g, E: e})
        }
    }
}
if len(rest) > 1 { // what is left has no factor of degree at most half its own, so it is irreducible
    fs = append(fs, PolyFactor{G: rest, E: 1})
}
for i := range fs {
    q := Poly{1}
    for j := 0; j < fs[i].E; j++ {
        q = mul(q, fs[i].G, p)
    }
    m, _ := divmod(f, q, p)                                  // f = q m with q and m coprime
    _, fs[i].Idem = divmod(mul(m, invMod(m, q, p), p), f, p) // 1 modulo q and 0 modulo m
}
```

I test verificano che $\mathbb{F}_2[x]/(x^4 - 1)$ ha un solo fattore $(x + 1)^4$ con idempotente $1$. Su $\mathbb{F}_5$ trovano quattro fattori lineari i cui idempotenti hanno somma $1$. Su $\mathbb{F}_3$ i fattori sono $x - 1$, $x + 1$ e $x^2 + 1$. Il metodo delle divisioni di prova è lento per gradi grandi. Il metodo di Berlekamp di A4 scompone più in fretta, con l'algebra lineare su $\mathbb{F}_p$ (@ex:irrt-berlekamp).

::: check chk:nart-structure
1. Scomponi $\mathbb{Z}/72$ in anelli locali ed elenca i suoi idempotenti.
2. $\mathbb{R}[x]/(x^2 + 1)^2$ è locale? E $\mathbb{C}[x]/(x^2 + 1)^2$?
3. Trova l'idempotente del fattore $\mathbb{F}_5[x]/(x - 1)$ di $\mathbb{F}_5[x]/(x^4 - 1)$.
:::
