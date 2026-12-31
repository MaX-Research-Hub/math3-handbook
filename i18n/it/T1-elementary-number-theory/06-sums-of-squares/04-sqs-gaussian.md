---
title: Gli interi gaussiani
source: content/T1-elementary-number-theory/06-sums-of-squares/04-sqs-gaussian.md
source_hash: "299da5a9"
translator: agent
reviewed_by: ""
---

L'identità $x^2 + y^2 = (x + yi)(x - yi)$ trasforma una somma di due quadrati in un prodotto. Gauss usò questo anello nel 1832 per studiare i residui di quarta potenza [@irelandrosen1990]. Lavora nell'anello dei numeri $x + yi$.

::: definition def:sqs-gaussian-integer (Interi gaussiani)
Un intero gaussiano è un numero complesso $\alpha = a + bi$ con $a, b \in \mathbb{Z}$. L'insieme di questi è $\mathbb{Z}[i]$.
:::

Ogni $\alpha \in \mathbb{Z}[i]$ è un **intero gaussiano**. Somme, differenze e prodotti di interi gaussiani sono interi gaussiani. La divisibilità è definita come in $\mathbb{Z}$: $\beta \mid \alpha$ se $\alpha = \kappa \beta$ per qualche $\kappa \in \mathbb{Z}[i]$.

::: definition def:sqs-norm (Norma)
La norma di $\alpha = a + bi$ è $N(\alpha) = \alpha \bar\alpha = a^2 + b^2$, dove $\bar\alpha = a - bi$.
:::

Quindi $N(\alpha) = |\alpha|^2$ è la **norma di un intero gaussiano** $\alpha$. È un intero non negativo, nullo solo per $\alpha = 0$, e $N(\alpha \beta) = N(\alpha) N(\beta)$, che è di nuovo la @prop:sqs-brahmagupta. Se $\beta \mid \alpha$, allora $N(\beta) \mid N(\alpha)$ in $\mathbb{Z}$. Un elemento invertibile è un divisore di 1. La sua norma divide 1, quindi gli elementi invertibili sono $\pm 1$ e $\pm i$. Due interi gaussiani sono associati se uno è l'altro per un elemento invertibile.

::: definition def:sqs-gaussian-prime (Primo gaussiano)
Un intero gaussiano $\pi$ è primo se non è 0 e non è invertibile, e ogni suo divisore è invertibile o è un associato di $\pi$.
:::

Un $\pi$ di questo tipo è un **primo gaussiano**. Se $N(\pi)$ è un primo di $\mathbb{Z}$, allora $\pi$ è un primo gaussiano, poiché un divisore ha norma 1 oppure $N(\pi)$, e un divisore $\beta$ di norma $N(\pi)$ dà $\pi = \kappa \beta$ con $N(\kappa) = 1$. Quindi $1 + i$, $2 + i$ e $3 + 2i$ sono primi gaussiani, mentre $5 = (2 + i)(2 - i)$ non lo è.

## La divisione con resto

::: proposition prop:sqs-gaussian-division (Divisione con resto)
Siano $\alpha, \beta \in \mathbb{Z}[i]$ con $\beta \neq 0$. Esistono $\kappa, \rho \in \mathbb{Z}[i]$ tali che $\alpha = \kappa \beta + \rho$ e $N(\rho) \leq N(\beta)/2$.
:::

::: proof
Scrivi il numero complesso $\alpha / \beta = s + ti$ con $s, t$ razionali. Siano $m$ e $n$ gli interi più vicini a $s$ e $t$, quindi $|s - m| \leq \frac12$ e $|t - n| \leq \frac12$, e poni $\kappa = m + ni$. Allora $\rho = \alpha - \kappa \beta$ è un intero gaussiano, e
$$
N(\rho) = |\alpha / \beta - \kappa|^2 \, N(\beta) = \bigl( (s - m)^2 + (t - n)^2 \bigr) N(\beta) \leq \tfrac12 N(\beta) .
$$
:::

Il quoziente $\kappa$ è il punto del reticolo più vicino ad $\alpha / \beta$, come nella @fig:sqs-gaussian-division.

::: figure fig:sqs-gaussian-division {fig=t1-sqs-gaussian-division width=0.6}
La divisione di $\alpha = 27 + 23i$ per $\beta = 8 + i$. Il quoziente $\alpha / \beta = (239 + 157i)/65 \approx 3.68 + 2.42i$ si trova nel quadrato di lato 1 attorno a $\kappa = 4 + 2i$. Il resto $\rho = \alpha - \kappa \beta = -3 + 3i$ ha norma $18 \leq 65/2$.
:::

Come in $\mathbb{Z}$, la divisione ripetuta dà l'algoritmo di Euclide. Le norme dei resti decrescono, quindi l'algoritmo termina.

::: algorithm alg:sqs-gaussian-gcd (Algoritmo di Euclide negli interi gaussiani)
1. dati $\alpha, \beta \in \mathbb{Z}[i]$
2. finché $\beta \neq 0$
3. | sia $\kappa$ l'intero gaussiano più vicino ad $\alpha / \beta$
4. | sostituisci $(\alpha, \beta)$ con $(\beta, \alpha - \kappa \beta)$
5. restituisci $\alpha$
:::

Il risultato $\gamma$ è un massimo comune divisore di $\alpha$ e $\beta$: divide tutti e due, e ogni divisore comune lo divide. È unico a meno di elementi invertibili. Eseguendo i passaggi al contrario si scrive $\gamma = \mu \alpha + \nu \beta$ con $\mu, \nu \in \mathbb{Z}[i]$, come nell'identità di Bézout in F1. Le dimostrazioni di F1 valgono quindi identiche. Se un primo gaussiano $\pi$ divide $\alpha \beta$ e non $\alpha$, allora $\gcd(\pi, \alpha) = 1$, quindi $1 = \mu \pi + \nu \alpha$, e $\pi$ divide $\beta = \mu \pi \beta + \nu \alpha \beta$. Questo è il lemma di Euclide in $\mathbb{Z}[i]$. Ogni elemento non nullo e non invertibile è un prodotto di primi gaussiani, per induzione sulla norma. Per il lemma di Euclide questo prodotto è unico a meno dell'ordine e di elementi invertibili. Quindi $\mathbb{Z}[i]$ ha fattorizzazione unica.

## I primi gaussiani

::: theorem thm:sqs-gaussian-primes (I primi gaussiani)
A meno di elementi invertibili, i primi gaussiani sono:

- $1 + i$, di norma 2;
- i primi $q \equiv 3 \pmod 4$ di $\mathbb{Z}$, di norma $q^2$;
- $a + bi$ e $a - bi$ per ogni primo $p = a^2 + b^2 \equiv 1 \pmod 4$, di norma $p$; questi due non sono associati.
:::

::: proof
Sia $\pi$ un primo gaussiano. Divide $\pi \bar\pi = N(\pi)$, un prodotto di primi di $\mathbb{Z}$, quindi per il lemma di Euclide divide uno di essi, diciamo $p$. Allora $N(\pi) \mid N(p) = p^2$, quindi $N(\pi)$ è $p$ oppure $p^2$.

Se $N(\pi) = p$, allora $\pi = a + bi$ con $a^2 + b^2 = p$, quindi $p = 2$ e $\pi$ è un associato di $1 + i$, oppure $p \equiv 1 \pmod 4$. Se $N(\pi) = p^2$, allora $p = \kappa \pi$ con $N(\kappa) = 1$, quindi $p$ stesso è un primo gaussiano. Questo non vale per $p = 2$ e per $p \equiv 1 \pmod 4$, poiché $p = (a + bi)(a - bi)$ con fattori di norma $p$. Quindi $p \equiv 3 \pmod 4$.

Viceversa, ogni numero dell'elenco con norma prima è un primo gaussiano. Lo è anche un primo $q \equiv 3 \pmod 4$: un fattore $\beta$ che non è né un elemento invertibile né un associato avrebbe $N(\beta) = q$, ma $q$ non è una somma di due quadrati. Infine, se $a - bi = \varepsilon (a + bi)$ per un elemento invertibile $\varepsilon$, allora controllando i quattro elementi invertibili ottieni $a = 0$, $b = 0$ oppure $a = \pm b$, il che è impossibile per un primo dispari $a^2 + b^2$.
:::

La @fig:sqs-gaussian-plane mostra i primi gaussiani di norma minore di 400. La figura ha le simmetrie del quadrato, poiché gli elementi invertibili e la coniugazione mandano primi in primi.

::: figure fig:sqs-gaussian-plane {fig=t1-sqs-gaussian-plane width=0.7}
I 316 primi gaussiani $a + bi$ con $a^2 + b^2 < 400$. Sugli assi (arancione) si trovano i primi $q \equiv 3 \pmod 4$ fino a 19 e i loro associati. Gli altri hanno norma prima $2$ oppure $p \equiv 1 \pmod 4$.
:::

Ora possiamo dimostrare la @prop:sqs-r2. Scrivi $n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$, e $p_j = \pi_j \bar\pi_j$. Se $x + yi$ ha norma $n$, la sua fattorizzazione in primi ha la forma
$$
x + yi = \varepsilon \, (1 + i)^c \prod_j \pi_j^{u_j} \bar\pi_j^{\,e_j - u_j} \prod_k q_k^{f_k / 2} ,
$$
poiché le norme devono moltiplicarsi dando $n$. Ogni $q_k$ compare con norma $q_k^2$, quindi tutti gli $f_k$ devono essere pari. Viceversa, ogni scelta dell'elemento invertibile $\varepsilon$ e di $0 \leq u_j \leq e_j$ dà un punto, e per la fattorizzazione unica scelte diverse danno punti diversi. Quindi $r_2(n) = 4 \prod (e_j + 1)$ quando tutti gli $f_k$ sono pari, e 0 altrimenti.

## Trovare x e y rapidamente

Il massimo comune divisore gaussiano trova $p = x^2 + y^2$ in circa $\log p$ passaggi.

::: algorithm alg:sqs-two-squares (Un primo come somma di due quadrati)
1. dato un primo $p \equiv 1 \pmod 4$
2. trova $c$ con $\left(\frac{c}{p}\right) = -1$, provando $c = 2, 3, 4, \dots$
3. sia $a = c^{(p-1)/4} \bmod p$
4. sia $x + yi$ un massimo comune divisore di $p$ e $a + i$, con l'@alg:sqs-gaussian-gcd
5. restituisci $(|x|, |y|)$
:::

Per il criterio di Eulero $a^2 = c^{(p-1)/2} \equiv -1 \pmod p$. Quindi $p \mid a^2 + 1 = (a + i)(a - i)$. Per il @thm:sqs-gaussian-primes, $p = \pi \bar\pi$ con $N(\pi) = p$, e $\pi$ divide $a + i$ oppure $a - i$. Nel secondo caso $\bar\pi$ divide $a + i$. In tutti e due i casi il massimo comune divisore $\gamma$ ha un fattore di norma $p$. Ma $p \nmid a + i$, poiché $(a + i)/p$ ha parte immaginaria $1/p$. Quindi $\gamma$ non è un associato di $p$, e $N(\gamma) = p$. Per $p = 13$ e $a = 5$, una divisione dà $13 = 3 (5 + i) + (-2 - 3i)$, e la successiva ha resto 0. Quindi $13 = 2^2 + 3^2$. Il pacchetto Go `squares` segue l'algoritmo.

```go file=examples/T1/squares/squares.go region=gcd
    for w != (Gauss{}) {
        k := Quo(z, w)            // the lattice point nearest to z/w
        z, w = w, z.Sub(k.Mul(w)) // the remainder has norm at most N(w)/2
    }
    return z
```

::: check chk:sqs-gaussian
1. Calcola $N(3 + 4i)$ e scomponi $3 + 4i$ in primi gaussiani.
2. Quali tra 2, 3, 7 e 13 sono primi gaussiani?
3. Dividi $7 + 5i$ per $2 + i$ con resto, come nella @prop:sqs-gaussian-division.
:::
