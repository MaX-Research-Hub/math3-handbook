---
title: Il teorema di struttura, forma dei divisori elementari
source: content/A4-rings/09-pid-modules/06-snf-elementary.md
source_hash: "8c27e46a"
translator: agent
reviewed_by: ""
---

I fattori invarianti si possono scomporre ancora. Il teorema cinese dei resti del Capitolo 7 scompone un modulo ciclico $R/(d)$ in pezzi, uno per ogni fattore irriducibile di $d$.

::: proposition prop:snf-crt-split (Scomposizione di un modulo ciclico)
Sia $R$ un dominio a ideali principali e sia $d = u p_1^{e_1} \cdots p_k^{e_k}$ con $u$ invertibile, $p_1, \dots, p_k$ irriducibili a due a due non associati, ed $e_i \geq 1$. Allora
$$ R/(d) \cong R/(p_1^{e_1}) \oplus \dots \oplus R/(p_k^{e_k}) $$
come $R$-moduli, tramite l'applicazione $a + (d) \mapsto (a + (p_1^{e_1}), \dots, a + (p_k^{e_k}))$.
:::

::: proof
Per $i \neq j$ gli elementi $p_i^{e_i}$ e $p_j^{e_j}$ non hanno nessun fattore irriducibile in comune, quindi per la fattorizzazione unica hanno massimo comune divisore $1$. Per la @prop:ufd-pid-bezout, $(p_i^{e_i}) + (p_j^{e_j}) = R$, dunque gli ideali sono a due a due coprimi. Il loro prodotto è $(p_1^{e_1} \cdots p_k^{e_k}) = (d)$. Per il @thm:rcrt-crt l'applicazione dell'enunciato è un isomorfismo di anelli $R/(d) \to R/(p_1^{e_1}) \times \dots \times R/(p_k^{e_k})$. L'applicazione conserva le somme e la moltiplicazione per elementi di $R$, quindi è un isomorfismo di $R$-moduli, e il prodotto diretto di un numero finito di moduli coincide con la loro somma diretta.
:::

::: lean prop:snf-crt-split
:::

::: definition def:snf-elementary-divisors (Divisori elementari di un modulo)
Sia $M$ un $R$-modulo finitamente generato con fattori invarianti $d_1, \dots, d_t$. Scriviamo ogni $d_i$ come un elemento invertibile moltiplicato per un prodotto di potenze $p^e$, $e \geq 1$, di elementi irriducibili, a due a due non associati. Le potenze $p^e$ che compaiono, considerando tutti gli $i$ insieme e contate con le ripetizioni, sono i **divisori elementari del modulo** $M$. Ognuno è definito a meno di un elemento invertibile.
:::

::: theorem thm:snf-elementary (La forma dei divisori elementari)
Sia $M$ un modulo finitamente generato su un dominio a ideali principali $R$, di rango $s$.

1. $M \cong R^s \oplus R/(q_1) \oplus \dots \oplus R/(q_l)$, dove $q_1, \dots, q_l$ sono i divisori elementari di $M$.
2. Siano $q_1, \dots, q_l$ potenze qualsiasi $p^e$, $e \geq 1$, di elementi irriducibili. Per ogni irriducibile $p$, a meno di associati, elenchiamo gli esponenti delle potenze di $p$ tra i $q_j$ come $a_1(p) \geq a_2(p) \geq \dots$, con $a_i(p) = 0$ oltre la fine dell'elenco. Sia $t$ la lunghezza massima di questi elenchi, e poniamo
$$ d_{t + 1 - i} = \prod_p p^{a_i(p)} \qquad (1 \leq i \leq t) . $$
Allora $d_1 \mid d_2 \mid \dots \mid d_t$, nessun $d_i$ è un elemento invertibile, e $R/(q_1) \oplus \dots \oplus R/(q_l) \cong R/(d_1) \oplus \dots \oplus R/(d_t)$.
:::

::: proof
Punto 1. Per il @thm:snf-structure, $M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$. Scomponiamo ogni $R/(d_i)$ tramite la @prop:snf-crt-split.

Punto 2. Per ogni $p$ gli esponenti decrescono, quindi $a_{i+1}(p) \leq a_i(p)$, e $d_{t - i}$ divide $d_{t + 1 - i}$. Esiste un $p$ con un elenco di lunghezza $t$, quindi $a_i(p) \geq 1$ per ogni $i \leq t$, e $p$ divide ogni $d_i$. Quindi nessun $d_i$ è un elemento invertibile. Per la @prop:snf-crt-split, $R/(d_{t + 1 - i})$ è la somma diretta degli $R/(p^{a_i(p)})$ con $a_i(p) \geq 1$. Considerando tutti gli $i$ insieme, ogni $q_j$ compare esattamente una volta.
:::

Le due forme contengono quindi la stessa informazione. Per passare dai fattori invarianti ai divisori elementari, scomponiamo ogni $d_i$. Per tornare indietro, scriviamo le potenze di ogni primo su una riga, con le potenze più grandi a destra, e moltiplichiamo lungo le colonne. La @fig:snf-two-forms-table lo mostra per un gruppo di ordine $720$.

::: figure fig:snf-two-forms-table {fig=a4-snf-two-forms-table width=0.75}
Dai divisori elementari ai fattori invarianti, per il gruppo abeliano con divisori elementari $2, 2, 4, 3, 3, 5$. Ogni riga contiene le potenze di un primo, con la più grande a destra, e una casella vuota conta come $1$. I prodotti delle tre colonne sono i fattori invarianti $2$, $6$ e $60$, e $2 \cdot 6 \cdot 60 = 720$.
:::

::: example ex:snf-order-720 (I gruppi abeliani di ordine 720)
Poiché $720 = 2^4 \cdot 3^2 \cdot 5$, un gruppo abeliano di ordine $720$ ha tra i divisori elementari potenze di $2$ con esponenti di somma $4$, potenze di $3$ con esponenti di somma $2$, e il numero $5$. Esistono $5$ partizioni di $4$ e $2$ di $2$, quindi esistono $10$ gruppi di questo tipo, come conta la @prop:fab-count-p-power di A3. La tabella dà entrambe le forme per ciascuno.

| divisori elementari | fattori invarianti |
| --- | --- |
| $16, 9, 5$ | $720$ |
| $16, 3, 3, 5$ | $3, 240$ |
| $2, 8, 9, 5$ | $2, 360$ |
| $2, 8, 3, 3, 5$ | $6, 120$ |
| $4, 4, 9, 5$ | $4, 180$ |
| $4, 4, 3, 3, 5$ | $12, 60$ |
| $2, 2, 4, 9, 5$ | $2, 2, 180$ |
| $2, 2, 4, 3, 3, 5$ | $2, 6, 60$ |
| $2, 2, 2, 2, 9, 5$ | $2, 2, 2, 90$ |
| $2, 2, 2, 2, 3, 3, 5$ | $2, 2, 6, 30$ |

Il gruppo è ciclico solo nella prima riga. La @sec:snf-uniqueness mostra che i dieci gruppi sono a due a due non isomorfi.
:::

Su $F[x]$ i divisori elementari sono potenze di polinomi irriducibili. Su $\mathbb{C}$ ogni polinomio irriducibile è $x - \lambda$, a meno di un elemento invertibile, quindi i divisori elementari di $V_A$ sono le potenze $(x - \lambda)^e$. Ciascuna dà un blocco di Jordan di dimensione $e$ per l'autovalore $\lambda$, ed è così che il Capitolo 10 recupera la forma di Jordan.

## Calcolo della struttura

Su $\mathbb{Z}$ l'intero calcolo è meccanico.

::: algorithm alg:snf-structure (La struttura di un modulo sugli interi)
Ingressi: una matrice $A$ di interi, di dimensioni $n \times k$. Output: il rango, i fattori invarianti e i divisori elementari di $\mathbb{Z}^n / A\mathbb{Z}^k$.

1. trova la forma normale di Smith $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ di $A$ tramite l'@alg:snf-smith
2. il rango è $s = n - r$
3. i fattori invarianti sono i $d_i$ con $d_i > 1$
4. scomponi ogni fattore invariante in potenze di primi; queste sono i divisori elementari
:::

La funzione `StructureOf` del pacchetto realizza l'algoritmo. Scompone con le divisioni di prova, che vanno bene per esempi con fattori invarianti piccoli.

```go file=examples/A4/smith/structure.go region=structure
// StructureOf reads the structure of Z^n / A Z^k from the Smith form of A.
func StructureOf(a [][]int64) Structure {
    n := len(a)
    s := Smith[*big.Int](Int{}, Ints(a))
    st := Structure{Free: n - s.Rank}
    for _, d := range s.Diagonal() {
        if d.Cmp(big.NewInt(1)) == 0 {
            continue // Z/(1) = 0 adds nothing
        }
        st.Invariant = append(st.Invariant, d)
        for _, pe := range primePowers(d) {
            st.Elementary = append(st.Elementary, pe)
        }
    }
    sort.Slice(st.Elementary, func(i, j int) bool {
        x, y := st.Elementary[i], st.Elementary[j]
        if c := x[0].Cmp(y[0]); c != 0 {
            return c < 0
        }
        return x[1].Cmp(y[1]) < 0
    })
    return st
}

// primePowers splits d > 1 into the prime powers p^e of the Chinese
// remainder theorem, by trial division.
func primePowers(d *big.Int) [][2]*big.Int {
    var out [][2]*big.Int
    m := new(big.Int).Set(d)
    for p := big.NewInt(2); new(big.Int).Mul(p, p).Cmp(m) <= 0; p = new(big.Int).Add(p, big.NewInt(1)) {
        e := 0
        for new(big.Int).Mod(m, p).Sign() == 0 {
            m.Quo(m, p)
            e++
        }
        if e > 0 {
            out = append(out, [2]*big.Int{new(big.Int).Set(p), big.NewInt(int64(e))})
        }
    }
    if m.Cmp(big.NewInt(1)) > 0 {
        out = append(out, [2]*big.Int{m, big.NewInt(1)})
    }
    return out
}
```

Per $A = \operatorname{diag}(4, 6)$ restituisce il rango $0$, i fattori invarianti $2, 12$ e i divisori elementari $2, 4, 3$, elencati come le coppie $(2, 1)$, $(2, 2)$ e $(3, 1)$.

::: check chk:snf-elementary
1. Trova i fattori invarianti e i divisori elementari di $\mathbb{Z}/12 \oplus \mathbb{Z}/18$.
2. Trova i fattori invarianti del gruppo abeliano con divisori elementari $2, 4, 8, 3, 9$, e verifica il suo ordine.
3. Trova i divisori elementari del $\mathbb{Q}[x]$-modulo $\mathbb{Q}[x]/(x^3 - x)$.
:::
