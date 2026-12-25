---
title: Esercizi
source: content/N1-calculus/10-riemann-integral/exercises.md
source_hash: "257bb1fc"
translator: agent
reviewed_by: ""
---

::: exercise exr:ri-sums-by-hand {level=1}
1. Calcola $L(f, P)$ e $U(f, P)$ per $f(x) = 2x + 1$ su $[0, 2]$ e $P = \{0, \tfrac12, 1, 2\}$.
2. Aggiungi il punto $\tfrac14$ a $P$ e ricalcola le due somme. Quale somma è cambiata e di quanto?
3. Calcola $L(f, P)$ e $U(f, P)$ per $f(x) = x^2$ su $[-1, 1]$ e $P = \{-1, -\tfrac12, 0, \tfrac12, 1\}$.
:::

::: exercise exr:ri-integral-x {level=1}
Usa pezzi uguali e il @cor:ri-sequence-of-partitions.

1. Dimostra che $\int_0^b x \, dx = b^2/2$ e $\int_0^b x^2 \, dx = b^3/3$ per $b > 0$.
2. Dimostra che $\int_{-c}^0 x \, dx = -c^2/2$ e $\int_{-c}^0 x^2 \, dx = c^3/3$ per $c > 0$.
3. Deduci con l'@eq:ri-additivity-any-order che per tutti i reali $a$ e $b$
$$ \int_a^b x \, dx = \frac{b^2 - a^2}{2} , \qquad \int_a^b x^2 \, dx = \frac{b^3 - a^3}{3} . $$
:::

::: exercise exr:ri-bounds {level=1}
1. Dimostra che $1 \le \int_0^1 \sqrt{1 + x^3} \, dx \le \sqrt2$. Poi usa la partizione $\{0, \tfrac12, 1\}$ per trovare un intervallo più stretto che contenga l'integrale.
2. Dimostra che $\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$.
:::

::: exercise exr:ri-mean-values {level=1}
Usa l'@exr:ri-integral-x. Trova il valor medio $\mu$ e tutti i punti $c$ della @prop:mean-value-integral per

1. $f(x) = x^2$ su $[0, 3]$;
2. $f(x) = 2x + 1$ su $[0, 2]$;
3. $f(x) = x^2$ su $[-1, 2]$.
:::

::: exercise exr:ri-change-one-point {level=2}
Sia $f$ integrabile su $[a, b]$ e sia $g$ diversa da $f$ in un numero finito di punti di $[a, b]$. Dimostra che $g$ è integrabile e che $\int_a^b g = \int_a^b f$. Parti dalla funzione $h = g - f$, che è nulla tranne che in un numero finito di punti.
:::

::: exercise exr:ri-step-functions {level=2}
Una funzione $s$ su $[a, b]$ è una funzione a gradini quando esiste una partizione $\{x_0, \dots, x_n\}$ di $[a, b]$ e numeri $c_1, \dots, c_n$ tali che $s(x) = c_k$ per ogni $x$ nel pezzo aperto $(x_{k-1}, x_k)$. I valori nei punti $x_k$ sono arbitrari. Dimostra che $s$ è integrabile e che
$$ \int_a^b s = \sum_{k=1}^{n} c_k \, (x_k - x_{k-1}) . $$
:::

::: exercise exr:ri-abs-integral {level=2}
Sia $f$ integrabile su $[a, b]$.

1. Dimostra che $\big| \int_a^b f \big| \le \int_a^b |f|$.
2. Deduci che $\big| \int_a^b f \big| \le B(b - a)$ quando $|f(x)| \le B$ per ogni $x$.
3. Sia $D$ la funzione di Dirichlet. Dimostra che $|2D - 1|$ è integrabile su $[0, 1]$, ma che $2D - 1$ non lo è.
:::

::: exercise exr:ri-odd-even {level=2}
Sia $f$ integrabile su $[-c, c]$ con $c > 0$.

1. Se $f$ è dispari, cioè $f(-x) = -f(x)$ per ogni $x$, dimostra che $\int_{-c}^{c} f = 0$. Usa partizioni puntate simmetriche rispetto a 0 e il @cor:ri-riemann-sequence.
2. Se $f$ è pari, cioè $f(-x) = f(x)$, dimostra che $\int_{-c}^{c} f = 2\int_0^c f$.
3. Calcola $\int_{-2}^{2} (x^5 - 3x^3 + x^2) \, dx$ senza usare una primitiva di $x^5$ o di $x^3$.
:::

::: exercise exr:ri-sums-compute {level=2 compute=true}
Sia $f(x) = x^3$ su $[0, 1]$.

1. Esegui il programma Go della @sec:ri-definition, oppure calcola con frazioni esatte, per trovare la somma inferiore e la somma superiore per $n = 10$, $100$ e $1000$ pezzi uguali.
2. Dimostra che $L_n = (n - 1)^2/(4n^2)$ e $U_n = (n + 1)^2/(4n^2)$. Usa $1^3 + 2^3 + \dots + m^3 = \big( m(m + 1)/2 \big)^2$.
3. Deduci che $\int_0^1 x^3 \, dx = \tfrac14$, e trova il più piccolo $n$ tale che $U_n - L_n < 10^{-6}$.
4. Calcola le somme dei punti medi per gli stessi valori di $n$, e indovina una formula per il loro errore. Dimostra la formula con $\sum_{k=1}^{n} (k - \tfrac12)^3 = n^2(2n^2 - 1)/8$.
:::

::: exercise exr:ri-positive {level=2}
1. Sia $f$ continua su $[a, b]$ con $f \ge 0$ e $\int_a^b f = 0$. Dimostra che $f(x) = 0$ per ogni $x$.
2. Dai un esempio di una funzione integrabile $f \ge 0$ su $[0, 1]$ con $\int_0^1 f = 0$ che non sia la funzione nulla.
3. Sia $f$ continua su $[a, b]$, con $\int_a^b f g = 0$ per ogni funzione continua $g$ su $[a, b]$. Dimostra che $f = 0$.
:::

::: exercise exr:ri-limits-of-sums {level=2}
Scrivi ogni limite come un integrale con il @cor:ri-riemann-sequence, e calcolalo con l'@exr:ri-integral-x.

1. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k}{n^2}$.
2. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{(n + k)^2}{n^3}$.
3. $\displaystyle \lim_{n \to \infty} \sum_{k=1}^{n} \frac{k(n - k)}{n^3}$.
:::

::: exercise exr:ri-product {level=3}
Siano $f$ e $g$ integrabili su $[a, b]$. Dimostra che il prodotto $fg$ è integrabile. Usa il @lem:ri-oscillation e un maggiorante $B$ con $|f|, |g| \le B$.
:::

::: exercise exr:ri-thomae {level=3}
Sia $T$ la funzione di Thomae su $[0, 1]$: $T(x) = 1/q$ quando $x = p/q$ ridotta ai minimi termini con $q \ge 1$, e $T(x) = 0$ quando $x$ è irrazionale. Dimostra che $T$ è integrabile su $[0, 1]$ con $\int_0^1 T = 0$.
:::

::: exercise exr:ri-finitely-many-discontinuities {level=3}
Sia $f$ limitata su $[a, b]$ e continua in tutti i punti di $[a, b]$ tranne un numero finito. Dimostra che $f$ è integrabile su $[a, b]$. Parti dal caso di una discontinuità all'estremo $a$.
:::

::: exercise exr:ri-darboux-mesh {level=3}
Sia $f$ limitata su $[a, b]$.

1. Dimostra che per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $U(f, P) < U(f) + \varepsilon$ e $L(f, P) > L(f) - \varepsilon$ per ogni partizione $P$ con $\operatorname{mesh}(P) < \delta$. Questo è il teorema di Darboux.
2. Deduci che $f$ è integrabile se e solo se $U(f, P_n) - L(f, P_n) \to 0$, dove $P_n$ è la partizione in $n$ pezzi uguali.
:::

::: exercise exr:ri-cauchy-schwarz {level=3}
Siano $f$ e $g$ integrabili su $[a, b]$.

1. Dimostra la disuguaglianza di Cauchy-Schwarz
$$ \Big( \int_a^b f g \Big)^2 \le \int_a^b f^2 \cdot \int_a^b g^2 . $$
2. Deduci che $\big( \int_0^1 f \big)^2 \le \int_0^1 f^2$ per ogni $f$ integrabile su $[0, 1]$.
:::

::: exercise exr:ri-lebesgue-criterion {level=4 source=lebesgue1902}
Dimostra il criterio di Lebesgue (@rem:ri-lebesgue): una funzione limitata $f$ su $[a, b]$ è integrabile se e solo se l'insieme dei suoi punti di discontinuità ha misura zero. Segui questi passi.

1. L'oscillazione di $f$ in $x$ è $\omega(x) = \lim_{\delta \to 0^+} \sup \{ |f(y) - f(z)| : y, z \in [a, b], |y - x| < \delta, |z - x| < \delta \}$. Dimostra che il limite esiste e che $f$ è continua in $x$ se e solo se $\omega(x) = 0$.
2. Per $\varepsilon > 0$ sia $D_\varepsilon = \{ x : \omega(x) \ge \varepsilon \}$. Dimostra che l'insieme delle discontinuità è l'unione degli insiemi $D_{1/m}$, e che un'unione numerabile di insiemi di misura zero ha misura zero.
3. Supponi che $f$ sia integrabile. Dimostra che i pezzi di una partizione $P$ il cui interno incontra $D_{1/m}$ hanno larghezza totale al massimo $m \, (U(f, P) - L(f, P))$, e deduci che $D_{1/m}$ ha misura zero.
4. Supponi che l'insieme delle discontinuità abbia misura zero. Dimostra che $D_\varepsilon$ è chiuso, e che un insieme chiuso e limitato di misura zero può essere coperto da un numero finito di intervalli aperti di lunghezza totale minore di un qualsiasi $\eta > 0$ dato. Usa il @thm:bolzano-weierstrass.
5. Costruisci una partizione in cui ogni pezzo o sta in uno di questi intervalli o ha oscillazione minore di $2\varepsilon$, e concludi con il @thm:riemann-criterion.
:::

## Parliamone

- A scuola l'integrale di $f$ è «la variazione di una primitiva». Discuti con un compagno o una compagna o una compagna che cosa aggiunge la definizione di questo capitolo, e dai un esempio di una funzione che ha un integrale ma che non si può integrare con la regola scolastica.
- Spiega a un amico, con la @fig:ri-refinement, perché un nuovo punto di una partizione può solo diminuire la somma superiore, e perché da questo segue che ogni somma inferiore è minore o uguale a ogni somma superiore.
- La definizione di Darboux usa estremo inferiore ed estremo superiore, mentre la definizione di Riemann usa i valori nei punti scelti. Discuti quale sia più facile per una dimostrazione e quale per un calcolatore, e che cosa dice il @thm:riemann-sums-converge a proposito della scelta.
- Una funzione con un numero infinito di salti può essere integrabile, ma la funzione di Dirichlet non lo è. Discuti con il @rem:ri-lebesgue che cosa fa la differenza, e se la grandezza di un insieme si può misurare con gli intervalli.
- Un piccolo progetto: scrivi un programma che calcoli le somme di Riemann di $\sqrt{x}$ su $[0, 1]$ con $n$ pezzi uguali, usando gli estremi sinistri, gli estremi destri e i punti medi come punti scelti, per $n = 10, 100, 1000, 10000$. L'integrale è $\tfrac23$, come mostra il Capitolo 11. Rappresenta l'errore di ogni somma in funzione di $n$ su scale logaritmiche, e confronta le pendenze con quelle relative a $x^2$.
