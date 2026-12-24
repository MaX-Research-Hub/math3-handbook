---
title: Quozienti e potenze
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/02-logl-quotient-power.md
source_hash: "5aba8922"
translator: agent
reviewed_by: ""
---

Un prodotto diventa una somma. Allo stesso modo un quoziente diventa una differenza e una potenza diventa un prodotto. Anche qui si tratta di una proprietà delle potenze letta al contrario.

## La proprietà del quoziente

::: theorem thm:logl-quotient (La proprietà del quoziente)
Sia $b > 0$ con $b \ne 1$, e siano $x > 0$ e $y > 0$. Allora
$$ \log_b \frac{x}{y} = \log_b x - \log_b y. $$
:::

::: proof
Scriviamo $x = \frac{x}{y} \cdot y$. Entrambi i fattori sono positivi, quindi la proprietà del prodotto (@thm:logl-product) dà $\log_b x = \log_b \frac{x}{y} + \log_b y$. Sottraiamo $\log_b y$ da entrambi i membri.
:::

Una seconda dimostrazione procede come nella @sec:logl-product. Poniamo $m = \log_b x$ e $n = \log_b y$. Allora $\frac{x}{y} = \frac{b^m}{b^n} = b^{m - n}$ per il @thm:rexp-laws, quindi $\log_b \frac{x}{y} = m - n$.

::: example ex:logl-quotient (Un quoziente)
Calcola $\log_2 96 - \log_2 3$ senza calcolatrice.

Per la proprietà del quoziente, $\log_2 96 - \log_2 3 = \log_2 \frac{96}{3} = \log_2 32 = 5$. Né $\log_2 96$ né $\log_2 3$ è un numero intero, ma la loro differenza sì.
:::

## La proprietà della potenza

La terza proprietà porta un esponente davanti al logaritmo.

::: theorem thm:logl-power (La proprietà della potenza)
Sia $b > 0$ con $b \ne 1$, sia $x > 0$ e sia $r$ un numero reale. Allora
$$ \log_b \left(x^r\right) = r \log_b x. $$
:::

::: proof
Poniamo $m = \log_b x$, quindi $b^m = x$. Per la proprietà della potenza di potenza con esponenti reali (@thm:rexp-laws),
$$ x^r = \left(b^m\right)^r = b^{rm}. $$
Quindi $rm$ è l'esponente che dà $x^r$ dalla base $b$, e $\log_b \left(x^r\right) = rm = r \log_b x$.
:::

Per un numero intero $r = k$, la proprietà della potenza è la proprietà del prodotto con $k$ fattori uguali: $\log_b x^k = \log_b x + \dots + \log_b x = k \log_b x$. Ma il teorema vale per ogni $r$ reale. Per $r = \frac12$ dà il logaritmo di una radice quadrata, e per $r = -1$ dà di nuovo la @prop:logl-reciprocal.

::: example ex:logl-root (Radici e potenze)
Calcola $\log_3 \sqrt{27}$ e $\log 0.001^5$.

Poiché $\sqrt{27} = 27^{1/2}$, $\log_3 \sqrt{27} = \frac12 \log_3 27 = \frac{3}{2}$. Inoltre, $\log 0.001^5 = 5 \log 0.001 = 5 \cdot (-3) = -15$.
:::

La @fig:logl-power mostra la proprietà della potenza per $r = 2$. Il grafico di $y = \log_2 (x^2)$ per $x > 0$ è il grafico di $y = \log_2 x$ dilatato verticalmente del fattore 2.

::: figure fig:logl-power {fig=s18-logl-power width=0.75}
La proprietà della potenza su un grafico. La curva $y = \log_2 (x^2)$ e la curva $y = 2 \log_2 x$ sono un'unica curva per $x > 0$: a ogni $x$ l'altezza di $\log_2 x$ è raddoppiata. La curva tratteggiata è $y = \log_2 x$. Per $x = 4$ le altezze sono 2 e 4.
:::

## Le tre proprietà insieme

Le **proprietà dei logaritmi** sono le tre proprietà di questo capitolo. La tabella le affianca alle proprietà delle potenze da cui derivano. Nella tabella $b > 0$ con $b \ne 1$, i numeri $x$ e $y$ sono positivi e $r$ è reale.

| proprietà dei logaritmi | proprietà delle potenze corrispondente |
|---|---|
| $\log_b (xy) = \log_b x + \log_b y$ | $b^m b^n = b^{m+n}$ |
| $\log_b \frac{x}{y} = \log_b x - \log_b y$ | $\frac{b^m}{b^n} = b^{m-n}$ |
| $\log_b \left(x^r\right) = r \log_b x$ | $\left(b^m\right)^r = b^{mr}$ |

Con le tre proprietà possiamo trasformare il logaritmo di un'espressione lunga in una somma di termini semplici. Questo si chiama *sviluppare* un logaritmo.

::: example ex:logl-expand (Sviluppo di un logaritmo)
Sviluppa $\log_2 \dfrac{8x^3}{\sqrt{y}}$ per $x > 0$ e $y > 0$.

Prima il quoziente, poi il prodotto, poi le potenze:
$$ \log_2 \frac{8x^3}{\sqrt{y}} = \log_2 \left(8x^3\right) - \log_2 y^{1/2} = \log_2 8 + \log_2 x^3 - \frac12 \log_2 y = 3 + 3\log_2 x - \frac12 \log_2 y. $$
:::

Nell'altro verso, combiniamo una somma di logaritmi in un solo logaritmo. Le proprietà sono equazioni, quindi possiamo leggerle da destra a sinistra. Prima portiamo ogni numero davanti a un logaritmo nell'esponente con la proprietà della potenza. Poi combiniamo con le proprietà del prodotto e del quoziente.

::: example ex:logl-combine (Combinazione di logaritmi)
Scrivi $2\log 5 + \log 12 - \log 3$ come un solo logaritmo e calcolalo.

Per la proprietà della potenza, $2 \log 5 = \log 25$. Allora
$$ \log 25 + \log 12 - \log 3 = \log \frac{25 \cdot 12}{3} = \log 100 = 2. $$
:::

## Potenze grandi

La proprietà della potenza risponde a domande su numeri troppo grandi per una calcolatrice.

::: example ex:logl-digits (Quante cifre?)
Quante cifre ha $2^{100}$? Con quale cifra inizia?

Per la proprietà della potenza, $\log 2^{100} = 100 \log 2 \approx 30.103$. Quindi $2^{100} = 10^{30.103} = 10^{0.103} \cdot 10^{30}$. Poiché $10^{0.103} \approx 1.27$, il numero è circa $1.27 \cdot 10^{30}$. Ha 31 cifre e la sua prima cifra è 1.
:::

Nel Capitolo 1 la scacchiera conteneva $2^{64} - 1$ chicchi di riso. Lo stesso metodo dà $\log 2^{64} = 64 \log 2 \approx 19.27$, quindi $2^{64} \approx 1.8 \cdot 10^{19}$, un numero con 20 cifre.

In generale, un numero intero $N \ge 1$ ha $k$ cifre quando $10^{k-1} \le N < 10^k$, cioè quando $k - 1 \le \log N < k$. Il numero di cifre è la parte intera di $\log N$ più 1. Per le potenze $N = 2^n$ questa parte intera segue la retta $y = n \log 2$, come mostra la @fig:logl-digits.

::: figure fig:logl-digits {fig=s18-logl-digits width=0.75}
Il numero di cifre di $2^n$ per $n = 1, \dots, 40$ (punti). I punti salgono come una scala, un gradino ogni 3 o 4 valori di $n$, e si trovano tra le rette $y = n \log 2$ e $y = n \log 2 + 1$.
:::

::: check chk:logl-quotient-power
1. Calcola $\log_6 72 - \log_6 2$.
2. Calcola $\log_2 \sqrt[3]{16}$ e $\log 10^{-4.5}$.
3. Sviluppa $\ln \dfrac{x^2 y}{e^3}$ per $x > 0$ e $y > 0$.
4. Scrivi $3 \log_2 6 - \log_2 27$ come un solo logaritmo e calcolalo.
5. Quante cifre ha $3^{50}$? Usa $\log 3 \approx 0.4771$.
:::
