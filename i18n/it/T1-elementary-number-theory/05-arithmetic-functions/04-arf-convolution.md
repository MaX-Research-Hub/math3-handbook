---
title: Convoluzione di Dirichlet
source: content/T1-elementary-number-theory/05-arithmetic-functions/04-arf-convolution.md
source_hash: "d013e712"
translator: agent
reviewed_by: ""
---

Le somme sui divisori della @sec:arf-multiplicative hanno una forma comune. Ognuna accoppia un divisore $d$ di $n$ con il divisore complementare $n/d$. Questa sezione trasforma quella forma in un prodotto di funzioni.

::: definition def:arf-convolution (Convoluzione di Dirichlet)
La convoluzione di Dirichlet di due funzioni aritmetiche $f$ e $g$ è la funzione aritmetica
$$
(f * g)(n) = \sum_{d \mid n} f(d) \, g(n/d) = \sum_{de = n} f(d) \, g(e) ,
$$
dove la seconda somma è estesa alle coppie di interi positivi $(d, e)$ con $de = n$.
:::

Questo prodotto $f * g$ è la **convoluzione di Dirichlet**, o prodotto di Dirichlet, di $f$ e $g$. Le coppie $(d, e)$ con $de = n$ sono i punti a coordinate intere sull'iperbole $xy = n$ nel primo quadrante, come nella @fig:arf-convolution. Sono $\tau(n)$.

::: figure fig:arf-convolution {fig=t1-arf-convolution width=0.5}
Le sei coppie $(d, e)$ con $de = 12$ sull'iperbole $xy = 12$. Il valore $(f * g)(12)$ somma $f(d) g(e)$ su questi punti.
:::

::: example ex:arf-convolution-examples (Funzioni note come prodotti)
Con $f * \mathbf{1}(n) = \sum_{d \mid n} f(d)$, le funzioni della @sec:arf-functions diventano prodotti:
$$
\tau = \mathbf{1} * \mathbf{1}, \qquad \sigma = \mathrm{id} * \mathbf{1}, \qquad \sigma_k = \mathrm{id}_k * \mathbf{1}, \qquad \mathrm{id} = \varphi * \mathbf{1} .
$$
Qui $\mathrm{id}_k(n) = n^k$, e l'ultima identità è il @thm:ord-sum-phi. Inoltre $f * \varepsilon = f$ per ogni $f$, poiché solo la coppia $(n, 1)$ ha $\varepsilon(e) \neq 0$.
:::

::: proposition prop:arf-convolution-rules (Regole del prodotto)
Per funzioni aritmetiche $f$, $g$ e $h$:

1. $f * g = g * f$;
2. $(f * g) * h = f * (g * h)$;
3. $f * \varepsilon = f$;
4. $f * (g + h) = f * g + f * h$.
:::

::: proof
La prima somma della @def:arf-convolution è simmetrica nei due fattori della coppia $(d, e)$, il che dà la parte 1. Per la parte 2, tutti e due i membri in $n$ sono uguali a
$$
\sum_{abc = n} f(a) \, g(b) \, h(c) ,
$$
la somma sulle terne di interi positivi con prodotto $n$. Il primo membro raggruppa le terne secondo $d = ab$, il secondo secondo $e = bc$. La parte 3 è nell'@ex:arf-convolution-examples, e la parte 4 segue dalla proprietà distributiva in ogni termine.
:::

Quindi le funzioni aritmetiche con $+$ e $*$ formano un anello commutativo con identità $\varepsilon$. La domanda successiva è quali funzioni hanno un inverso in questo anello.

::: theorem thm:arf-convolution-group (Inversi di Dirichlet)
Una funzione aritmetica $f$ ha un inverso di Dirichlet, una funzione $g$ con $f * g = \varepsilon$, se e solo se $f(1) \neq 0$. L'inverso è unico ed è dato da $g(1) = 1/f(1)$ e, per $n > 1$,
$$
g(n) = -\frac{1}{f(1)} \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) .
$$
:::

::: proof
Se $f * g = \varepsilon$, allora $f(1) g(1) = \varepsilon(1) = 1$, quindi $f(1) \neq 0$. Viceversa supponi $f(1) \neq 0$. L'equazione $(f * g)(n) = \varepsilon(n)$ si scrive
$$
f(1) \, g(n) + \sum_{d \mid n, \, d > 1} f(d) \, g(n/d) = \varepsilon(n) .
$$
Per $n = 1$ dà $g(1) = 1/f(1)$. Per $n > 1$ la somma coinvolge $g$ solo nei valori $n/d < n$, così la formula del teorema definisce $g(n)$ uno dopo l'altro per $n = 2, 3, \dots$, ed è l'unica scelta. Quindi $g$ esiste ed è unica.
:::

Scrivi $f^{-1}$ per l'inverso. Con la @prop:arf-convolution-rules, il teorema afferma che le funzioni con $f(1) \neq 0$ formano un gruppo abeliano rispetto a $*$. Le funzioni con $f(1) = 1$ formano un sottogruppo, e così le funzioni moltiplicative.

::: proposition prop:arf-convolution-multiplicative (Prodotti di funzioni moltiplicative)
Se $f$ e $g$ sono moltiplicative, allora $f * g$ e $f^{-1}$ sono moltiplicative.
:::

::: proof
Sia $h = f * g$. Allora $h(1) = 1$. Sia $\gcd(m, n) = 1$. Per il @lem:arf-divisor-split, i divisori $d$ di $mn$ sono i prodotti $d_1 d_2$ con $d_1 \mid m$ e $d_2 \mid n$, ognuno una volta, e allora $mn/d = (m/d_1)(n/d_2)$ è anch'esso un prodotto di fattori coprimi. Quindi
$$
h(mn) = \sum_{d_1 \mid m} \sum_{d_2 \mid n} f(d_1) f(d_2) \, g(m/d_1) \, g(n/d_2) = h(m) \, h(n) .
$$
Per l'inverso, sia $k$ la funzione moltiplicativa con $k(p^a) = f^{-1}(p^a)$ per ogni potenza di primo. Allora $f * k$ è moltiplicativa per la prima parte. In una potenza di primo il suo valore coinvolge $f$ e $k$ solo in potenze dello stesso primo, dove $k$ coincide con $f^{-1}$. Quindi $f * k$ coincide con $\varepsilon$ in tutte le potenze di primo. Tutte e due sono moltiplicative, quindi $f * k = \varepsilon$, e $k = f^{-1}$ per unicità.
:::

Questa proposizione contiene il @thm:arf-multiplicative-sum, il caso $g = \mathbf{1}$. Dà anche un controllo rapido delle identità: due funzioni moltiplicative sono uguali appena coincidono sulle potenze di primo.

## Calcolo di prodotti e inversi

Per tabulare $f * g$ su $1, \dots, N$, si scorrono le coppie $(d, e)$ con $de \leq N$ e si aggiunge $f(d) g(e)$ alla voce $de$. L'inverso segue la dimostrazione del @thm:arf-convolution-group: si calcolano $g(1), g(2), \dots$ uno dopo l'altro, e si aggiunge ogni nuovo valore alle somme che lo richiedono.

::: algorithm alg:arf-convolution (Prodotto e inverso di Dirichlet)
1. date $f$ e $g$ su $1, \dots, N$; poni $h(m) = 0$ per ogni $m$
2. per $d = 1, \dots, N$ e per $e = 1, \dots, \lfloor N/d \rfloor$
3. | aggiungi $f(d) \, g(e)$ a $h(de)$
4. restituisci $h = f * g$
5. per l'inverso: poni $s(m) = 0$ per ogni $m$ e $g(1) = 1/f(1)$
6. per $e = 1, \dots, N$
7. | se $e > 1$, poni $g(e) = -s(e)/f(1)$
8. | per $d = 2, \dots, \lfloor N/e \rfloor$, aggiungi $f(d) \, g(e)$ a $s(de)$
:::

Quando il passo 7 viene eseguito, $s(e)$ contiene già $\sum f(d) g(e/d)$ sui divisori $d > 1$ di $e$, poiché ogni $g(e/d)$ con $e/d < e$ è stato calcolato in precedenza. Il numero di coppie $(d, e)$ con $de \leq N$ è $\sum_{d \leq N} \lfloor N/d \rfloor$, circa $N \log N$ secondo la @sec:arf-averages. Il pacchetto `arith` implementa tutte e due le parti, e i suoi test verificano $\mu * \mathbf{1} = \varepsilon$, $\varphi * \mathbf{1} = \mathrm{id}$ e $\mathrm{id} * \mathbf{1} = \sigma$ fino a $10^5$.

```go file=examples/T1/arith/conv.go region=conv
    for d := 1; d <= n; d++ {
        for e := 1; d*e <= n; e++ {
            h[d*e] += f[d] * g[e]
        }
    }
```

::: check chk:arf-convolution
1. Calcola $(\mathrm{id} * \mathrm{id})(12)$ e dimostra che $\mathrm{id} * \mathrm{id} = \mathrm{id} \cdot \tau$, il prodotto puntuale.
2. Trova l'inverso di Dirichlet di $\mathbf{1}$ per $n = 1, \dots, 6$ con la formula del @thm:arf-convolution-group.
3. Dimostra che $f * g$ non è necessariamente moltiplicativa quando solo $f$ lo è.
:::
