---
title: La definizione di limite
source: content/N1-calculus/02-sequences/02-seq-limit-definition.md
source_hash: "2faeb2ca"
translator: agent
reviewed_by: ""
---

Prendi $a_n = (2n + 1)/(n + 1)$. I suoi termini $\tfrac32, \tfrac53, \tfrac74, \dots, \tfrac{21}{11}, \dots$ si avvicinano a 2, e possiamo dire di quanto:
$$ \left\lvert a_n - 2 \right\rvert = \left\lvert \frac{2n + 1 - 2n - 2}{n + 1} \right\rvert = \frac{1}{n + 1} . $$ {#eq:seq-error}
Quindi la distanza da 2 è minore di $0.25$ quando $n + 1 > 4$, cioè per ogni $n \ge 4$. È minore di $0.1$ per ogni $n \ge 10$, e minore di $0.001$ per ogni $n \ge 1000$. Per quanto piccola sia la tolleranza che scegli, da un certo indice in poi i termini restano entro quella tolleranza. Questo è il contenuto della definizione.

::: definition def:sequence-limit (Limite di una successione)
Sia $(a_n)$ una successione di numeri reali e sia $L \in \mathbb{R}$. La successione tende a $L$, e $L$ è il **limite** di $(a_n)$, se per ogni $\varepsilon > 0$ esiste un indice $N$ tale che
$$ \lvert a_n - L \rvert < \varepsilon \quad \text{per ogni } n \ge N . $$
Scriviamo $a_n \to L$ oppure $\lim_{n \to \infty} a_n = L$.
:::

::: lean def:sequence-limit
:::

In simboli, $a_n \to L$ significa
$$ \forall \varepsilon > 0 \;\; \exists N \;\; \forall n \ge N : \;\; \lvert a_n - L \rvert < \varepsilon . $$ {#eq:seq-limit-quantifiers}
Per l'@eq:reals-abs-interval la disuguaglianza $\lvert a_n - L \rvert < \varepsilon$ dice $L - \varepsilon < a_n < L + \varepsilon$: il termine si trova nella fascia aperta di semiampiezza $\varepsilon$ attorno a $L$. La @fig:seq-epsilon-band mostra la fascia per due valori di $\varepsilon$. Più $\varepsilon$ è piccolo, più grande è l'indice $N$ da cui in poi i termini restano dentro.

::: figure fig:seq-epsilon-band {fig=n1-epsilon-band width=1}
La successione $a_n = (2n + 1)/(n + 1)$ e la fascia di semiampiezza $\varepsilon$ attorno al suo limite 2. (a) Per $\varepsilon = 0.25$ ogni termine da $N = 4$ in poi si trova nella fascia. (b) Per $\varepsilon = 0.1$ la fascia è più stretta e $N = 10$. I termini grigi prima di $N$ non contano.
:::

::: definition def:convergent-sequence (Successioni convergenti e divergenti)
Una successione **converge**, o è **convergente**, se ha un limite $L \in \mathbb{R}$. Una successione che non ha limite **diverge**, o è **divergente**.
:::

## La definizione come gioco

Leggi l'@eq:seq-limit-quantifiers come una partita tra due giocatori. Lo sfidante sceglie una tolleranza $\varepsilon > 0$. Il difensore risponde con un indice $N$. Poi lo sfidante sceglie un qualsiasi $n \ge N$, e il difensore vince il turno se $\lvert a_n - L \rvert < \varepsilon$. L'enunciato $a_n \to L$ afferma che il difensore può vincere ogni turno: qualunque sia $\varepsilon$, esiste una risposta $N$ che funziona per tutti gli $n$ successivi. Una dimostrazione di $a_n \to L$ è una regola che calcola un $N$ vincente a partire da $\varepsilon$. La @fig:seq-epsilon-game mostra un turno vinto da ciascuno dei due giocatori.

::: figure fig:seq-epsilon-game {fig=n1-epsilon-game width=1}
Due turni del gioco, uno vinto da ciascun giocatore. (a) Per $a_n = 1/\sqrt{n}$ e $L = 0$ lo sfidante sceglie $\varepsilon = 0.2$. Il difensore risponde $N = 26$: poiché $1/\sqrt{n} < 0.2$ esattamente quando $n > 25$, ogni termine da $n = 26$ in poi è nella fascia. (b) Per $a_n = (-1)^n$ e l'affermazione $L = 1$, lo sfidante sceglie $\varepsilon = \tfrac12$. Qualunque $N$ risponda il difensore, il primo $n$ dispari che segue dà $a_n = -1$, fuori dalla fascia.
:::

::: example ex:seq-limit-proofs (Limiti dalla definizione)
1. $1/n \to 0$. Dato $\varepsilon > 0$, il @cor:reals-one-over-n fornisce un $N$ con $1/N < \varepsilon$. Per $n \ge N$ si ha $\lvert 1/n - 0 \rvert = 1/n \le 1/N < \varepsilon$.
2. $(3n + 1)/(n + 2) \to 3$. Qui $\lvert a_n - 3 \rvert = 5/(n + 2) < 5/n$. Dato $\varepsilon > 0$, prendi un intero $N > 5/\varepsilon$. Per $n \ge N$, $\lvert a_n - 3 \rvert < 5/n \le 5/N < \varepsilon$. Per $\varepsilon = 0.01$ questa dimostrazione dà $N = 501$. La risposta più piccola che funziona è $N = 499$, perché $5/(n + 2) < 0.01$ esattamente quando $n \ge 499$. La dimostrazione non deve trovare il più piccolo $N$: basta un $N$ che funzioni.
3. Una successione costante $a_n = c$ tende a $c$: ogni $N$ funziona, poiché $\lvert a_n - c \rvert = 0$.
4. $1/\sqrt{n} \to 0$. Dato $\varepsilon > 0$, prendi un intero $N > 1/\varepsilon^2$. Per $n \ge N$, $\sqrt{n} \ge \sqrt{N} > 1/\varepsilon$, quindi $1/\sqrt{n} < \varepsilon$.
:::

Le dimostrazioni condividono uno schema. Prima si semplifica $\lvert a_n - L \rvert$ e la si maggiora con un'espressione semplice in $n$, come $5/n$. Poi si sceglie $N$ in modo che l'espressione semplice sia minore di $\varepsilon$ per $n \ge N$. La maggiorazione può essere generosa: deve solo tendere a 0.

## Come dimostrare che una successione diverge

Per negare l'@eq:seq-limit-quantifiers, il Capitolo 2 di F1 ti dice di scambiare ogni quantificatore con l'altro e di negare la disuguaglianza. Quindi $(a_n)$ non tende a $L$ quando
$$ \exists \varepsilon > 0 \;\; \forall N \;\; \exists n \ge N : \;\; \lvert a_n - L \rvert \ge \varepsilon . $$ {#eq:seq-not-limit}
A parole: c'è una fascia attorno a $L$ da cui la successione continua a uscire, per quanto lontano si cominci. Il pannello (b) della @fig:seq-epsilon-game lo mostra.

::: example ex:seq-alternating-diverges (La successione $(-1)^n$ diverge)
Sia $L$ un qualsiasi numero reale e prendi $\varepsilon = 1$. Per la disuguaglianza triangolare,
$$ 2 = \lvert 1 - (-1) \rvert \le \lvert 1 - L \rvert + \lvert L - (-1) \rvert , $$
quindi almeno uno dei numeri $1$ e $-1$ dista da $L$ almeno 1. Ogni coda di $(-1)^n$ contiene entrambi i valori, quindi per ogni $N$ esiste un $n \ge N$ tale che $\lvert (-1)^n - L \rvert \ge 1$. Per l'@eq:seq-not-limit nessun $L$ è un limite, e la successione diverge.
:::

::: pitfall pit:seq-quantifier-order
L'ordine dei quantificatori conta. Nell'@eq:seq-limit-quantifiers l'indice $N$ viene dopo $\varepsilon$ e può dipendere da esso. Se li scambi, «$\exists N \; \forall \varepsilon > 0 \; \forall n \ge N$», un unico $N$ deve funzionare per ogni $\varepsilon$. Allora $\lvert a_n - L \rvert$ è minore di ogni numero positivo, quindi $a_n = L$ per ogni $n \ge N$. Questo è un enunciato molto più forte, e $1/n \to 0$ non lo soddisfa.
:::

## Piccole modifiche alla definizione

Due modifiche alla definizione non ne cambiano il significato, e le dimostrazioni le usano spesso.

::: remark rem:seq-c-epsilon (Va bene anche un multiplo di epsilon)
Supponiamo che esista una costante $C > 0$ tale che per ogni $\varepsilon > 0$ ci sia un $N$ con $\lvert a_n - L \rvert \le C \varepsilon$ per ogni $n \ge N$. Allora $a_n \to L$. Dato $\varepsilon > 0$, applica la condizione a $\varepsilon' = \varepsilon/(2C)$: da un certo indice in poi, $\lvert a_n - L \rvert \le \varepsilon/2 < \varepsilon$. Quindi in una dimostrazione puoi concludere con $3\varepsilon$ oppure con $\le \varepsilon$ al posto di $< \varepsilon$.
:::

::: remark rem:seq-tails (I limiti dipendono solo dalle code)
Se $(a_n)$ e $(b_n)$ coincidono da un certo indice $K$ in poi, allora $a_n \to L$ se e solo se $b_n \to L$: dato $\varepsilon$, se un indice $N$ funziona per una successione, $\max(N, K)$ funziona per l'altra. In particolare, spostare gli indici non cambia il limite: $a_n \to L$ se e solo se $a_{n+1} \to L$.
:::

## Calcolo dell'indice

Per una successione di numeri razionali con un limite noto, un programma può cercare l'indice $N$. Non può controllare infiniti termini, quindi esamina i termini fino a un indice massimo e restituisce il più piccolo $N$ da cui in poi tutti quei termini si trovano nella fascia. La risposta è un indizio, non una dimostrazione: per $(-1)^n$ e $L = 1$ con indice massimo 50, l'ultimo termine è $1$ e la ricerca risponde $N = 50$, che è sbagliato.

::: algorithm alg:seq-index (L'indice per una tolleranza)
1. data una successione $(a_n)$, un numero $L$, una tolleranza $\varepsilon > 0$ e un indice massimo $m$
2. poni $N = m + 1$
3. per $n = m, m - 1, \dots, 1$
4. | se $\lvert a_n - L \rvert \ge \varepsilon$ fermati
5. | poni $N = n$
6. restituisci $N$
:::

La funzione Go seguente lo fa con aritmetica esatta sui razionali, usando `math/big`. Per $a_n = (3n + 1)/(n + 2)$, $L = 3$ e indice massimo $10^5$ restituisce $49$, $499$ e $4999$ per $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$. Sono le stesse risposte che si ricavano da $5/(n + 2) < \varepsilon$.

```go file=examples/N1/limits/index.go region=index
// Index returns the smallest N <= max such that |a_n - L| < eps for every n with N <= n <= max,
// or max+1 if even a_max fails. It looks only at the terms up to max: a proof must cover the rest.
func Index(a Seq, L, eps *big.Rat, max int64) int64 {
    d := new(big.Rat)
    N := max + 1
    for n := max; n >= 1; n-- {
        d.Sub(a(n), L)
        d.Abs(d)
        if d.Cmp(eps) >= 0 {
            break // a_n is outside the band, so N cannot be n or smaller
        }
        N = n
    }
    return N
}
```

::: check chk:seq-limit-definition
1. Per $a_n = (2n + 1)/(n + 1)$, trova il più piccolo $N$ che funziona per $\varepsilon = 0.02$.
2. Dimostra dalla definizione che $(n - 1)/(2n) \to \tfrac12$.
3. Scrivi la negazione di «$a_n \to 0$» con i quantificatori, e mostra che $a_n = 1 + 1/n$ la soddisfa.
:::
