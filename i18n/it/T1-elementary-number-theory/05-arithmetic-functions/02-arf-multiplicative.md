---
title: Funzioni moltiplicative
source: content/T1-elementary-number-theory/05-arithmetic-functions/02-arf-multiplicative.md
source_hash: "beb4f552"
translator: agent
reviewed_by: ""
---

F1 ha dimostrato che $\varphi(mn) = \varphi(m) \varphi(n)$ quando $\gcd(m, n) = 1$ (@prop:pc-phi-multiplicative). Molte funzioni aritmetiche condividono questa regola, ed è il motivo per cui sono facili da calcolare.

::: definition def:arf-multiplicative (Funzione moltiplicativa)
Una funzione aritmetica $f$ è moltiplicativa se $f(1) = 1$ e
$$
f(mn) = f(m) f(n) \quad \text{ogni volta che } \gcd(m, n) = 1 .
$$
È completamente moltiplicativa se $f(1) = 1$ e $f(mn) = f(m) f(n)$ per ogni $m$ e ogni $n$.
:::

Una $f$ di questo tipo è una **funzione moltiplicativa**, oppure una **funzione completamente moltiplicativa** nel secondo caso. La condizione $f(1) = 1$ esclude soltanto la funzione nulla: se $f(mn) = f(m) f(n)$ per $m, n$ coprimi e $f(n) \neq 0$ per qualche $n$, allora $f(n) = f(n \cdot 1) = f(n) f(1)$ impone $f(1) = 1$.

Sia $f$ moltiplicativa e $n = p_1^{a_1} \cdots p_r^{a_r}$ con primi distinti $p_i$. Le potenze di primi $p_i^{a_i}$ sono coprimi a due a due, quindi
$$
f(n) = f(p_1^{a_1}) f(p_2^{a_2}) \cdots f(p_r^{a_r}) .
$$
Quindi una funzione moltiplicativa è determinata dai suoi valori nelle potenze di primi, e ogni scelta di questi valori ne definisce una. Una funzione completamente moltiplicativa è determinata dai suoi valori nei primi, poiché allora $f(p^a) = f(p)^a$.

Gli esempi visti finora si dividono così.

- Completamente moltiplicative: $\mathbf{1}$, $\mathrm{id}$, le potenze $n^k$, $\varepsilon$ e $\lambda$. Per $\lambda$ questo vale perché $\Omega(mn) = \Omega(m) + \Omega(n)$ per ogni $m$ e ogni $n$.
- Moltiplicative ma non completamente: $\varphi$ e $\mu$, e le funzioni $\tau$ e $\sigma_k$ (per la @prop:arf-tau-sigma-formulas qui sotto). Per $\mu$, un prodotto $mn$ di interi privi di quadrati coprimi è privo di quadrati con $\omega(mn) = \omega(m) + \omega(n)$, e se $m$ o $n$ non è privo di quadrati, nemmeno $mn$ lo è.
- Non moltiplicative: $\omega$, $\Omega$ e $\Lambda$, che si annullano tutte in 1.

::: pitfall pit:arf-coprime-needed (La regola richiede fattori coprimi)
Per una funzione moltiplicativa, $f(mn) = f(m) f(n)$ può non valere quando $m$ e $n$ hanno un primo comune. Per esempio $\tau(4) = 3$, mentre $\tau(2) \tau(2) = 4$; e $\varphi(4) = 2 \neq \varphi(2)^2$. Scomponi sempre $n$ in potenze di primi diversi prima di moltiplicare.
:::

## Somme sui divisori

Il teorema seguente costruisce nuove funzioni moltiplicative da quelle che hai già. Si basa su un fatto sui divisori.

::: lemma lem:arf-divisor-split (Divisori di un prodotto)
Sia $\gcd(m, n) = 1$. Ogni divisore positivo $d$ di $mn$ si scrive in modo unico come $d = d_1 d_2$ con $d_1 \mid m$ e $d_2 \mid n$. Inoltre $\gcd(d_1, d_2) = 1$.
:::

::: proof
I primi di $m$ e di $n$ sono diversi. Per la @prop:pc-divisors, un divisore $d$ di $mn$ è un prodotto di potenze di questi primi, con esponenti al più quelli in $mn$. Sia $d_1$ il prodotto delle potenze dei primi di $m$, e $d_2$ quello delle potenze dei primi di $n$. Allora $d_1 \mid m$, $d_2 \mid n$ e $d = d_1 d_2$. Ogni scrittura $d = d_1 d_2$ di questo tipo deve dividere i primi in questo modo, quindi è unica. I due fattori non hanno primi in comune.
:::

::: theorem thm:arf-multiplicative-sum (Le somme sui divisori restano moltiplicative)
Se $f$ è moltiplicativa, allora anche la funzione
$$
F(n) = \sum_{d \mid n} f(d) .
$$
:::

::: proof
Intanto $F(1) = f(1) = 1$. Sia $\gcd(m, n) = 1$. Per il @lem:arf-divisor-split, al variare di $d$ tra i divisori di $mn$, la coppia $(d_1, d_2)$ percorre tutte le coppie formate da un divisore di $m$ e un divisore di $n$, ognuna esattamente una volta. Poiché $d_1$ e $d_2$ sono coprimi, $f(d) = f(d_1) f(d_2)$. Quindi
$$
F(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) = \Big( \sum_{d_1 \mid m} f(d_1) \Big) \Big( \sum_{d_2 \mid n} f(d_2) \Big) = F(m) F(n) .
$$
:::

Con $f = \mathbf{1}$ il teorema mostra che $\tau$ è moltiplicativa, e con $f(n) = n^k$ mostra lo stesso per $\sigma_k$. I valori nelle potenze di primi sono facili da trovare: i divisori di $p^a$ sono $1, p, \dots, p^a$.

::: proposition prop:arf-tau-sigma-formulas (Formule per tau e sigma)
Sia $n = p_1^{a_1} \cdots p_r^{a_r}$ con primi distinti $p_i$. Allora
$$
\tau(n) = \prod_{i=1}^{r} (a_i + 1), \qquad \sigma(n) = \prod_{i=1}^{r} \frac{p_i^{a_i + 1} - 1}{p_i - 1}, \qquad \sigma_k(n) = \prod_{i=1}^{r} \frac{p_i^{k(a_i + 1)} - 1}{p_i^k - 1} \quad (k \geq 1).
$$
:::

::: proof
Per il @thm:arf-multiplicative-sum ogni funzione è moltiplicativa, quindi basta considerare $n = p^a$. I suoi divisori sono $p^j$ per $0 \leq j \leq a$. Sono $a + 1$ e la somma delle loro potenze $k$-esime è la somma geometrica $1 + p^k + \dots + p^{ka} = (p^{k(a+1)} - 1)/(p^k - 1)$.
:::

La @fig:arf-divisor-lattice mostra perché la somma si scrive come prodotto. I divisori di $72 = 2^3 \cdot 3^2$ formano una griglia, una riga per ogni potenza di 3. Ogni riga è una potenza di 3 moltiplicata per la riga $1, 2, 4, 8$, quindi le righe danno $15$, $45$ e $135$, e $\sigma(72) = 15 \cdot (1 + 3 + 9) = 195$.

::: figure fig:arf-divisor-lattice {fig=t1-arf-divisor-lattice width=0.7}
I 12 divisori di $72 = 2^3 \cdot 3^2$. Il divisore $2^i 3^j$ si trova nella colonna $i$ e nella riga $j$; un passo a destra moltiplica per 2, un passo in alto per 3. Le somme di riga sono $15$, $3 \cdot 15$ e $9 \cdot 15$, quindi $\sigma(72) = 15 \cdot 13 = 195$ e $\tau(72) = 4 \cdot 3 = 12$.
:::

Lo stesso ragionamento dà la formula di F1 per $\varphi$, e molto altro. Applica il @thm:arf-multiplicative-sum a $\varphi$ stessa: la funzione $n \mapsto \sum_{d \mid n} \varphi(d)$ è moltiplicativa, e in $p^a$ vale $1 + (p - 1) + (p^2 - p) + \dots + (p^a - p^{a-1}) = p^a$. Questa è una seconda dimostrazione del @thm:ord-sum-phi.

## Costruire una tabella

Le regole qui sopra suggeriscono un modo per tabulare $\varphi$, $\mu$, $\tau$ e $\sigma$ fino a $N$ senza scomporre. Il crivello lineare trova il minimo fattore primo $\ell(m)$ di ogni $m \leq N$. Scrive ogni numero composto $m$ esattamente una volta, come $m = ip$ con $p = \ell(m)$. Quando $p$ non divide $i$, i fattori $i$ e $p$ sono coprimi e i valori si moltiplicano. Quando $p$ divide $i$, cresce soltanto la potenza di $p$, e il crivello conserva questa potenza per ogni $m$.

::: algorithm alg:arf-sieve (Un crivello lineare per funzioni aritmetiche)
1. dato $N$; poni $\ell(m) = 0$ per $2 \leq m \leq N$, l'elenco dei primi vuoto e tutti i valori in 1 uguali a 1
2. per $i = 2, 3, \dots, N$
3. | se $\ell(i) = 0$, allora $i$ è primo: poni $\ell(i) = i$, aggiungi $i$ all'elenco e poni i valori in $i$
4. | per ogni primo $p$ dell'elenco con $p \leq \ell(i)$ e $ip \leq N$
5. | | poni $\ell(ip) = p$
6. | | se $p = \ell(i)$, calcola i valori in $ip$ da quelli in $i$, con l'esponente di $p$ aumentato di uno
7. | | altrimenti moltiplica ogni valore in $i$ per il valore in $p$
:::

Nel passo 6, scrivi $i = p^a r$ con $p \nmid r$. Allora $\varphi(ip) = p \varphi(i)$, $\mu(ip) = 0$, $\tau(ip) = \tau(i) (a + 2)/(a + 1)$ e $\sigma(ip) = p \sigma(i) + \sigma(r)$. L'ultima regola vale perché $\sigma(p^{a+1}) = p \sigma(p^a) + 1$. Ogni $m \leq N$ viene raggiunto una sola volta, quindi il crivello richiede circa $N$ passi. Il pacchetto `arith` lo implementa; i suoi test confrontano la tabella con conti diretti fino a 2000.

```go file=examples/T1/arith/sieve.go region=sieve
    for i := 2; i <= n; i++ {
        if t.LP[i] == 0 { // i is prime
            t.LP[i], primes = i, append(primes, i)
            t.Phi[i], t.Mu[i], t.Tau[i], t.Sigma[i] = int64(i-1), -1, 2, int64(i+1)
            exp[i], pw[i] = 1, int64(i)
        }
        for _, p := range primes {
            m := i * p
            if p > t.LP[i] || m > n {
                break
            }
            t.LP[m] = p
            if p == t.LP[i] { // p already divides i
                exp[m], pw[m] = exp[i]+1, pw[i]*int64(p)
                t.Phi[m] = t.Phi[i] * int64(p)
                t.Mu[m] = 0
                t.Tau[m] = t.Tau[i] / int64(exp[i]+1) * int64(exp[i]+2)
                t.Sigma[m] = t.Sigma[i]*int64(p) + t.Sigma[i/int(pw[i])]
            } else { // gcd(i, p) = 1: multiply the values
                exp[m], pw[m] = 1, int64(p)
                t.Phi[m] = t.Phi[i] * int64(p-1)
                t.Mu[m] = -t.Mu[i]
                t.Tau[m] = t.Tau[i] * 2
                t.Sigma[m] = t.Sigma[i] * int64(p+1)
            }
        }
    }
```

::: check chk:arf-multiplicative
1. Calcola $\tau(1000)$, $\sigma(1000)$ e $\sigma_2(12)$ con la @prop:arf-tau-sigma-formulas.
2. È $f(n) = 2^{\omega(n)}$ moltiplicativa? È completamente moltiplicativa?
3. Dimostra che $\sum_{d \mid n} \mu(d)^2 = 2^{\omega(n)}$.
:::
