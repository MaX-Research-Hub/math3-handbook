---
title: Esercizi
source: content/N1-calculus/09-taylor/exercises.md
source_hash: "aa021394"
translator: agent
reviewed_by: ""
---

::: exercise exr:tay-polynomial-practice {level=1}
Trova il polinomio di Taylor $T_3$ di ciascuna funzione nel punto indicato.

1. $x^4$ in $a = 1$.
2. $1/x$ in $a = 1$.
3. $\sqrt x$ in $a = 4$.
4. $(1 + x)^{-2}$ in $a = 0$.
:::

::: exercise exr:tay-cbrt-bound {level=1}
1. Trova $T_2$ di $\sqrt[3]{1 + x}$ in 0.
2. Usa il @cor:tay-bound per stimare l'errore di $T_2(0.1)$ come approssimazione di $\sqrt[3]{1.1}$.
3. Confronta la stima con l'errore reale. Una calcolatrice dà $\sqrt[3]{1.1} = 1.0322801\ldots$.
:::

::: exercise exr:tay-second-test-practice {level=1}
Trova i punti critici di ciascuna funzione e stabilisci con il @thm:second-derivative-test quali sono massimi locali e quali minimi locali. Indica dove il criterio non dà risposta.

1. $x^4 - 4x^3 + 4x^2$.
2. $x^3 - 3x$.
3. $x^5$.
4. $x^4$.
:::

::: exercise exr:tay-o-practice {level=1}
Stabilisci quali enunciati sono veri per $x \to 0$ e giustifica la risposta.

1. $x^3 + x^4 = o(x^2)$.
2. $x^2 = O(x^3)$.
3. $x^2/(1 + x) = O(x^2)$.
4. $|x|^{3/2} = o(x)$.
5. $o(x^2) + o(x^3) = o(x^3)$.
:::

::: exercise exr:tay-sin-cubic {level=2 source=spivak2008}
Usa le derivate di $\sin$ del Capitolo 16.

1. Dimostra che $|\sin x - (x - x^3/6)| \le 0.5^5/120 < 2.7 \times 10^{-4}$ per $|x| \le 0.5$.
2. Una calcolatrice dà $\sin 0.5 = 0.4794255\ldots$. Confronta l'errore reale in $0.5$ con la stima.
3. Perché la stima usa la potenza 5 e non la potenza 4?
:::

::: exercise exr:tay-limits {level=2}
Calcola i limiti con i polinomi di Taylor e il @thm:taylor-peano. Usa le derivate di $\exp$, $\sin$ e $\cos$ del Capitolo 16.

1. $\displaystyle\lim_{x \to 0} \frac{\sin x - x}{x^3}$.
2. $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2}$.
3. $\displaystyle\lim_{x \to 0} \frac{\exp(x) - 1 - x}{x^2}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sqrt[3]{1 + x} - 1 - x/3}{x^2}$.
:::

::: exercise exr:tay-derivatives-from-series {level=2}
1. Sia $f(x) = 1/(1 + x^2)$. Trova $f^{(10)}(0)$ e $f^{(11)}(0)$ con l'@ex:tay-uniqueness.
2. Sia $g(x) = x^2/(1 - x^3)$. Trova il polinomio di Taylor $T_9$ di $g$ in 0 con la @prop:taylor-uniqueness, e trova $g^{(8)}(0)$.
:::

::: exercise exr:tay-inequalities {level=2}
Usa le derivate di $\exp$, $\sin$ e $\cos$ del Capitolo 16. Dimostra le disuguaglianze con il @thm:taylor-lagrange.

1. $\exp(x) \ge 1 + x$ per ogni $x$ reale, con uguaglianza solo in 0.
2. $\cos x \ge 1 - x^2/2$ per ogni $x$ reale.
3. $\sin x \ge x - x^3/6$ per ogni $x \ge 0$.
:::

::: exercise exr:tay-compute-e {level=2 compute=true}
Scrivi un programma che calcoli $e$ con 50 decimali e una stima dell'errore dimostrata.

1. Calcola $s_n = \sum_{k=0}^{n} 1/k!$ come frazione esatta, per esempio con `fractions.Fraction` di Python.
2. Usa l'@eq:tay-e-error per trovare il più piccolo $n$ tale che $3/(n+1)! < 10^{-51}$.
3. Stampa i decimali di $s_n$ e di $s_n + 3/(n+1)!$, e leggi i primi 50 decimali di $e$ che i due numeri hanno in comune.
4. Spiega perché la stima $3/(n+1)! < 10^{-50}$ non basta in generale per essere sicuri del 50° decimale.
:::

::: exercise exr:tay-higher-test {level=3}
Sia $n \ge 2$, sia $f$ derivabile $n - 1$ volte su un intervallo aperto che contiene $c$, ed esista $f^{(n)}(c)$. Sia $f'(c) = f''(c) = \dots = f^{(n-1)}(c) = 0$ e $f^{(n)}(c) \ne 0$.

1. Se $n$ è pari e $f^{(n)}(c) > 0$, dimostra che $f$ ha un minimo locale stretto in $c$.
2. Se $n$ è pari e $f^{(n)}(c) < 0$, dimostra che $f$ ha un massimo locale stretto in $c$.
3. Se $n$ è dispari, dimostra che $f$ non ha un estremo locale in $c$.
4. Applica il criterio in 0 a $x^5 - x^4$ e a $x^3 + x^5$.
:::

::: exercise exr:tay-e-irrational {level=3}
Questa è la dimostrazione che $e$ è irrazionale data da Fourier.

1. Sia $s_n = \sum_{k=0}^{n} 1/k!$. Dimostra che $n!\, s_n$ è un numero intero per ogni $n$.
2. Usa l'@eq:tay-e-error per dimostrare che $0 < n!\,(e - s_n) < 3/(n + 1)$.
3. Supponi $e = p/q$ con interi $p, q \ge 1$. Applica il punto 2 con $n = \max(q, 2)$ e giungi a una contraddizione.
:::

::: exercise exr:tay-log-series {level=3}
Usa il logaritmo $\ln$ del Capitolo 16, con $\ln 1 = 0$ e $\ln'(x) = 1/x$ per $x > 0$. Sia $f(x) = \ln(1 + x)$ su $(-1, \infty)$.

1. Dimostra che $f^{(k)}(x) = (-1)^{k-1} (k - 1)!\, (1 + x)^{-k}$ per $k \ge 1$, e trova $T_n$ in 0.
2. Usa la forma di Lagrange per dimostrare che $R_n(x) \to 0$ per $n \to \infty$ per $0 \le x \le 1$. Deduci che $\ln 2 = 1 - \tfrac12 + \tfrac13 - \tfrac14 + \cdots$.
3. Mostra che con questo ragionamento la forma di Lagrange non permette di concludere che $R_n(x) \to 0$ per $x = -0.9$.
4. Usa la forma di Cauchy per dimostrare che $|R_n(x)| \le |x|^{n+1}/(1 + x)$ per $-1 < x < 0$, e quindi che $R_n(x) \to 0$.
:::

::: exercise exr:tay-bump {level=3}
Sia $g(x) = \exp(-1/x)$ per $x > 0$ e $g(x) = 0$ per $x \le 0$. Usa le proprietà di $\exp$ del Capitolo 16.

1. Dimostra che $g$ è regolare su $\mathbb{R}$ e che $g^{(k)}(0) = 0$ per ogni $k$. Segui l'@ex:tay-flat.
2. Dimostra che $h(x) = g(x)\, g(1 - x)$ è liscia, positiva su $(0, 1)$ e nulla fuori da $(0, 1)$.
3. Dimostra che $H(x) = g(x)/\big(g(x) + g(1 - x)\big)$ è regolare, con $H = 0$ su $(-\infty, 0]$, $H = 1$ su $[1, \infty)$ e $0 < H < 1$ su $(0, 1)$.
:::

::: exercise exr:tay-borel {level=4 source=borel1895}
Sia $(a_k)_{k \ge 0}$ una qualsiasi successione di numeri reali. Dimostra che esiste una funzione liscia $f$ su $\mathbb{R}$ tale che $f^{(k)}(0) = a_k$ per ogni $k$. Questo è il teorema di Borel del 1895. La serie di Taylor di $f$ in 0 può divergere per ogni $x \ne 0$, come nel caso $a_k = (k!)^2$.
:::
