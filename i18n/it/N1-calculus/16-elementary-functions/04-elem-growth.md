---
title: Crescita
source: content/N1-calculus/16-elementary-functions/04-elem-growth.md
source_hash: "9625c78b"
translator: agent
reviewed_by: ""
---

Qual è più grande per $x$ grandi, $e^x$ o $x^{10}$? Per $x = 10$ vince nettamente la potenza: $e^{10} = 22026$, mentre $10^{10}$ è dieci miliardi. Per $x = 20$ vince ancora la potenza, $e^{20}/20^{10} = 4.7 \times 10^{-5}$. Ma alla fine vince la funzione esponenziale, contro ogni potenza. Questa sezione lo dimostra, insieme al fatto corrispondente che $\ln x$ perde contro ogni potenza positiva di $x$.

::: proposition prop:exp-dominates-polynomials (L'esponenziale vince su ogni potenza)
Per ogni intero $n \ge 0$,
$$ \lim_{x \to \infty} \frac{x^n}{e^x} = 0 . $$
:::

::: proof
Per $x > 0$ tutti i termini della serie dell'@eq:elem-exp-series sono positivi, quindi $e^x$ è maggiore di ciascuno di essi. Con il termine di grado $n + 1$,
$$ 0 < \frac{x^n}{e^x} < \frac{x^n (n + 1)!}{x^{n+1}} = \frac{(n + 1)!}{x} , $$
e il membro di destra tende a 0 per $x \to \infty$.
:::

::: lean prop:exp-dominates-polynomials
:::

La dimostrazione è breve, ma la sua stima è grossolana. Per $n = 10$ dà $x^{10}/e^x < 11!/x = 39916800/x$, che è minore di 1 solo per $x > 39916800$. In realtà succede molto prima. La @fig:elem-exp-growth rappresenta entrambe le funzioni su scala logaritmica, dove $e^x$ è una retta. Le curve si intersecano in $x = 1.1183$ e in $x = 35.7715$, e dopo la seconda intersezione $e^x$ resta avanti: $e^{35}/35^{10} = 0.575$ e $e^{40}/40^{10} = 22.4$.

::: figure fig:elem-exp-growth {fig=n1-exp-growth width=0.8}
Le funzioni $e^x$ (colore) e $x^{10}$ (tratteggiata) per $0 < x \le 50$, con scala logaritmica sull'asse verticale, così che $e^x$ sia una retta. La potenza è maggiore tra $x = 1.12$ e $x = 35.77$; da lì in poi è maggiore l'esponenziale, e il divario cresce senza limite.
:::

Un polinomio $p$ di grado $n$ è una somma di multipli di $1, x, \dots, x^n$, quindi la @prop:exp-dominates-polynomials e il @thm:limit-algebra danno anche $p(x)/e^x \to 0$. Il Capitolo 2 ha dimostrato lo stesso fatto per le successioni: $n^k/b^n \to 0$ per $b > 1$ (@prop:seq-power-over-exp).

## Il logaritmo perde contro ogni potenza

::: proposition prop:elem-log-slow (Il logaritmo perde contro ogni potenza)
Per ogni reale $a > 0$,
$$ \lim_{x \to \infty} \frac{\ln x}{x^a} = 0 \qquad\text{e}\qquad \lim_{x \to 0^+} x^a \ln x = 0 . $$
:::

::: proof
Per $x > 1$ poniamo $t = a \ln x$, così $t > 0$, $x^a = e^t$ e $t \to \infty$ per $x \to \infty$. Allora
$$ \frac{\ln x}{x^a} = \frac{t}{a e^t} , $$
che tende a 0 per la @prop:exp-dominates-polynomials con $n = 1$. Per il secondo limite poniamo $x = 1/y$. Allora $x^a \ln x = -(\ln y)/y^a$ e $y \to \infty$ per $x \to 0^+$.
:::

Così $\ln x$ cresce più lentamente di $\sqrt x$, e più lentamente di $x^{0.01}$. Anche questa volta il limite arriva tardi. Per $x = 10^{100}$ si ha $\ln x = 230.3$, mentre $x^{0.01} = 10$. I due si incontrano vicino a $x = 1.3 \times 10^{281}$, dove $\ln x = 647.3$. Il limite $x \ln x \to 0$ per $x \to 0^+$ dà un valore a $x^x = e^{x \ln x}$ in $0^+$: tende a $e^0 = 1$.

## Un limite per l'esponenziale

Il Capitolo 3 ha incontrato $e$ come limite di $(1 + 1/n)^n$, il valore di un'unità di denaro dopo un anno al 100 per cento di interesse pagato $n$ volte l'anno. Al tasso $x$ il conto vale $(1 + x/n)^n$ dopo un anno.

::: proposition prop:elem-exp-limit (L'esponenziale come limite)
Per ogni reale $x$,
$$ \lim_{n \to \infty} \Bigl( 1 + \frac{x}{n} \Bigr)^n = e^x . $$
:::

::: proof
Per $x = 0$ entrambi i membri valgono 1. Sia $x \ne 0$ e $n > |x|$, così che $1 + x/n > 0$. Allora
$$ \Bigl( 1 + \frac{x}{n} \Bigr)^n = \exp\Bigl( n \ln\Bigl(1 + \frac xn\Bigr) \Bigr) , \qquad n \ln\Bigl(1 + \frac xn\Bigr) = x \cdot \frac{\ln(1 + h_n) - \ln 1}{h_n} , $$
con $h_n = x/n \to 0$ e $h_n \ne 0$. Il rapporto tende a $\ln' 1 = 1$ per il @thm:elem-log-derivative, quindi l'esponente tende a $x$. Poiché $\exp$ è continua, il @cor:cont-sequential dà il limite $e^x$.
:::

Per $x = 1$ questa è una nuova dimostrazione della @prop:elem-exp-one, una volta che sappiamo che $\ln$ è derivabile. Per $x = -1$ dice che $(1 - 1/n)^n \to 1/e = 0.367879$. La convergenza è lenta: per $n = 100$ il valore è $0.366032$.

::: check chk:elem-growth
1. Calcola $\lim_{x \to \infty} x^3 e^{-x/2}$. Poni $x = 2t$.
2. Calcola $\lim_{x \to \infty} (\ln x)^2/\sqrt x$.
3. Calcola $\lim_{n \to \infty} (1 + 2/n)^{3n}$.
:::
