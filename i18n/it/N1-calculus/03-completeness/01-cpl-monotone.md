---
title: Successioni monotone
source: content/N1-calculus/03-completeness/01-cpl-monotone.md
source_hash: "2bfd2f05"
translator: agent
reviewed_by: ""
---

Una successione che si muove solo in una direzione non può oscillare. Se resta anche sotto un tetto, può solo avvicinarsi al più basso di tutti i tetti, cioè al suo estremo superiore. Questa sezione trasforma quest'immagine in un teorema.

::: definition def:monotone-sequence (Successione monotona)
Una successione $(a_n)$ è **crescente** se $a_n \le a_{n+1}$ per ogni $n$, e **decrescente** se $a_n \ge a_{n+1}$ per ogni $n$. È **monotona** se è crescente o decrescente. Con disuguaglianze strette si dice strettamente crescente e strettamente decrescente.
:::

Alcuni testi usano «non decrescente» dove noi diciamo crescente. Una successione costante è sia crescente sia decrescente. La successione $1/n$ è strettamente decrescente, $2n/(n + 1)$ è strettamente crescente e $(-1)^n$ non è monotona.

## Il teorema di convergenza monotona

::: theorem thm:monotone-convergence (Teorema di convergenza monotona)
1. Una successione crescente limitata superiormente converge, e il suo limite è $\sup \{ a_n : n \ge 1 \}$.
2. Una successione decrescente limitata inferiormente converge, e il suo limite è $\inf \{ a_n : n \ge 1 \}$.
:::

::: proof
1. L'insieme $A = \{ a_n : n \ge 1 \}$ è non vuoto e limitato superiormente, quindi ha un estremo superiore $s$ per l'assioma di completezza (@def:reals-complete-field). Sia $\varepsilon > 0$. Il numero $s - \varepsilon$ non è un maggiorante di $A$, quindi qualche termine soddisfa $a_N > s - \varepsilon$. Per $n \ge N$ la successione cresce, e $s$ è un maggiorante, quindi
$$ s - \varepsilon < a_N \le a_n \le s . $$
Così $\lvert a_n - s \rvert < \varepsilon$ per ogni $n \ge N$, e $a_n \to s$.
2. La successione $(-a_n)$ è crescente e limitata superiormente da $-\inf A$. Per la parte 1 tende a $\sup(-A) = -\inf A$, quindi $a_n \to \inf A$ per il @thm:limit-algebra.
:::

::: lean thm:monotone-convergence
:::

La dimostrazione è la @fig:cpl-monotone-bounded a parole. L'indice $N$ viene dalla proprietà di approssimazione dell'estremo superiore (@prop:reals-sup-approx), e la monotonia estende la stima da $a_N$ a tutti i termini successivi.

Il teorema non vale in $\mathbb{Q}$. I troncamenti decimali $1, 1.4, 1.41, 1.414, \dots$ di $\sqrt{2}$ sono razionali, crescono e restano sotto 2, ma nessun numero razionale è il loro limite. Quindi il teorema è una forma di completezza. L'@exr:cpl-mct-implies-complete mostra che è equivalente all'assioma di completezza, se si assume la proprietà archimedea.

::: corollary cor:cpl-monotone-infinity (Successioni monotone non limitate)
Una successione crescente non limitata superiormente tende a $\infty$. Quindi una successione monotona converge esattamente quando è limitata.
:::

::: proof
Sia dato $M$. Poiché $M$ non è un maggiorante, qualche $a_N > M$, e allora $a_n \ge a_N > M$ per ogni $n \ge N$. La seconda affermazione segue dalla @prop:convergent-bounded e dall'enunciato simmetrico per le successioni decrescenti.
:::

## Successioni definite per ricorsione

La convergenza monotona è il metodo standard per una ricorsione $a_{n+1} = f(a_n)$. Il piano prevede tre passi: dimostrare per induzione che la successione è limitata, dimostrare la monotonia per induzione e trovare il limite dall'equazione $L = f(L)$.

::: example ex:cpl-sqrt-recursion (Radici quadrate una dentro l'altra)
Sia $a_1 = 1$ e $a_{n+1} = \sqrt{2 + a_n}$. I termini sono $1, 1.7321, 1.9319, 1.9829, 1.9957, \dots$.

1. Limitatezza. Se $0 < a_n < 2$, allora $2 < 2 + a_n < 4$ e quindi $0 < a_{n+1} < 2$. Per induzione $0 < a_n < 2$ per ogni $n$.
2. Monotonia. $a_{n+1}^2 - a_n^2 = 2 + a_n - a_n^2 = (2 - a_n)(1 + a_n) > 0$, quindi $a_{n+1} > a_n$.
3. Limite. Per il @thm:monotone-convergence la successione ha un limite $L$, con $1 \le L \le 2$ per la @prop:limit-preserves-le. La successione traslata $(a_{n+1})$ ha lo stesso limite, quindi l'algebra dei limiti applicata a $a_{n+1}^2 = 2 + a_n$ dà $L^2 = 2 + L$. Le soluzioni di questa equazione sono $2$ e $-1$, quindi $L = 2$.
:::

::: pitfall pit:cpl-limit-first (Prima dimostra che il limite esiste)
L'equazione $L = f(L)$ dice solo quale deve essere il limite, se esiste. Per $a_1 = 1$ e $a_{n+1} = 2 a_n$ l'equazione $L = 2L$ dà $L = 0$, ma $a_n = 2^{n-1} \to \infty$. Il passo 3 vale solo dopo i passi 1 e 2.
:::

## L'iterazione di Erone

Erone di Alessandria, nel I secolo, calcolava radici quadrate con la seguente regola [@heath1921]. Per trovare $\sqrt{c}$, parti da una stima $x > 0$. Se $x$ è troppo grande, allora $c/x$ è troppo piccolo, e viceversa, poiché il loro prodotto è $c$. Prendi quindi la loro media come nuova stima:
$$ x_{n+1} = \frac{1}{2} \Bigl( x_n + \frac{c}{x_n} \Bigr) . $$ {#eq:cpl-heron}
Ogni stima è il lato di un rettangolo di area $c$, e il rettangolo successivo è più vicino a un quadrato. La @fig:cpl-heron-iteration mostra le due immagini per $c = 2$ e $x_1 = 2$.

::: figure fig:cpl-heron-iteration {fig=n1-heron-iteration width=1}
L'iterazione di Erone per $\sqrt{2}$ a partire da $x_1 = 2$. (a) I termini $x_n$ (punti pieni) scendono verso $\sqrt{2}$ e i numeri $2/x_n$ (punti vuoti) salgono verso di esso; da $n = 3$ in poi i due punti si sovrappongono a questa scala. (b) I rettangoli di area 2 con lati $x_n$ e $2/x_n$: $2 \times 1$, poi $\tfrac32 \times \tfrac43$, poi $\tfrac{17}{12} \times \tfrac{24}{17}$, che è vicino a un quadrato.
:::

::: proposition prop:cpl-heron (L'iterazione di Erone converge)
Sia $c > 0$, $x_1 > 0$, e sia $x_{n+1}$ definito dall'@eq:cpl-heron. Allora $x_n \ge \sqrt{c}$ per $n \ge 2$, la successione decresce da $n = 2$ in poi, e $x_n \to \sqrt{c}$. Inoltre
$$ x_{n+1} - \sqrt{c} = \frac{(x_n - \sqrt{c})^2}{2 x_n} . $$ {#eq:cpl-heron-error}
:::

::: proof
Tutti i termini sono positivi, per induzione. Sviluppiamo il quadrato:
$$ x_{n+1}^2 - c = \frac{1}{4} \Bigl( x_n^2 + 2c + \frac{c^2}{x_n^2} \Bigr) - c = \frac{1}{4} \Bigl( x_n - \frac{c}{x_n} \Bigr)^2 \ge 0 . $$
Quindi $x_n^2 \ge c$ per $n \ge 2$. Allora $c/x_n \le x_n$, e la media $x_{n+1}$ dei due numeri è al massimo $x_n$. Da $n = 2$ in poi la successione decresce ed è limitata inferiormente da 0, quindi ha un limite $L$ per il @thm:monotone-convergence. Da $x_n^2 \ge c$ si ha $L^2 \ge c$, quindi $L > 0$. L'algebra dei limiti applicata a $2 x_n x_{n+1} = x_n^2 + c$ dà $2L^2 = L^2 + c$, quindi $L^2 = c$ e $L = \sqrt{c}$. Per dimostrare l'@eq:cpl-heron-error, scriviamo $2 x_n (x_{n+1} - \sqrt{c}) = x_n^2 + c - 2 x_n \sqrt{c} = (x_n - \sqrt{c})^2$.
:::

Per l'@eq:cpl-heron-error l'errore viene elevato al quadrato a ogni passo, a meno del fattore $1/(2x_n) \approx 0.35$. In pratica il numero di cifre esatte raddoppia a ogni passo. Per $c = 2$ e $x_1 = 2$:

| $n$ | $x_n$ | $x_n$ in decimali | $x_n^2 - 2$ |
| --- | --- | --- | --- |
| 1 | $2$ | $2$ | $2$ |
| 2 | $3/2$ | $1.5$ | $1/4$ |
| 3 | $17/12$ | $1.41667$ | $1/144$ |
| 4 | $577/408$ | $1.4142157$ | $1/166464$ |
| 5 | $665857/470832$ | $1.41421356237469$ | circa $4.5 \times 10^{-12}$ |

Ogni $x_n = p/q$ da $n = 2$ in poi soddisfa $p^2 - 2q^2 = 1$, quindi $x_n^2 - 2 = 1/q^2$. Ogni termine è razionale, ma il limite no. È di nuovo il buco del Capitolo 1: l'iterazione vive in $\mathbb{Q}$, e solo la completezza di $\mathbb{R}$ le dà un limite.

::: algorithm alg:cpl-heron (Iterazione di Erone)
1. dati $c > 0$, un valore iniziale $x > 0$ e un numero $n$ di passi
2. ripeti $n$ volte
3. | poni $x = (x + c/x)/2$
4. restituisci $x$
:::

La funzione Go seguente esegue l'@alg:cpl-heron su razionali esatti con `math/big` e conserva tutti i termini. Per $c = 2$ e $x_1 = 2$ restituisce le frazioni della tabella, e i test verificano $x_n^2 - 2 = 1/q^2$ per ciascuna di esse. Le frazioni crescono rapidamente: il denominatore di $x_n$ ha circa il doppio delle cifre di quello di $x_{n-1}$, quindi l'aritmetica esatta va bene per pochi passi, poi si passa ai numeri in virgola mobile.

```go file=examples/N1/heron/heron.go region=heron
x := new(big.Rat).Set(x1)
out := []*big.Rat{x}
for k := 0; k < n; k++ {
    q := new(big.Rat).Quo(c, x) // c/x lies on the other side of the root
    next := new(big.Rat).Add(x, q)
    next.Quo(next, two) // the mean of x and c/x
    out = append(out, next)
    x = next
}
return out
```

::: check chk:cpl-monotone
1. La successione $a_n = n/(n^2 + 1)$ è monotona? Dimostra la tua risposta.
2. Calcola i primi tre termini dell'iterazione di Erone per $c = 3$ a partire da $x_1 = 2$.
3. Sia $a_1 = 3$ e $a_{n+1} = (a_n + 4)/2$. Dimostra che $(a_n)$ converge e trova il suo limite.
:::
