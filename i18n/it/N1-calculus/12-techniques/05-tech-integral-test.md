---
title: Il criterio dell'integrale e le somme armoniche
source: content/N1-calculus/12-techniques/05-tech-integral-test.md
source_hash: "c1ca6ebd"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha confrontato la serie armonica con l'area sotto $1/x$ (@fig:ser-harmonic-integral). Per una funzione decrescente il confronto funziona in generale. La @fig:tech-integral-test mostra l'idea: rettangoli di larghezza 1 stanno sopra e sotto il grafico.

::: figure fig:tech-integral-test {fig=n1-integral-test width=1}
La funzione decrescente $f(x) = 1/x^{1.5}$ su $[1, 7]$. (a) I rettangoli con altezze $f(1), \dots, f(6)$ su $[k, k + 1]$ stanno sopra il grafico, quindi $\int_1^7 f \le f(1) + \dots + f(6)$. (b) I rettangoli con altezze $f(2), \dots, f(7)$ su $[k - 1, k]$ stanno sotto il grafico, quindi $f(2) + \dots + f(7) \le \int_1^7 f$.
:::

::: theorem thm:integral-test (Criterio dell'integrale)
Sia $f : [1, \infty) \to \mathbb{R}$ decrescente, con $f(x) \ge 0$ per ogni $x$. Allora per ogni $n \ge 1$,
$$ \int_1^{n+1} f \le \sum_{k=1}^{n} f(k) \le f(1) + \int_1^n f . $$ {#eq:tech-integral-test}
La serie $\sum_{k=1}^\infty f(k)$ converge se e solo se l'integrale improprio $\int_1^\infty f$ converge. Inoltre i numeri
$$ d_n = \sum_{k=1}^{n} f(k) - \int_1^n f $$
decrescono e convergono a un limite in $[0, f(1)]$.
:::

::: proof
La funzione $f$ è monotona, quindi è integrabile su ogni $[1, b]$ (@thm:monotone-integrable). Per $x \in [k, k + 1]$ si ha $f(k + 1) \le f(x) \le f(k)$, quindi la proprietà del confronto del @thm:integral-properties dà
$$ f(k + 1) \le \int_k^{k+1} f \le f(k) . $$ {#eq:tech-strip}
Sommando la disuguaglianza di destra per $k = 1, \dots, n$ si ottiene $\int_1^{n+1} f \le \sum_{k=1}^n f(k)$. Sommando la disuguaglianza di sinistra per $k = 1, \dots, n - 1$ si ottiene $\sum_{k=2}^n f(k) \le \int_1^n f$. Questa è l'@eq:tech-integral-test.

Se $\int_1^\infty f$ converge, le somme parziali sono al massimo $f(1) + \int_1^\infty f$, poiché $\int_1^n f \le \int_1^\infty f$ come nella dimostrazione della @prop:improper-comparison. Una serie a termini non negativi con somme parziali limitate converge (@prop:ser-nonneg-bounded). Se la serie converge con somma $s$, allora $\int_1^{n+1} f \le s$ per ogni $n$. Per ogni $b \ge 1$ prendi $n \ge b$; allora $\int_1^b f \le \int_1^{n+1} f \le s$. Quindi gli integrali sono limitati e $\int_1^\infty f$ converge per l'osservazione che segue la @prop:improper-comparison.

Per l'ultima affermazione, $d_n - d_{n+1} = \int_n^{n+1} f - f(n + 1) \ge 0$ per l'@eq:tech-strip, quindi $(d_n)$ decresce e $d_1 = f(1)$. Inoltre
$$ d_n = f(n) + \sum_{k=1}^{n-1} \Big( f(k) - \int_k^{k+1} f \Big) \ge f(n) \ge 0 . $$
Una successione decrescente limitata inferiormente converge (@thm:monotone-convergence) e il suo limite appartiene a $[0, f(1)]$.
:::

::: lean thm:integral-test
:::

Il teorema vale con la stessa dimostrazione per $f$ su $[m, \infty)$ e la serie $\sum_{k \ge m} f(k)$, per ogni intero $m$.

::: example ex:tech-p-series-real (Serie di potenze e di logaritmi)
1. Per un reale $p > 0$, la funzione $x^{-p}$ decresce su $[1, \infty)$. Per l'@ex:tech-power-integrals e il teorema, $\sum_{k=1}^\infty k^{-p}$ converge esattamente quando $p > 1$. Per $p \le 0$ i termini non tendono a 0. Così la @prop:p-series vale per ogni numero reale $p$.
2. La funzione $f(x) = \frac{1}{x \ln x}$ decresce su $[2, \infty)$. La sostituzione $u = \ln x$ dà $\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2$, che tende a $\infty$. Quindi $\sum_{k \ge 2} \frac{1}{k \ln k}$ diverge, benché per $k \ge 3$ i suoi termini siano quelli della serie armonica divisi per il fattore crescente $\ln k$.
3. Per $f(x) = \frac{1}{x (\ln x)^2}$ la stessa sostituzione dà $\int_2^b f = \frac{1}{\ln 2} - \frac{1}{\ln b} \to \frac{1}{\ln 2}$. Quindi $\sum_{k \ge 2} \frac{1}{k (\ln k)^2}$ converge.
:::

Le disuguaglianze danno anche una stima della coda di una serie convergente. Se $\int_1^\infty f$ converge, sommando l'@eq:tech-strip per $k \ge n + 1$ e per $k \ge n$ si ottiene
$$ \int_{n+1}^\infty f \le \sum_{k=n+1}^\infty f(k) \le \int_n^\infty f . $$ {#eq:tech-tail-bounds}
Per $f(x) = 1/x^2$ questo dice che la coda dopo $n$ termini sta tra $\frac{1}{n + 1}$ e $\frac1n$. Con $n = 10$, la somma parziale $\sum_{k=1}^{10} 1/k^2 \approx 1.54977$ dà
$$ 1.64067 < \sum_{k=1}^\infty \frac{1}{k^2} < 1.64977 . $$
La somma è $\pi^2/6 \approx 1.64493$, come trovò Eulero negli anni Trenta del Settecento e come dimostra un volume successivo.

## Le somme armoniche e la costante di Eulero

Sia $H_n = 1 + \frac12 + \dots + \frac1n$ la $n$-esima somma armonica. La funzione $1/x$ decresce su $[1, \infty)$ e $\int_1^n dx/x = \ln n$. Il @thm:integral-test dà immediatamente il risultato seguente.

::: corollary cor:euler-constant (Costante di Eulero)
Per ogni $n \ge 1$, $\ln(n + 1) \le H_n \le 1 + \ln n$. I numeri $H_n - \ln n$ decrescono e convergono a un limite $\gamma \in [0, 1]$.
:::

Il limite $\gamma$ è la **costante di Eulero**. Il suo valore è $\gamma = 0.5772156649\dots$. Quindi $H_n = \ln n + \gamma + \varepsilon_n$ con $\varepsilon_n \to 0$, e la @fig:tech-harmonic-log mostra quanto rapidamente l'errore $\varepsilon_n$ tende a zero. Nessuno sa se $\gamma$ sia razionale.

::: figure fig:tech-harmonic-log {fig=n1-harmonic-log width=1}
(a) Le somme armoniche $H_n$ per $n = 1, \dots, 20$ (punti), la curva $\ln x$ (chiara) e la curva $\ln x + \gamma$ (scura). I punti si avvicinano alla curva scura. (b) Le differenze $H_n - \ln n$ decrescono da $1$, per $n = 1$, verso la retta di altezza $\gamma \approx 0.5772$. Per $n = 20$ la differenza è circa $0.6020$ e la distanza da $\gamma$ è circa $0.0248 \approx \frac{1}{2 \cdot 20}$.
:::

Un programma mostra l'errore. Somma i termini dal più piccolo al più grande, così gli errori di arrotondamento restano piccoli.

```go file=examples/N1/harmonic/harmonic.go region=gap
h := 0.0
for k := n; k >= 1; k-- {
    h += 1 / float64(k)
}
return h - math.Log(float64(n))
```

| $n$ | $H_n - \ln n$ | $\varepsilon_n = H_n - \ln n - \gamma$ | $n \, \varepsilon_n$ |
| --- | --- | --- | --- |
| 10 | 0.6263831610 | $4.917 \times 10^{-2}$ | 0.49167 |
| 100 | 0.5822073317 | $4.992 \times 10^{-3}$ | 0.49917 |
| 1000 | 0.5777155816 | $4.999 \times 10^{-4}$ | 0.49992 |
| 10000 | 0.5772656641 | $5.000 \times 10^{-5}$ | 0.49999 |

L'ultima colonna tende a $\tfrac12$, quindi $\varepsilon_n \approx \frac{1}{2n}$. L'@exr:tech-euler-constant dimostra $\frac{1}{2n} - \frac{1}{8n^2} \le \varepsilon_n \le \frac{1}{2n}$ usando la convessità. Per esempio, $H_n \ge 10$ richiede $\ln n + \gamma \approx 10$, cioè $n \approx e^{10 - \gamma} \approx 12367$. Il programma conferma che 12367 è il più piccolo $n$ con questa proprietà. Per $H_n \ge 100$ servono circa $e^{99.42} \approx 1.5 \times 10^{43}$ termini, che nessun computer può sommare.

::: check chk:tech-integral-test
1. Usa il @thm:integral-test per stabilire se $\sum_{k=1}^\infty \frac{k}{k^2 + 1}$ converge.
2. Stima $\sum_{k=1}^\infty \frac{1}{k^3}$ tra due numeri, usando la somma parziale di 5 termini e l'@eq:tech-tail-bounds.
3. Stima $H_{1000}$ con tre decimali usando $\ln 1000 \approx 6.9078$.
:::
