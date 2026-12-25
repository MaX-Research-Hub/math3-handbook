---
title: Codifica di successioni in aritmetica
source: content/F2-logic/11-incompleteness/02-inc-beta.md
source_hash: "12e23198"
translator: agent
reviewed_by: ""
---

Il programma della @prop:inc-derivation-check funziona con successioni finite: la successione di simboli di una formula e i nodi di un albero. Una formula di $\mathcal{L}_A$ parla solo di numeri, con $0$, $S$, $+$, $\cdot$ e $<$. Non ha un simbolo per l'esponente in $p_i^{a_i + 1}$, né un modo diretto di dire «esiste una successione». La funzione $\beta$ di Gödel risolve il problema. Codifica con due soli numeri una successione finita di lunghezza qualsiasi, ed è definita solo con $+$ e $\cdot$.

::: definition def:inc-beta (Funzione $\beta$ di Gödel)
La **funzione $\beta$ di Gödel** è la funzione $\beta : \mathbb{N}^3 \to \mathbb{N}$ data da
$$ \beta(c, d, i) = \text{il resto della divisione di } c \text{ per } 1 + (i + 1) d . $$
:::

::: lean def:inc-beta
:::

Il grafo di $\beta$ è definito in $\mathfrak{N}$ da una formula limitata. La formula $B(c, d, i, w)$ qui sotto dice che $w = \beta(c, d, i)$:
$$ w < S(S(i) \cdot d) \wedge \exists q < S(c) \; \bigl( c = q \cdot S(S(i) \cdot d) + w \bigr) . $$
Per la @prop:pa-delta-zero-absolute, la teoria $\mathsf{Q}$ decide ogni istanza di $B$ con numerali.

::: theorem thm:inc-beta (Il lemma β)
Per ogni successione finita $a_0, a_1, \dots, a_k$ di numeri naturali esistono $c, d \in \mathbb{N}$ tali che $\beta(c, d, i) = a_i$ per ogni $i \leq k$.
:::

::: proof
Sia $s$ il più grande tra i numeri $k, a_0, \dots, a_k$ e sia $d = s!$. Poniamo $m_i = 1 + (i + 1) d$ per $i \leq k$.

Per prima cosa mostriamo che gli $m_i$ sono coprimi a due a due. Sia $i < j \leq k$ e supponiamo che un primo $p$ divida $m_i$ e $m_j$. Allora $p$ divide
$$ (j + 1) m_i - (i + 1) m_j = (j + 1) - (i + 1) = j - i . $$
Quindi $p \leq j - i \leq k \leq s$ e $p$ divide $s! = d$. Ma $p$ divide $m_i = 1 + (i + 1) d$, quindi $p$ divide $1$, che è falso.

In secondo luogo vale $a_i \leq s \leq d < m_i$ per ogni $i$. Per il teorema cinese dei resti (@thm:chinese-remainder), applicato $k$ volte, esiste $c$ tale che $c \equiv a_i \pmod{m_i}$ per ogni $i \leq k$. Poiché $0 \leq a_i < m_i$, il resto della divisione di $c$ per $m_i$ è $a_i$, cioè $\beta(c, d, i) = a_i$.
:::

::: lean thm:inc-beta
:::

Il $d$ della dimostrazione è spesso molto più grande del necessario. Per la successione $3, 1, 4, 1, 5$ la dimostrazione prende $s = 5$ e $d = 120$, e i moduli $121, 241, 361, 481, 601$. Ma anche $d = 6$ funziona: i moduli $7, 13, 19, 25, 31$ sono coprimi a due a due e maggiori degli elementi. La @fig:inc-beta mostra la decodifica.

::: figure fig:inc-beta {fig=f2-inc-beta width=0.95}
La successione $3, 1, 4, 1, 5$ codificata dai due numeri $c = 763\,101$ e $d = 6$. L'$i$-esimo elemento è il resto della divisione di $c$ per $1 + (i + 1) d$, quindi i cinque moduli sono $7, 13, 19, 25, 31$. Il numero $c$ è il più piccolo numero con questi cinque resti, trovato con il teorema cinese dei resti.
:::

::: algorithm alg:inc-beta (Parametri per la funzione β)
Ingresso: una successione $a_0, \dots, a_k$. Uscita: $c$ e $d$ tali che $\beta(c, d, i) = a_i$ per $i \leq k$.

1. sia $s$ il più grande tra $k, a_0, \dots, a_k$, e $d = s!$
2. sia $c = 0$ e $M = 1$
3. per $i = 0, 1, \dots, k$: sia $m = 1 + (i + 1) d$; trova $t < m$ tale che $c + t M \equiv a_i \pmod{m}$, usando l'inverso di $M$ modulo $m$; sostituisci $c$ con $c + t M$ e $M$ con $M m$
4. restituisci $c$ e $d$
:::

Dopo il passo 3 per $i$, il numero $c$ ha i resti giusti rispetto ai moduli $m_0, \dots, m_i$ e $M$ è il loro prodotto. L'inverso esiste perché $M$ e $m$ sono coprimi. Questa è la dimostrazione del @thm:chinese-remainder fatta un modulo alla volta.

```go file=examples/F2/godel/beta.go region=beta

// FindBeta returns c and d with β(c, d, i) = a[i] for each i, as in the proof of Theorem thm:inc-beta. It takes
// d = s! for s the largest of k and the entries, where a has k + 1 entries, so that the moduli 1 + (i + 1)d are
// pairwise coprime and larger than the entries. Then the Chinese remainder theorem gives c below their product.
func FindBeta(a []int64) (c, d *big.Int) {
    s := int64(len(a) - 1)
    for _, x := range a {
        s = max(s, x)
    }
    d = big.NewInt(1)
    for j := int64(2); j <= s; j++ {
        d.Mul(d, big.NewInt(j))
    }
    c, M := big.NewInt(0), big.NewInt(1) // c solves the congruences for the entries so far, modulo M
    for i, x := range a {
        m := new(big.Int).Mul(big.NewInt(int64(i)+1), d)
        m.Add(m, big.NewInt(1))
        // Find c' = c + tM with c' ≡ x (mod m): t = (x − c)·M⁻¹ mod m.
        t := new(big.Int).Sub(big.NewInt(x), c)
        t.Mul(t, new(big.Int).ModInverse(M, m))
        t.Mod(t, m)
        c.Add(c, t.Mul(t, M))
        M.Mul(M, m)
    }
    return c, d
}
```

I test eseguono l'@alg:inc-beta su ogni successione di lunghezza al massimo $3$ con elementi al massimo $20$, e su $3000$ successioni casuali di lunghezza da $4$ a $6$, e verificano ogni elemento con $\beta$.

## Ricorsione con addizione e moltiplicazione

Il lemma $\beta$ permette a una formula di dire «esiste una successione finita con queste proprietà». Una funzione definita per ricorsione è il valore alla fine di una successione di calcoli, quindi il suo grafo diventa definibile. Per esempio, $y = 2^x$ vale in $\mathfrak{N}$ se e solo se esiste una successione $a_0, \dots, a_x$ con $a_0 = 1$, $a_{i + 1} = 2 a_i$ per $i < x$ e $a_x = y$. Per il @thm:inc-beta questo vale se e solo se
$$ \exists c \, \exists d \; \Bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; \bigl( B(c, d, i, w) \wedge B(c, d, S(i), w + w) \bigr) \wedge B(c, d, x, y) \Bigr) $$
è vera in $x$ e $y$. Lo stesso metodo definisce $p_i$, il codice $\langle a_1, \dots, a_k \rangle$ e ogni passo del programma della @prop:inc-derivation-check. Il quantificatore $\exists w$ è limitato, perché $\beta(c, d, i) \leq c$. Quindi la formula ha la forma $\exists c \, \exists d \; \theta$ con $\theta$ limitata, ed è equivalente in $\mathfrak{N}$ a una formula $\Sigma_1$ $\exists e \; \theta'$, dove $e$ limita $c$ e $d$. La @sec:inc-representable enuncia ciò che segue.

::: check chk:inc-beta
1. Calcola $\beta(100, 2, i)$ per $i = 0, 1, 2, 3$.
2. Perché la dimostrazione del @thm:inc-beta richiede $s \geq k$, e non solo $s \geq a_i$ per ogni $i$?
3. Scrivi una formula che definisce l'insieme $\{(x, y) : y = x!\}$ in $\mathfrak{N}$, nello stile della formula per $2^x$.
:::
