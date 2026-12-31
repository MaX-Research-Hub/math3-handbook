---
title: Terne pitagoriche
source: content/T1-elementary-number-theory/09-diophantine/02-dio-pythagoras.md
source_hash: "e3f906ae"
translator: agent
reviewed_by: ""
---

::: definition def:dio-pythagorean-triple (Terna pitagorica)
Una terna pitagorica è una terna $(a, b, c)$ di interi positivi con $a^2 + b^2 = c^2$. Per il teorema di Pitagora queste terne sono i triangoli rettangoli con lati interi.
:::

Se $(a, b, c)$ è una terna, lo è anche $(ka, kb, kc)$ per ogni $k \geq 1$. Viceversa, se $d$ divide due tra $a$, $b$, $c$, allora $d^2$ divide il quadrato del terzo, quindi $d$ divide il terzo. Puoi quindi dividere per il fattore comune e ridurti al caso seguente.

::: definition def:dio-primitive (Terna primitiva)
Una terna pitagorica $(a, b, c)$ è una **terna pitagorica primitiva** se $\gcd(a, b) = 1$. Allora vale anche $\gcd(a, c) = \gcd(b, c) = 1$.
:::

In una terna primitiva, $a$ e $b$ non sono tutti e due pari. Non sono nemmeno tutti e due dispari, perché allora $a^2 + b^2 \equiv 2 \pmod 4$ sarebbe un quadrato. Quindi esattamente un cateto è pari e $c$ è dispari. Il cateto dispari è scritto per primo.

::: theorem thm:dio-pythagorean (Le terne primitive)
Le terne pitagoriche primitive $(a, b, c)$ con $b$ pari sono esattamente
$$
a = m^2 - n^2, \qquad b = 2mn, \qquad c = m^2 + n^2,
$$
dove $m > n > 0$ sono interi coprimi di parità opposta. Coppie diverse $(m, n)$ danno terne diverse.
:::

::: proof
Sia $(a, b, c)$ primitiva con $b$ pari. Allora $c - a$ e $c + a$ sono pari, e
$$
\left(\frac b2\right)^2 = \frac{c + a}{2} \cdot \frac{c - a}{2} .
$$
Poni $u = (c + a)/2$ e $v = (c - a)/2$. Un divisore comune di $u$ e $v$ divide $u + v = c$ e $u - v = a$, quindi $\gcd(u, v) = 1$. Due interi positivi coprimi il cui prodotto è un quadrato sono tutti e due quadrati, per la fattorizzazione unica. Quindi $u = m^2$ e $v = n^2$ con $m > n > 0$ e $\gcd(m, n) = 1$. Allora $c = m^2 + n^2$, $a = m^2 - n^2$ e $b = 2mn$. Poiché $c$ è dispari, $m$ e $n$ hanno parità opposta.

Viceversa, siano $m$ e $n$ come indicato. L'identità $(m^2 - n^2)^2 + (2mn)^2 = (m^2 + n^2)^2$ dà una terna, e $a$ è dispari. Se un primo $p$ divide $a$ e $c$, allora $p$ è dispari e divide $2m^2 = c + a$ e $2n^2 = c - a$, quindi $p$ divide $m$ e $n$. Questo è impossibile, quindi la terna è primitiva. Infine $m^2 = (c + a)/2$ e $n^2 = (c - a)/2$ permettono di ricavare $m$ e $n$ dalla terna.
:::

Le coppie $(2, 1)$, $(3, 2)$, $(4, 1)$, $(4, 3)$, $(5, 2)$ danno $(3, 4, 5)$, $(5, 12, 13)$, $(15, 8, 17)$, $(7, 24, 25)$ e $(21, 20, 29)$. La coppia $(3, 1)$ è esclusa: dà $(8, 6, 10)$, il doppio di $(4, 3, 5)$.

## Punti razionali sulla circonferenza

Dividendo $a^2 + b^2 = c^2$ per $c^2$ si ottiene un punto $(a/c, b/c)$ con coordinate razionali sulla circonferenza goniometrica $x^2 + y^2 = 1$. Le terne corrispondono quindi ai punti razionali della circonferenza. Questi si possono trovare per via geometrica. La circonferenza ha il punto razionale $(-1, 0)$. Una retta passante per esso con pendenza razionale $t$ incontra la circonferenza in un altro punto, e quel punto è razionale (@fig:dio-rational-circle).

::: figure fig:dio-rational-circle {fig=t1-dio-rational-circle width=0.45}
La retta passante per $(-1, 0)$ con pendenza $t = 1/2$ incontra la circonferenza goniometrica di nuovo in $(3/5, 4/5)$. Questo punto dà la terna $(3, 4, 5)$.
:::

::: proposition prop:dio-rational-circle (I punti razionali della circonferenza)
I punti di $x^2 + y^2 = 1$ con coordinate razionali sono $(-1, 0)$ e
$$
\left( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \right), \qquad t \in \mathbb{Q} .
$$
:::

::: proof
Sostituisci $y = t(x + 1)$ in $x^2 + y^2 = 1$. Ottieni $x^2 - 1 + t^2 (x + 1)^2 = 0$, cioè $(x + 1)\bigl((1 + t^2) x - (1 - t^2)\bigr) = 0$. La radice $x = -1$ corrisponde al punto noto, mentre l'altra radice è $x = (1 - t^2)/(1 + t^2)$, con $y = t(x + 1) = 2t/(1 + t^2)$. Le due coordinate sono razionali se lo è $t$. Viceversa, se $(x, y) \neq (-1, 0)$ è un punto razionale, allora $x \neq -1$ e la pendenza $t = y/(x + 1)$ è razionale e riporta a $(x, y)$.
:::

Con $t = n/m$ il punto è $\bigl((m^2 - n^2)/(m^2 + n^2), 2mn/(m^2 + n^2)\bigr)$, di nuovo la formula del @thm:dio-pythagorean. La dimostrazione geometrica funziona per ogni conica con un punto razionale, come mostra la @sec:dio-conics.

## Una tavola babilonese

Il più antico elenco conosciuto di terne pitagoriche è la tavoletta d'argilla Plimpton 322, ora alla Columbia University. Fu scritta nella città di Larsa, nell'Iraq meridionale, intorno al 1800 a.C. [@robson2002]. Le sue quindici righe danno il cateto minore $s$ e l'ipotenusa $d$ di triangoli rettangoli con lati in notazione sessagesimale. Alcune voci furono copiate male, e la @fig:dio-plimpton mostra le righe con queste correzioni.

::: figure fig:dio-plimpton {fig=t1-dio-plimpton width=0.95}
Le righe di Plimpton 322 in notazione moderna: il cateto minore $s$, l'ipotenusa $d$ e il cateto maggiore $l$, che non compare sulla tavoletta. Le voci colorate sono correzioni di errori di copiatura, secondo [@robson2002].
:::

Le terne non sono piccole: la riga 4 è $(12709, 13500, 18541)$. Non possono essere state trovate per tentativi. Ogni riga viene da un numero $x$ e dal suo reciproco, con $s/l = (x - 1/x)/2$ e $d/l = (x + 1/x)/2$ [@robson2002]. Con $x = m/n$ queste sono le formule del @thm:dio-pythagorean divise per $2mn$. I valori di $x$ decrescono da $12/5$ nella prima riga a $9/5$ nell'ultima. Robson sostiene che la tavoletta fosse un elenco di problemi per un insegnante, non una teoria delle terne [@robson2002].

## L'albero delle terne primitive

Ogni terna primitiva $(a, b, c)$ con $a$ dispari, diversa da $(3, 4, 5)$, ha un genitore, e così queste terne formano un albero. B. Berggren lo descrisse nel 1934 [@berggren1934]. Le tre applicazioni
$$
\begin{aligned} A(a, b, c) &= (a - 2b + 2c,\ 2a - b + 2c,\ 2a - 2b + 3c), \\ B(a, b, c) &= (a + 2b + 2c,\ 2a + b + 2c,\ 2a + 2b + 3c), \\ C(a, b, c) &= (-a + 2b + 2c,\ -2a + b + 2c,\ -2a + 2b + 3c) \end{aligned}
$$
mandano una terna primitiva con $a$ dispari a un'altra con ipotenusa maggiore. La @fig:dio-berggren-tree mostra i primi tre livelli. Ogni applicazione conserva $a^2 + b^2 - c^2$. Per una terna primitiva con $a$ dispari diversa da $(3, 4, 5)$, esattamente una delle tre applicazioni inverse dà valori positivi, e fa diminuire $c$. L'@exr:dio-berggren dimostra che ogni terna primitiva con $a$ dispari compare esattamente una volta nell'albero.

::: figure fig:dio-berggren-tree {fig=t1-dio-berggren-tree width=0.95}
I primi tre livelli dell'albero delle terne pitagoriche primitive. Le applicazioni $A$, $B$ e $C$ mandano ogni terna ai suoi tre figli, in quest'ordine. Il cateto dispari viene per primo in ogni terna.
:::

::: algorithm alg:dio-triples (Le terne primitive con l'albero)
1. dato un limite $M$
2. metti $(3, 4, 5)$ in una pila
3. finché la pila non è vuota
4. | prendi una terna $(a, b, c)$ dalla pila
5. | se $c \leq M$
6. | | aggiungi la terna al risultato
7. | | metti $A(a, b, c)$, $B(a, b, c)$ e $C(a, b, c)$ nella pila
:::

La funzione Go `Triples` segue l'algoritmo e ordina il risultato per $c$. I suoi test la confrontano con il @thm:dio-pythagorean per $c \leq 10^4$:

```go file=examples/T1/dio/dio.go region=triples
// Triples returns every primitive Pythagorean triple (a, b, c) with a odd and
// c <= max. It starts at (3, 4, 5) and applies the three maps of Berggren's
// tree. Each map sends a primitive triple with a odd to another one with a
// larger c, and every such triple other than (3, 4, 5) has exactly one
// parent, so each triple appears once.
func Triples(max int64) []Triple {
    var out []Triple
    stack := []Triple{{3, 4, 5}}
    for len(stack) > 0 {
        t := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if t.C > max {
            continue
        }
        out = append(out, t)
        a, b, c := t.A, t.B, t.C
        stack = append(stack,
            Triple{a - 2*b + 2*c, 2*a - b + 2*c, 2*a - 2*b + 3*c},
            Triple{a + 2*b + 2*c, 2*a + b + 2*c, 2*a + 2*b + 3*c},
            Triple{-a + 2*b + 2*c, -2*a + b + 2*c, -2*a + 2*b + 3*c})
    }
    sort.Slice(out, func(i, j int) bool {
        if out[i].C != out[j].C {
            return out[i].C < out[j].C
        }
        return out[i].A < out[j].A
    })
    return out
}
```

::: check chk:dio-pythagoras
1. Quale coppia $(m, n)$ dà la terna $(20, 21, 29)$?
2. Elenca le terne primitive con $c < 50$.
3. Quale valore di $t$ nella @prop:dio-rational-circle dà il punto $(5/13, 12/13)$?
:::
