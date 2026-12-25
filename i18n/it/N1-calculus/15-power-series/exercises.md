---
title: Esercizi
source: content/N1-calculus/15-power-series/exercises.md
source_hash: "320f7e16"
translator: agent
reviewed_by: ""
---

::: exercise exr:ps-radii {level=1}
Trova il raggio di convergenza di ciascuna serie.

1. $\sum_{n=1}^\infty \frac{x^n}{n \, 3^n}$.
2. $\sum_{n=1}^\infty \frac{n!}{n^n} x^n$. Usa $(1 + 1/n)^n \to e$ (@def:euler-number).
3. $\sum_{n=0}^\infty \frac{x^{3n}}{8^n}$.
4. $\sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!}$.
:::

::: exercise exr:ps-interval-ends {level=1}
Trova l'intervallo di convergenza, verificando entrambi gli estremi.

1. $\sum_{n=1}^\infty \frac{(x + 1)^n}{\sqrt n}$.
2. $\sum_{n=1}^\infty n x^n$.
3. $\sum_{n=1}^\infty \frac{x^n}{n^2 \, 4^n}$.
:::

::: exercise exr:ps-coefficients {level=1}
Usa l'@eq:ps-coefficient e una serie nota, senza calcolare derivate.

1. Sia $f(x) = \frac{1}{1 + x^2}$. Trova $f'''(0)$ e $f^{(10)}(0)$.
2. Sia $g(x) = \frac{x^2}{1 - x}$. Trova $g^{(5)}(0)$.
:::

::: exercise exr:ps-differentiate-geometric {level=1}
1. Deriva $\sum x^n = \frac{1}{1 - x}$ e moltiplica per $x$ per dimostrare che $\sum_{n=1}^\infty n x^n = \frac{x}{(1 - x)^2}$ per $|x| < 1$. Deduci che $\sum_{n=1}^\infty \frac{n}{2^n} = 2$.
2. Ripeti il passo per dimostrare che $\sum_{n=1}^\infty n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$ e trova $\sum_{n=1}^\infty \frac{n^2}{2^n}$.
:::

::: exercise exr:ps-artanh {level=2 compute=true}
1. Usa l'@eq:ps-log-series in $x$ e in $-x$ per dimostrare che, per $|x| < 1$,
$$ L(x) - L(-x) = 2 \sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1} . $$
2. Con $L(x) = \ln(1 + x)$ del Capitolo 16, poni $x = \frac13$ per ottenere $\ln 2 = 2 \sum_{n=0}^\infty \frac{1}{(2n + 1) \, 3^{2n+1}}$.
3. Dimostra che la coda a partire dal termine $n = N$ è al massimo $\frac98 \cdot \frac{2}{(2N + 1) \, 3^{2N+1}}$. Quanti termini servono per ottenere $\ln 2$ con un errore minore di $10^{-10}$? Calcola la somma con un programma e confronta con i 20 termini dell'@ex:ps-ln2.
:::

::: exercise exr:ps-ratio-not-enough {level=2}
Sia $c_n = (2 + (-1)^n)^n$, così che $c_n = 3^n$ per $n$ pari e $c_n = 1$ per $n$ dispari.

1. Dimostra che $c_{n+1}/c_n$ non ha limite, quindi la @prop:ps-ratio-radius non si applica.
2. Trova il raggio di $\sum c_n x^n$ con il @thm:cauchy-hadamard.
3. Stabilisci la convergenza in entrambi gli estremi.
:::

::: exercise exr:ps-cube-root {level=2 compute=true}
1. Verifica che $2 = \bigl(\frac54\bigr)^3 \bigl(1 + \frac{3}{125}\bigr)$, così che $\sqrt[3]{2} = \frac54 \bigl(1 + \frac{3}{125}\bigr)^{1/3}$.
2. Scrivi i primi cinque coefficienti $\binom{1/3}{n}$ e dimostra che da $n = 1$ in poi i termini della serie in $x = \frac{3}{125}$ hanno segni alterni e decrescono in valore assoluto.
3. Trova il minimo numero di termini che dà $\sqrt[3]{2}$ con un errore minore di $10^{-11}$ dimostrato e calcola il valore con frazioni esatte.
:::

::: exercise exr:ps-ode {level=2}
1. Trova tutte le serie di potenze $y(x) = \sum c_n x^n$ con $R > 0$ che soddisfano $y' = y$ e $y(0) = 1$. Usa il @cor:ps-uniqueness.
2. Fai lo stesso per $y'' = -y$ con $y(0) = 0$ e $y'(0) = 1$, e per $y(0) = 1$ e $y'(0) = 0$. Il Capitolo 16 dà i nomi alle tre somme $\exp$, $\sin$ e $\cos$, e il Capitolo 17 dimostra che queste equazioni non hanno altre soluzioni.
:::

::: exercise exr:ps-machin {level=2 compute=true}
Esegui `Pi` dell'esempio `examples/N1/machin`, oppure il tuo programma per l'@alg:machin, con $n = 10$, $100$ e $1000$ cifre.

1. Riporta $K_5$, $K_{239}$ ed $E$. Dimostra che $K_m \approx (n + g)/(2 \log_{10} m)$.
2. Spiega perché $g = 10$ è ancora sufficiente per $n = 10^6$.
3. Usando solo la serie per $\arctan 1$, quanti termini servirebbero per $n = 1000$ cifre?
:::

::: exercise exr:ps-fibonacci {level=2}
Sia $F_1 = F_2 = 1$ e $F_{n+2} = F_{n+1} + F_n$, e sia $\varphi = (1 + \sqrt 5)/2$.

1. Usa $F_{n+1}/F_n \to \varphi$ (@exr:seq-golden-ratio) per determinare il raggio di convergenza di $\sum F_{n+1} x^n$.
2. Dimostra che $1/\varphi = (\sqrt 5 - 1)/2$ è lo zero di $1 - x - x^2$ più vicino a 0 e spiega perché la serie dell'@ex:ps-fibonacci non può convergere in questo punto.
:::

::: exercise exr:ps-binomial-end {level=3}
Sia $B(x) = \sum \binom{1/2}{n} x^n = \sqrt{1 + x}$ per $|x| < 1$.

1. Dimostra che la serie converge in $x = 1$ e che la sua somma è $\sqrt 2$.
2. Dimostra che in $x = -1$ tutti i termini dopo il primo sono negativi. Prova che la serie vi converge e che
$$ 1 - \frac12 - \frac18 - \frac{1}{16} - \frac{5}{128} - \cdots = 0 . $$
:::

::: exercise exr:ps-log2-direct {level=3}
Dimostra $1 - \frac12 + \frac13 - \cdots = \ln 2$ senza il @thm:abel, partendo da $\ln 2 = \int_0^1 \frac{dt}{1 + t}$ (Capitoli 11 e 16). Scrivi $\frac{1}{1 + t}$ come somma geometrica finita più un resto, integra e mostra che l'integrale del resto è al massimo $\frac{1}{n + 1}$.
:::

::: exercise exr:ps-recenter {level=3}
Sia $f(x) = \sum c_n x^n$ con raggio $R > 0$ e sia $|a| < R$. Dimostra che $f$ è analitica in $a$: per $|x - a| < R - |a|$,
$$ f(x) = \sum_{k=0}^\infty b_k (x - a)^k \qquad\text{con}\qquad b_k = \sum_{n=k}^\infty \binom{n}{k} c_n a^{n-k} . $$
Concludi con il @cor:ps-smooth che $b_k = f^{(k)}(a)/k!$.
:::

::: exercise exr:ps-harmonic-product {level=3}
Sia $H_n = 1 + \frac12 + \dots + \frac1n$.

1. Dimostra che $\sum H_n x^n$ ha raggio 1. Usa $1 \le H_n \le n$.
2. Usa l'@ex:ps-product-examples e $\sum_{n \ge 1} x^n/n = -\ln(1 - x)$ (Capitolo 16) per calcolare $\sum_{n=1}^\infty \frac{H_n}{2^n}$.
3. Deriva $\sum H_n x^n \cdot (1 - x)$ e usa il @cor:ps-uniqueness per verificare il risultato del punto 2 in un altro modo.
:::

::: exercise exr:ps-tauber {level=4 source=tauber1897}
Sia $f(x) = \sum c_n x^n$ convergente per $|x| < 1$, sia $f(x) \to s$ per $x \to 1^-$ e sia $n c_n \to 0$. Dimostra che $\sum c_n$ converge con somma $s$. Trova poi una serie con $f(x) \to s$ e $n c_n \not\to 0$ che converge, così che la condizione sia sufficiente ma non necessaria.
:::

## Parliamone

- La serie $\sum (-1)^n x^{2n}$ smette di convergere in $|x| = 1$, ma la sua somma $1/(1 + x^2)$ è liscia su $\mathbb{R}$. Con un compagno o una compagna, elenca i possibili motivi e mettili alla prova su $1/(4 + x^2)$, la cui serie ha raggio 2.
- Spiega a un amico, con la @fig:ps-abel, perché $1 - \frac12 + \frac13 - \cdots = \ln 2$ richiede il teorema di Abel, e perché $1 - 1 + 1 - \cdots$ non è uguale a $\frac12$ benché le somme $1/(1 + x)$ tendano a $\frac12$.
- Un piccolo progetto: scrivi un programma che calcoli $\pi$ con l'@alg:machin e anche con la serie di Leibniz $1 - \frac13 + \frac15 - \cdots$. Disegna il grafico delle cifre corrette in funzione del numero di termini per entrambi.
