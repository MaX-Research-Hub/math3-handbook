---
title: Il metodo chakravala
source: content/T1-elementary-number-theory/08-pell/05-pell-chakravala.md
source_hash: "99b5642b"
translator: agent
reviewed_by: ""
---

Bhaskara II risolse $x^2 - 61y^2 = 1$ cinque secoli prima dell'Europa, e senza frazioni continue. Il suo **metodo chakravala**, il metodo ciclico, compone a ogni passo una terna corrente con una terna piccola ben scelta.

## Il passo

Supponi $a^2 - d b^2 = k$ con $\gcd(a, b) = 1$. Per ogni intero $m$, la terna $(m, 1, m^2 - d)$ è anch'essa soluzione della sua equazione, e la composizione (@prop:pell-composition) dà
$$
(am + db)^2 - d(a + bm)^2 = k(m^2 - d) .
$$
Se $k$ divide $a + bm$, si può dividere tutto per $k^2$. Bhaskara scelse un $m > 0$ di questo tipo con $|m^2 - d|$ il più piccolo possibile [@oconnor2002pe].

::: proposition prop:pell-chakravala (Il passo chakravala)
Sia $a^2 - d b^2 = k \neq 0$ con $\gcd(a, b) = 1$, e sia $m$ un intero con $k \mid a + bm$. Allora
$$
a' = \frac{am + db}{|k|}, \qquad b' = \frac{a + bm}{|k|}, \qquad k' = \frac{m^2 - d}{k}
$$
sono interi con $a'^2 - d b'^2 = k'$ e $\gcd(a', b') = 1$.
:::

::: proof
Un primo che divide $b$ e $k = a^2 - db^2$ divide $a$, quindi $\gcd(b, k) = 1$. Poiché $a \equiv -bm$ e $a^2 \equiv d b^2 \pmod k$, si ha $b^2 (m^2 - d) \equiv 0 \pmod k$, quindi $k \mid m^2 - d$ e $k'$ è un intero. Inoltre $am + db = m(a + bm) - b(m^2 - d)$ è divisibile per $k$, quindi $a'$ è un intero. Dividendo per $k^2$ l'identità composta ottieni $a'^2 - d b'^2 = k'$. Infine $a b' - b a' = (a^2 - d b^2)/|k| = \pm 1$, quindi $\gcd(a', b') = 1$.
:::

La condizione $k \mid a + bm$ determina $m$ modulo $|k|$: poiché $\gcd(b, k) = 1$, essa equivale a $m \equiv -a b^{-1} \pmod{|k|}$. In quella classe, il numero $m$ con $|m^2 - d|$ minimo è o il più grande sotto $\sqrt d$ o il più piccolo sopra di esso. Il metodo parte dall'intero $a$ più vicino a $\sqrt d$, con $b = 1$, e ripete il passo finché $k = 1$.

::: algorithm alg:pell-chakravala (Il metodo chakravala)
1. dato $d > 0$, non quadrato
2. sia $a$ l'intero più vicino a $\sqrt d$, $b = 1$ e $k = a^2 - d$
3. finché $k \neq 1$
4. | trova $m > 0$ con $m \equiv -a b^{-1} \pmod{|k|}$ e $|m^2 - d|$ minimo
5. | sostituisci $(a, b, k)$ con $((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k)$
6. restituisci $(a, b)$
:::

## Due esempi

Per $d = 67$ si parte da $a = 8$: $64 - 67 = -3$. La tabella elenca ogni terna e l'$m$ che vi ha portato.

| passo | $m$ | $a$ | $b$ | $k$ |
| --- | --- | --- | --- | --- |
| 0 | | 8 | 1 | $-3$ |
| 1 | 7 | 41 | 5 | 6 |
| 2 | 5 | 90 | 11 | $-7$ |
| 3 | 9 | 221 | 27 | $-2$ |
| 4 | 9 | 1899 | 232 | $-7$ |
| 5 | 5 | 3577 | 437 | 6 |
| 6 | 7 | 9053 | 1106 | $-3$ |
| 7 | 8 | 48842 | 5967 | 1 |

Nel passo 1, $3 \mid 8 + m$ dà $m \equiv 1 \pmod 3$, e $m = 7$ rende $|m^2 - 67| = 18$ il più piccolo. Allora $a' = (56 + 67)/3 = 41$, $b' = (8 + 7)/3 = 5$ e $k' = -18/(-3) = 6$. L'ultima riga è la soluzione fondamentale $48842^2 - 67 \cdot 5967^2 = 1$.

Bhaskara si fermò prima. Quando al passo 3 si ha $k = -2$, la regola di Brahmagupta conclude con una sola mossa: componendo $(221, 27)$ con se stessa si ottiene norma $4$, e dividendo per 2 si ha una soluzione di norma 1 (@exr:pell-brahmagupta-two). Per $d = 61$ il metodo richiede 13 passi, con $k = 3, -4, -5, 5, 4, -3, -1, -3, 4, 5, -5, -4, 3, 1$ fino a $(1766319049, 226153980)$.

## Relazione con le frazioni continue

Ogni coppia $(a, b)$ del chakravala per $d = 61$ è una convergente di $\sqrt{61}$: le prime sono $8/1$, $39/5$, $164/21$, $453/58$, $1523/195$, $5639/722$, $29718/3805$. Alcune convergenti vengono saltate, come $7/1$, $125/16$ e $1070/137$. Quindi il chakravala percorre le convergenti con passi più lunghi. La @fig:pell-chakravala confronta i due conteggi di passi per $d \leq 200$.

::: figure fig:pell-chakravala {fig=t1-pell-chakravala width=0.75}
Per ogni $d \leq 200$ non quadrato, il numero di convergenti fino alla soluzione fondamentale rispetto al numero di passi del chakravala. Nessun punto si trova sopra la diagonale tratteggiata, quindi il chakravala non richiede mai più passi; per $d = 61$ ne richiede 13 contro 22.
:::

La funzione Go `Chakravala` segue l'@alg:pell-chakravala con interi grandi. Conserva tutte le terne in modo che i test possano esaminarle.

```go file=examples/T1/pell/pell.go region=chakravala
// Chakravala runs Bhaskara's cyclic method for d > 0 not a square. It starts
// from the integer a nearest to the square root of d, with b = 1 and
// k = a^2 - d. Each step picks m > 0 with k | a + bm and |m^2 - d| least,
// and replaces (a, b, k) by ((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k).
// It stops at k = 1 and returns all the triples.
func Chakravala(d int64) []Step {
    r, _ := contfrac.Sqrt(d)
    a := r
    if (r+1)*(r+1)-d < d-r*r {
        a = r + 1
    }
    steps := []Step{{big.NewInt(a), big.NewInt(1), a*a - d}}
    D := big.NewInt(d)
    for steps[len(steps)-1].K != 1 {
        s := steps[len(steps)-1]
        k := s.K
        ak := abs(k)
        K := big.NewInt(ak)
        // m = -a b^(-1) mod |k|; b and k are coprime
        res := big.NewInt(0)
        if ak > 1 {
            inv := new(big.Int).ModInverse(new(big.Int).Mod(s.B, K), K)
            res.Mul(inv, s.A).Neg(res).Mod(res, K)
        }
        rm := res.Int64()
        m := r - ((r-rm)%ak+ak)%ak // largest m <= r in the class of rm
        if m <= 0 || abs(m*m-d) > abs((m+ak)*(m+ak)-d) {
            m += ak
        }
        M := big.NewInt(m)
        na := new(big.Int).Mul(s.A, M)
        na.Add(na, new(big.Int).Mul(D, s.B)).Quo(na, K)
        nb := new(big.Int).Mul(s.B, M)
        nb.Add(nb, s.A).Quo(nb, K)
        steps = append(steps, Step{na, nb, (m*m - d) / k})
    }
    return steps
}
```

I test verificano per ogni $d \leq 2000$ che il metodo si fermi, che raggiunga la soluzione fondamentale, che ogni terna soddisfi $a^2 - d b^2 = k$ e che ogni coppia $(a, b)$ sia una convergente di $\sqrt d$. Qui non è dimostrato che il metodo termina sempre. Bhaskara lo sapeva per esperienza, e i test lo confermano per $d \leq 2000$.

::: check chk:pell-chakravala
1. Esegui il chakravala per $d = 13$, partendo da $a = 4$. Quanti passi richiede?
2. Nel passo 2 per $d = 67$, verifica che $m = 5$ sia la scelta giusta.
3. Perché $k$ e $b$ devono essere coprimi affinché il passo abbia senso?
:::
