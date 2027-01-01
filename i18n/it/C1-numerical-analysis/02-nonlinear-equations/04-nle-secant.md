---
title: Il metodo delle secanti
source: content/C1-numerical-analysis/02-nonlinear-equations/04-nle-secant.md
source_hash: "56abb1ef"
translator: agent
reviewed_by: ""
---

Il metodo di Newton richiede $f'$. Spesso $f'$ non ha una formula, oppure costa più di $f$. La pendenza della retta per gli ultimi due punti prende il suo posto, e il metodo conserva gran parte della velocità.

::: definition def:nle-secant (Metodo delle secanti)
Da due punti iniziali $x_0 \ne x_1$ il **metodo delle secanti** prende
$$ x_{n + 1} = x_n - f(x_n) \frac{x_n - x_{n - 1}}{f(x_n) - f(x_{n - 1})} \qquad (n \ge 1) , $$ {#eq:nle-secant}
lo zero della retta per $(x_{n - 1}, f(x_{n - 1}))$ e $(x_n, f(x_n))$, purché $f(x_n) \ne f(x_{n - 1})$.
:::

::: lean def:nle-secant
:::

```go file=examples/C1/roots/newton.go region=secant
if f1 == f0 {
    break
}
dx := f1 * (xs[n] - xs[n-1]) / (f1 - f0)
xs = append(xs, xs[n]-dx)
if math.Abs(dx) <= tol {
    break
}
f0, f1 = f1, f(xs[n+1])
```

Un caso contrario: la regula falsi prende anch'essa lo zero di una corda, ma attraverso gli estremi di un intervallo di ricerca, non attraverso gli ultimi due punti. Così l'intervallo di ricerca resta, ma si perde velocità, come mostra la @prop:nle-regula-falsi-linear. Il metodo delle secanti non mantiene nessun intervallo di ricerca.

Per $x^3 - 2x - 5$ con $x_0 = 3$ e $x_1 = 2$ l'esempio Go stampa $n$, $x_n$, $e_n$ e $e_{n + 1}/(e_n e_{n - 1})$:

```text
1 2 -9.46e-02 0.4173
2 2.0588235294117645 -3.57e-02 0.5942
3 2.0965586368192448  2.01e-03 0.5707
4 2.0945105535565185 -4.09e-05 0.5625
5 2.0945514353309673 -4.62e-08 0.5631
```

Infine $x_6$ ha errore $1.1 \cdot 10^{-12}$ e $x_7 = p$. I quozienti tendono alla costante $C = f''(p)/(2 f'(p)) = 0.5630$ del metodo di Newton.

## L'ordine del metodo delle secanti

::: theorem thm:nle-secant-order (Il metodo delle secanti ha ordine φ) {lean="none: the proof needs the error formula of linear interpolation at each step and an induction with the Fibonacci numbers, and it is long"}
Sia $f$ di classe $C^2$ su $I = [p - r, p + r]$ con $f(p) = 0$, $\lvert f' \rvert \ge m > 0$ e $\lvert f'' \rvert \le M$ su $I$, e poni $K = M/(2m)$.

1. Se $x_{n - 1} \ne x_n$ appartengono a $I$, allora $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(\eta_n)} e_n e_{n - 1}$ per opportuni $\xi_n, \eta_n \in I$.
2. Se $x_0, x_1 \in I$ e $\delta = K \max(\lvert e_0 \rvert, \lvert e_1 \rvert) < 1$, allora tutti i punti appartengono a $I$ e $K \lvert e_n \rvert \le \delta^{F_n}$, dove $F_0 = F_1 = 1$ e $F_{n + 1} = F_n + F_{n - 1}$.
:::

::: proof
1. Sia $L$ la retta passante per i due punti; la sua pendenza è $f'(\eta_n)$ per il teorema del valor medio, e $L(x_{n + 1}) = 0$. Fissa $x \in I$ diverso da $x_{n - 1}, x_n$, e scegli $c$ in modo che $\varphi(t) = f(t) - L(t) - c (t - x_n)(t - x_{n - 1})$ si annulli in $t = x$. Allora $\varphi$ ha tre zeri, quindi per il teorema di Rolle $\varphi''(\xi) = f''(\xi) - 2c = 0$ per qualche $\xi \in I$. In $x = p$ questo dà $-L(p) = \tfrac12 f''(\xi) e_n e_{n - 1}$, mentre $L(p) = L(p) - L(x_{n + 1}) = -f'(\eta_n) e_{n + 1}$. Se $p$ è uno dei due punti, entrambi i membri si annullano.
2. Poni $d_n = K \lvert e_n \rvert$. La Parte 1 dà $d_{n + 1} \le d_n d_{n - 1}$ purché i punti appartengano a $I$, e allora $\lvert e_{n + 1} \rvert \le d_{n - 1} \lvert e_n \rvert \le \lvert e_n \rvert$, quindi vi appartengono. Per induzione ottieni $d_n \le \delta^{F_n}$.
:::

Poiché $F_n$ cresce come $\phi^{n + 1}/\sqrt{5}$ con il rapporto aureo $\phi = (1 + \sqrt{5})/2 = 1.618$, il numero di cifre esatte previsto dal limite cresce del fattore $\phi$ a ogni passo. Lo stesso risultato si ottiene ponendo $\lvert e_{n + 1} \rvert \approx A \lvert e_n \rvert^q$. Sostituendolo in $\lvert e_{n + 1} \rvert \approx \lvert C \rvert \lvert e_n \rvert \lvert e_{n - 1} \rvert$ e confrontando le potenze di $\lvert e_n \rvert$ ottieni $q = 1 + 1/q$, quindi $q = \phi$ e $A = \lvert C \rvert^{1/\phi}$. Per il nostro esempio $A = 0.7011$. L'@exr:nle-secant-full dimostra che questa è la costante asintotica dell'errore.

## Costo per cifra

Supponi che un valore di $f$ costi 1 e un valore di $f'$ costi $\theta$. Un passo di Newton costa $1 + \theta$ e moltiplica le cifre per 2; un passo della secante costa 1 e le moltiplica per $\phi$. Per unità di costo le cifre crescono dei fattori $2^{1/(1 + \theta)}$ e $\phi$. Il metodo delle secanti vince quando
$$ 1 + \theta > \frac{\log 2}{\log \phi} = 1.4404 , \qquad \text{cioè} \qquad \theta > 0.44 . $$ {#eq:nle-cost}
La @fig:nle-orders conta ogni valore di $f$ o $f'$ come 1, quindi $\theta = 1$.

::: figure fig:nle-orders {fig=c1-nle-orders width=0.9}
Gli errori di sei metodi su $x^3 - 2x - 5$ in funzione del numero di valori di $f$ e $f'$. La bisezione e la regula falsi seguono rette, con tassi $\tfrac12$ e $0.3684$. Le curve dell'Illinois, della secante e di Newton si incurvano verso il basso. Il metodo di Brent (punti) richiede 8 valori.
:::

::: pitfall pit:nle-secant-form
Scrivi il passo come correzione di $x_n$, come nell'@eq:nle-secant. La forma equivalente $(x_{n - 1} f(x_n) - x_n f(x_{n - 1}))/(f(x_n) - f(x_{n - 1}))$ sottrae due prodotti quasi uguali vicino alla radice, perdendo cifre per cancellazione.
:::

::: check chk:nle-secant
1. Esegui un passo della secante per $x^2 - 2$ con $x_0 = 1$ e $x_1 = 2$.
2. Trova il primo $n$ tale che $F_n \ge 100$. Cosa dice questo sul limite del @thm:nle-secant-order?
3. Se $f'$ costa quanto $f$, quale metodo dà più cifre per unità di costo?
:::
