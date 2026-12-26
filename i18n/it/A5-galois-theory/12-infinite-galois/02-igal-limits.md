---
title: Limiti inversi e gruppi profiniti
source: content/A5-galois-theory/12-infinite-galois/02-igal-limits.md
source_hash: "37ad2386"
translator: agent
reviewed_by: ""
---

Gli interi profiniti sono costruiti a partire dai gruppi finiti $\mathbb{Z}/n$ e dalle applicazioni di riduzione tra essi. La stessa costruzione funziona per qualsiasi famiglia di gruppi collegata da applicazioni compatibili. Questa sezione dà la ricetta generale e i suoi primi esempi, gli interi $p$-adici.

## Sistemi inversi

Un insieme diretto è un insieme $I$ con un ordine parziale in cui due elementi qualsiasi hanno una limitazione superiore. Gli interi positivi ordinati per divisibilità ne sono un esempio: $m$ e $n$ dividono entrambi $\operatorname{lcm}(m, n)$. Gli interi positivi con l'ordine usuale ne sono un altro.

::: definition def:igal-inverse-limit (Limite inverso)
Sia $I$ un insieme diretto. Un sistema inverso di gruppi su $I$ è una famiglia di gruppi $G_i$, $i \in I$, con un omomorfismo $\pi_{ij} \colon G_j \to G_i$ per ogni coppia $i \leq j$. Le applicazioni devono soddisfare $\pi_{ii} = \mathrm{id}$ e $\pi_{ij}\pi_{jk} = \pi_{ik}$ per $i \leq j \leq k$. Il suo **limite inverso** è il sottogruppo
$$ \varprojlim G_i = \Big\{ (g_i)_{i \in I} \in \prod_{i \in I} G_i : \pi_{ij}(g_j) = g_i \text{ per ogni } i \leq j \Big\} $$
del prodotto. L'applicazione $\pi_i \colon \varprojlim G_i \to G_i$ prende la $i$-esima componente.
:::

::: lean def:igal-inverse-limit
:::

La condizione $\pi_{ij}(g_j) = g_i$ è chiusa rispetto ai prodotti e agli inversi, poiché ogni $\pi_{ij}$ è un omomorfismo. Quindi il limite inverso è un sottogruppo. Allo stesso modo, un sistema inverso di anelli, con omomorfismi di anelli, ha per limite inverso un anello.

::: definition def:igal-profinite-group (Gruppo profinito)
Un **gruppo profinito** è un gruppo della forma $\varprojlim G_i$ per un sistema inverso di gruppi finiti $G_i$, insieme ai kernel delle applicazioni $\pi_i$.
:::

::: lean def:igal-profinite-group
:::

I kernel sono importanti perché danno al gruppo la sua forma. Due elementi sono vicini quando coincidono in molti $G_i$, cioè quando il loro quoziente appartiene a un kernel piccolo. La @sec:igal-krull trasforma questa idea in una topologia.

Due esempi sono a portata di mano. I gruppi $\mathbb{Z}/n$ con le riduzioni $\mathbb{Z}/n \to \mathbb{Z}/m$ per $m \mid n$ danno $\widehat{\mathbb{Z}} = \varprojlim \mathbb{Z}/n$. Questi sono anelli, quindi $\widehat{\mathbb{Z}}$ è un anello. Ogni gruppo finito $G$ è profinito: basta prendere $I = \{1\}$ e $G_1 = G$.

## Gli interi p-adici

Fissiamo un primo $p$ e ordiniamo gli esponenti $k \geq 1$ nel modo usuale. Gli anelli $\mathbb{Z}/p^k$ con le riduzioni $\mathbb{Z}/p^{k+1} \to \mathbb{Z}/p^k$ danno l'anello $\mathbb{Z}_p = \varprojlim \mathbb{Z}/p^k$ degli interi $p$-adici. Un elemento è una successione $(x_1, x_2, \dots)$ con $x_k \in \mathbb{Z}/p^k$ e $x_{k+1} \equiv x_k \pmod{p^k}$. In N3 lo stesso anello è la palla unitaria chiusa di $\mathbb{Q}_p$, e la successione è $(x \bmod p^k)_k$.

Per $p = 2$ le scelte formano un albero binario (@fig:igal-tree). Ogni elemento di $\mathbb{Z}/2^k$ ha due sollevamenti a $\mathbb{Z}/2^{k+1}$, cioè $x$ e $x + 2^k$. Un elemento di $\mathbb{Z}_2$ è un cammino che parte dalla radice e attraversa l'albero.

::: figure fig:igal-tree {fig=a5-igal-tree width=0.95}
Il sistema inverso $\mathbb{Z}/2 \leftarrow \mathbb{Z}/4 \leftarrow \mathbb{Z}/8 \leftarrow \mathbb{Z}/16$ come albero. Ogni resto modulo $2^{k+1}$ è collegato alla sua riduzione modulo $2^k$. Il cammino $1, 3, 7, 15, \dots$ è l'intero 2-adico $-1$, e il cammino $1, 3, 3, 11, \dots$ è $1/3$.
:::

::: example ex:igal-two-adic (Due interi 2-adici)
L'intero $-1$ è il cammino $(1, 3, 7, 15, \dots)$, con $x_k = 2^k - 1$. Il numero $1/3$ è anch'esso un intero 2-adico. A ogni livello, 3 è dispari, quindi ha un inverso modulo $2^k$:
$$ 3 \cdot 1 \equiv 1 \pmod 2,\quad 3 \cdot 3 \equiv 1 \pmod 4 \text{ e} \pmod 8,\quad 3 \cdot 11 \equiv 1 \pmod{16} \text{ e} \pmod{32},\quad 3 \cdot 43 \equiv 1 \pmod{64} . $$
Questi inversi sono compatibili, poiché un inverso modulo $2^{k+1}$ si riduce a un inverso modulo $2^k$. Quindi $1/3 = (1, 3, 3, 11, 11, 43, \dots)$, e $3 \cdot (1/3) = 1$ in $\mathbb{Z}_2$. L'intero 2 non ha inverso, poiché $2x \equiv 1 \pmod 2$ non ha soluzione.
:::

Lo stesso ragionamento mostra che $x \in \mathbb{Z}_p$ è un elemento invertibile esattamente quando $x_1 \neq 0$. Quindi il gruppo degli elementi invertibili è $\mathbb{Z}_p^\times = \varprojlim (\mathbb{Z}/p^k)^\times$, un gruppo profinito. La funzione `Inverses` calcola i livelli di $1/a$.

```go file=examples/A5/profinite/profinite.go region=units
// Order returns the multiplicative order of a modulo m, for gcd(a, m) = 1.
func Order(a, m int) int {
    x := Mod(a, m)
    for k := 1; ; k++ {
        if x == 1%m {
            return k
        }
        x = x * Mod(a, m) % m
    }
}

// Inverses returns the inverses of a modulo p, p^2, ..., p^k. They form a
// compatible family, the p-adic integer 1/a.
func Inverses(a, p, k int) []int {
    var out []int
    q := 1
    for j := 1; j <= k; j++ {
        q *= p
        for x := 1; x < q; x++ {
            if Mod(a*x, q) == 1 {
                out = append(out, x)
                break
            }
        }
    }
    return out
}
```

## Quanto sono grandi i limiti

Un cammino attraverso l'albero della @fig:igal-tree è una successione di cifre binarie $b_1, b_2, \dots$, con $x_k = b_1 + 2b_2 + \dots + 2^{k-1}b_k$. Ogni successione di cifre dà un cammino. Quindi $\mathbb{Z}_2$ è in biiezione con l'insieme di tutte le successioni 0-1. Per il procedimento diagonale di Cantor (@thm:cantor-diagonal), $\mathbb{Z}_2$ è non numerabile. Gli interi sono i cammini le cui cifre, da un certo punto in poi, sono tutte 0 o tutte 1.

::: proposition prop:igal-zhat-product (Gli interi profiniti come prodotto) {lean="none: the statement compares the profinite integers with a product of p-adic integers, which is left to a later pass"}
L'applicazione che invia $(a_n)_n \in \widehat{\mathbb{Z}}$ alla famiglia $\big((a_{\ell^k})_{k \geq 1}\big)_{\ell}$, su tutti i primi $\ell$, è un isomorfismo di anelli
$$ \widehat{\mathbb{Z}} \to \prod_{\ell \text{ primo}} \mathbb{Z}_\ell . $$
In particolare $\widehat{\mathbb{Z}}$ è non numerabile, mentre il suo sottogruppo $\mathbb{Z}$ è numerabile.
:::

::: proof
L'applicazione è un omomorfismo di anelli, poiché le operazioni agiscono livello per livello. È iniettiva: se $a_{\ell^k} = 0$ per tutte le potenze di primi, scriviamo $n = \ell_1^{k_1}\cdots\ell_r^{k_r}$. La compatibilità dà $a_n \equiv 0$ modulo ogni $\ell_i^{k_i}$, quindi $a_n = 0$ per il teorema cinese dei resti (@cor:rcrt-f1).

È suriettiva. Dati $x^{(\ell)} \in \mathbb{Z}_\ell$ per ogni $\ell$, sia $a_n$ la classe con $a_n \equiv x^{(\ell)}_{k} \pmod{\ell^{k}}$ per ogni potenza di primo $\ell^{k}$ che divide esattamente $n$. Se $m \mid n$, allora $a_n \bmod m$ soddisfa le condizioni che definiscono $a_m$. Quindi la famiglia è compatibile, e viene mandata nella famiglia data. L'ultima affermazione segue dal fatto che il fattore $\mathbb{Z}_2$ non è numerabile.
:::

Sotto questo isomorfismo la famiglia $e$ dell'@ex:igal-not-power è $(0, 1, 1, 1, \dots)$: zero in $\mathbb{Z}_2$ e uno in $\mathbb{Z}_\ell$ per ogni $\ell$ dispari. Questo spiega perché $e^2 = e$, e mostra di nuovo che $e$ non è un intero. Il Frobenius è $(1, 1, 1, \dots)$ in ogni fattore.

::: check chk:igal-limits
1. Scrivi l'intero 3-adico $-1$ come successione $(x_1, x_2, x_3)$ di resti modulo $3, 9, 27$.
2. Trova $1/5$ in $\mathbb{Z}_2$ al livello $2^4$.
3. Quale elemento di $\mathbb{Z}_2 \times \mathbb{Z}_3 \times \mathbb{Z}_5 \times \cdots$ corrisponde all'intero 6?
:::
