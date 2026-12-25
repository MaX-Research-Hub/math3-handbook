---
title: Il teorema dei valori intermedi
source: content/N1-calculus/06-intervals/01-int-ivt.md
source_hash: "b3839a40"
translator: agent
reviewed_by: ""
---

Prendiamo $f(x) = x^3 - x - 1$ su $[1, 2]$. Allora $f(1) = -1$ e $f(2) = 5$. Il punto medio dà $f(1.5) = 0.875 > 0$, quindi il segno cambia su $[1, 1.5]$. Il punto medio successivo dà $f(1.25) = -0.296875 < 0$, quindi il segno cambia su $[1.25, 1.5]$. Ogni passo dimezza l'intervallo e conserva un cambio di segno. Gli intervalli si restringono a un punto $c$, e la domanda è se $f(c) = 0$.

Sui numeri razionali la risposta può essere no. Il polinomio $g(x) = x^2 - 2$ è continuo su $\mathbb{Q}$, con $g(1) = -1 < 0 < 2 = g(2)$, e la bisezione applicata a $g$ dà gli intervalli della tabella del Capitolo 1. Si restringono a $\sqrt 2$, che non sta in $\mathbb{Q}$, e nessun $x$ razionale ha $g(x) = 0$. Quindi il teorema qui sotto richiede la completezza di $\mathbb{R}$, attraverso la proprietà degli intervalli incapsulati.

::: theorem thm:intermediate-value (Teorema dei valori intermedi)
Sia $f$ continua su $[a, b]$ e sia $y$ un numero compreso tra $f(a)$ e $f(b)$. Allora esiste un $c \in [a, b]$ tale che $f(c) = y$.
:::

::: proof
Se $y = f(a)$ oppure $y = f(b)$, prendiamo $c = a$ oppure $c = b$. Altrimenti $y$ sta strettamente tra $f(a)$ e $f(b)$. La funzione $g(x) = f(x) - y$ è continua per il @thm:continuity-algebra, e uno zero di $g$ è un punto con $f(c) = y$. Se $g(a) > 0$, sostituiamo $g$ con $-g$. Possiamo quindi supporre che $g(a) < 0 < g(b)$.

Poniamo $a_0 = a$ e $b_0 = b$. Dato $[a_k, b_k]$ con $g(a_k) < 0 \le g(b_k)$, poniamo $m = (a_k + b_k)/2$. Se $g(m) < 0$, poniamo $[a_{k+1}, b_{k+1}] = [m, b_k]$; altrimenti poniamo $[a_{k+1}, b_{k+1}] = [a_k, m]$. In entrambi i casi $g(a_{k+1}) < 0 \le g(b_{k+1})$, il nuovo intervallo è contenuto nel precedente e $b_k - a_k = (b - a)/2^k$.

Gli intervalli sono incapsulati e, poiché $2^k > k$, le loro lunghezze diventano minori di ogni $\varepsilon > 0$ per il @cor:reals-one-over-n. Per la @prop:reals-nested-intervals hanno esattamente un punto comune $c$, e $c \in [a, b]$.

Supponiamo che sia $g(c) < 0$. Per la @prop:cont-sign esiste un $\delta > 0$ tale che $g(x) < 0$ per ogni $x \in [a, b]$ con $|x - c| < \delta$. Prendiamo $k$ con $(b - a)/2^k < \delta$. Poiché $c \in [a_k, b_k]$, si ha $|b_k - c| < \delta$, quindi $g(b_k) < 0$, il che è falso. Supponiamo che sia $g(c) > 0$. Lo stesso ragionamento con $a_k$ dà $g(a_k) > 0$, il che è falso. Quindi $g(c) = 0$.
:::

::: lean thm:intermediate-value
:::

La dimostrazione è una costruzione: a ogni passo si calcola un valore di $g$ e si tiene la metà con il cambio di segno. La @fig:int-bisection mostra i passi per $x^3 - x - 1$, e la tabella li elenca, con $m_k$ il punto medio di $[a_k, b_k]$.

::: figure fig:int-bisection {fig=n1-ivt-bisection width=1}
Bisezione per $f(x) = x^3 - x - 1$ su $[1, 2]$. (a) Il grafico vicino alla radice, con i primi tre punti medi $1.5$, $1.25$ e $1.375$ e il segno di $f$ in ciascuno di essi. (b) Gli intervalli $[a_k, b_k]$ da $k = 0$ a 6. Ciascuno è una metà dell'intervallo che gli sta sopra, e la linea tratteggiata in corrispondenza della radice $1.3247\dots$ li attraversa tutti.
:::

| $k$ | $a_k$ | $b_k$ | $m_k$ | $f(m_k)$ |
| --- | --- | --- | --- | --- |
| 0 | $1$ | $2$ | $1.5$ | $0.875$ |
| 1 | $1$ | $1.5$ | $1.25$ | $-0.296875$ |
| 2 | $1.25$ | $1.5$ | $1.375$ | $0.224609\dots$ |
| 3 | $1.25$ | $1.375$ | $1.3125$ | $-0.051513\dots$ |
| 4 | $1.3125$ | $1.375$ | $1.34375$ | $0.082611\dots$ |
| 5 | $1.3125$ | $1.34375$ | $1.328125$ | $0.014575\dots$ |

Dopo 6 passi la radice sta in $[1.3125, 1.328125]$, un intervallo di lunghezza $1/64$. Il suo punto medio $1.3203125$ dista dalla radice meno di $1/128 < 0.008$. Il procedimento è generale: è il **metodo di bisezione**, e lo scriviamo come algoritmo per un computer.

::: algorithm alg:bisection (Bisezione)
1. dato $f$ continua su $[a, b]$ con $f(a) < 0 < f(b)$, e una tolleranza $\tau > 0$
2. finché $b - a > \tau$
3. | poni $m = (a + b)/2$
4. | se $f(m) < 0$ poni $a = m$, altrimenti poni $b = m$
5. restituisci $[a, b]$ e il suo punto medio
:::

Il ciclo mantiene la regola $f(a) < 0 \le f(b)$, quindi per la dimostrazione del @thm:intermediate-value l'intervallo finale contiene uno zero $c$ di $f$. Il punto medio $\tilde c$ dell'intervallo finale soddisfa allora $|\tilde c - c| \le \tau/2$. Dopo $n$ passi la lunghezza è $(b - a)/2^n$, quindi il ciclo si ferma al più piccolo $n$ tale che
$$ \frac{b - a}{2^n} \le \tau , \qquad\text{cioè}\qquad n \ge \log_2 \frac{b - a}{\tau} . $$ {#eq:int-bisection-steps}
Per $[1, 2]$ e $\tau = 10^{-6}$ ciò dà $n = 20$, poiché $2^{20} = 1048576$. Ogni passo costa il calcolo di un valore di $f$ e fa guadagnare una cifra binaria della radice, quindi servono circa 3.3 passi per una cifra decimale. Se $f(a) > 0 > f(b)$, esegui l'algoritmo su $-f$.

Il programma Go qui sotto è il ciclo dell'@alg:bisection in `float64`. Ha una regola di arresto in più: quando il punto medio non è più strettamente compreso tra $a$ e $b$, i due estremi sono numeri `float64` contigui e nessun'altra bisezione è possibile.

```go file=examples/N1/bisection/bisect_float.go region=findroot
lo, hi = a, b
for hi-lo > tol {
    m := lo + (hi-lo)/2
    if m <= lo || m >= hi {
        break // lo and hi are neighbours in float64
    }
    fm := f(m)
    steps++
    if fm == 0 {
        return m, m, steps, nil
    }
    if (fm < 0) == (fa < 0) {
        lo = m // f(m) has the sign of f(a): keep the right half
    } else {
        hi = m // f(m) has the sign of f(b): keep the left half
    }
}
return lo, hi, steps, nil
```

Con $f(x) = x^3 - x - 1$ su $[1, 2]$ e `tol` $= 10^{-6}$, il programma si ferma dopo 20 passi, come prevede l'@eq:int-bisection-steps, con un intervallo attorno a $1.3247180$. Con $x^2 - 2$ e una tolleranza minore della distanza tra due numeri `float64` consecutivi, si ferma dopo 52 passi su due numeri contigui, e uno di essi è il valore `float64` di $\sqrt 2$. Un'avvertenza: vicino alla radice il valore calcolato di $f(m)$ contiene errori di arrotondamento, e il suo segno può essere sbagliato quando $|f(m)|$ è minore di tali errori. La stima d'errore vale allora per una radice della funzione calcolata, che sta vicino alla radice di $f$. Il Capitolo 13 precisa questo punto.

Il teorema ha una forma senza estremi. Un insieme $S \subseteq \mathbb{R}$ si dice convesso quando $x < z < y$ con $x, y \in S$ implica sempre $z \in S$. Ogni intervallo della @def:reals-interval è convesso, comprese le semirette, $\mathbb{R}$ e gli insiemi di un solo punto $[a, a]$. Viceversa, un insieme convesso non vuoto $S$ è un intervallo. Sia $s$ il suo estremo inferiore, o $-\infty$ se $S$ non è limitato inferiormente, e $t$ il suo estremo superiore, o $\infty$. Ogni $z$ con $s < z < t$ sta tra due punti di $S$ per la @prop:reals-sup-approx, quindi $z \in S$, e $S$ è l'intervallo con estremi $s$ e $t$.

::: corollary cor:int-image-interval (Immagini continue di intervalli)
Sia $f$ continua su un intervallo $I$. Allora l'immagine $f(I) = \{f(x) : x \in I\}$ è un intervallo.
:::

::: proof
Sia $u < w < v$ con $u = f(x)$ e $v = f(y)$ per certi $x, y \in I$. L'intervallo chiuso tra $x$ e $y$ sta in $I$, e il @thm:intermediate-value su di esso dà un punto $z$ con $f(z) = w$. Quindi $f(I)$ è convesso, e un insieme convesso non vuoto è un intervallo.
:::

L'immagine può essere un intervallo di tipo diverso da $I$. Per $x^2$ su $(-1, 1)$ è $[0, 1)$, e l'@exr:int-images trova altri casi. Entrambe le ipotesi del teorema sono necessarie. Continuità: la funzione $H$ con $H(x) = -1$ per $x < 0$ e $H(x) = 1$ per $x \ge 0$ ha $H(-1) < 0 < H(1)$ e nessuno zero. Un intervallo: la funzione $1/x$ su $[-1, 0) \cup (0, 1]$ è continua in ogni punto del suo dominio, con $1/x = -1$ in $-1$ e $1$ in $1$, e non vale mai 0. L'esempio di $x^2 - 2$ su $\mathbb{Q}$ mostra che il dominio deve essere un intervallo di numeri reali.

::: example ex:int-roots (Localizzare le radici)
1. L'equazione $x^5 - 3x + 1 = 0$. I valori di $p(x) = x^5 - 3x + 1$ in $-2, -1, 0, 1, 2$ sono $-25, 3, 1, -1, 27$. Il segno cambia su $[-2, -1]$, su $[0, 1]$ e su $[1, 2]$, quindi $p$ ha almeno tre radici reali.
2. L'equazione $x = 1/(1 + x^2)$ su $[0, 1]$. Poni $g(x) = x - 1/(1 + x^2)$. Allora $g(0) = -1$ e $g(1) = 1/2$, quindi una radice sta in $(0, 1)$. Con $g(0.5) = -0.3$ e $g(0.75) = 0.11$ sta in $(0.5, 0.75)$.
3. Con $\cos$ dal Capitolo 16: la funzione $\cos x - x$ vale $1$ in $0$ e $\cos 1 - 1 < 0$ in $1$, quindi $\cos x = x$ ha una radice in $(0, 1)$.
:::

::: pitfall pit:int-same-sign
Attenzione: il teorema non dice nulla quando $f(a)$ e $f(b)$ hanno lo stesso segno. La funzione $x^2 - \tfrac14$ è positiva in $-1$ e in $1$, ma ha le due radici $\pm\tfrac12$ in mezzo. La bisezione iniziata su $[-1, 1]$ non ha nessun cambio di segno da mantenere, quindi non può partire. Calcola prima $f$ in più punti.
:::

::: check chk:int-ivt
1. Dimostra che $x^3 + 2x = 5$ ha una radice in $[1, 2]$, e dai i primi due intervalli di bisezione.
2. Quanti passi di bisezione su $[0, 4]$ servono per un intervallo di lunghezza al massimo $10^{-3}$?
3. La funzione $f(x) = 1/x$ su $[-1, 1] \setminus \{0\}$ contraddice il teorema? Spiega.
:::
