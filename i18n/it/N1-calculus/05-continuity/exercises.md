---
title: Esercizi
source: content/N1-calculus/05-continuity/exercises.md
source_hash: "4121214c"
translator: agent
reviewed_by: ""
---

::: exercise exr:cont-linear-limits {level=1}
Dimostra a partire dalla @def:function-limit che $\lim_{x \to 2} (3x - 1) = 5$ e che $\lim_{x \to -1} (4 - 2x) = 6$. Per ciascuno, trova un $\delta$ che funzioni per $\varepsilon = 0.01$.
:::

::: exercise exr:cont-quadratic-limit {level=1}
Dimostra a partire dalla @def:function-limit che $\lim_{x \to 3} x^2 = 9$. Prima limitati a $|x - 3| < 1$ e maggiora $|x + 3|$. Trova un $\delta$ che funzioni per $\varepsilon = 0.1$ e verificalo nei due punti $x = 3 \pm \delta$.
:::

::: exercise exr:cont-rational-limit {level=1}
Dimostra a partire dalla @def:function-limit che $\lim_{x \to 1} \dfrac{1}{x + 1} = \dfrac12$ e che $\lim_{x \to 2} \dfrac{x^2 - 4}{x - 2} = 4$.
:::

::: exercise exr:cont-one-sided-compute {level=1}
Trova entrambi i limiti laterali nel punto dato e stabilisci se il limite esiste.

1. $f(x) = \dfrac{|x|}{x}$ in $0$.
2. $f(x) = \lfloor x \rfloor$ in $2$ e in $2.5$.
3. $f(x) = \dfrac{x^2 + x}{|x|}$ in $0$.
4. $f(x) = \sqrt{x - 1}$ in $1$, dove il dominio è $[1, \infty)$.
:::

::: exercise exr:cont-infinity-compute {level=1}
Dimostra a partire dalla @def:limit-at-infinity che $\lim_{x \to \infty} \dfrac{3x + 2}{x - 1} = 3$ e trova un $M$ che funzioni per $\varepsilon = 0.01$. Poi calcola $\lim_{x \to \infty} \dfrac{x^2}{x^2 + 1}$ e $\lim_{x \to -\infty} \dfrac{x^3 + 1}{2x^3 - x}$ usando le regole della @sec:cont-limit-algebra.
:::

::: exercise exr:cont-classify-ex {level=1}
Per ciascuna funzione, trova i punti di discontinuità e classifica ogni discontinuità come di salto, eliminabile o essenziale.

1. $f(x) = x - \lfloor x \rfloor$.
2. $f(x) = \dfrac{x^2 - 9}{x - 3}$ per $x \ne 3$, e $f(3) = 0$.
3. $f(x) = \dfrac{1}{x - 1}$ per $x \ne 1$, e $f(1) = 0$.
4. $f(x) = x^2$ per $x \le 1$ e $f(x) = 2x - 1$ per $x > 1$.
:::

::: exercise exr:cont-one-point {level=2}
Sia $f(x) = x$ per $x$ razionale e $f(x) = 0$ per $x$ irrazionale. Dimostra che $f$ è continua in 0 e discontinua in ogni $a \ne 0$. Poi trova una funzione continua esattamente nei due punti 1 e 2.
:::

::: exercise exr:cont-sequential-infinity {level=2}
Enuncia un criterio sequenziale per i limiti all'infinito: $\lim_{x \to \infty} f(x) = L$ se e solo se $f(x_n) \to L$ per ogni successione $(x_n)$ nel dominio con $x_n \to \infty$. Dimostra entrambe le implicazioni, seguendo la dimostrazione del @thm:sequential-criterion. In quale punto la seconda implicazione sceglie i punti $x_n$?
:::

::: exercise exr:cont-max-min {level=2}
Siano $f$ e $g$ continue in $a$. Dimostra che $\max(f, g)$ e $\min(f, g)$ sono continue in $a$. Usa l'identità $\max(u, v) = \tfrac12\big(u + v + |u - v|\big)$ e trova l'identità analoga per $\min$.
:::

::: exercise exr:cont-cancellation {level=2 compute=true}
Scrivi un breve programma che stampi $(\sqrt{1 + x} - 1)/x$ e $1/(\sqrt{1 + x} + 1)$ in `float64` per $x = 10^{-k}$, $k = 1, \dots, 17$.

1. Per quali valori di $k$ la prima formula coincide con $\tfrac12$ a 6 cifre? Per quali valori di $k$ restituisce 0?
2. Spiega perché la prima formula sbaglia, usando la distanza tra due numeri `float64` consecutivi vicini a 1, che è circa $2.2 \times 10^{-16}$.
3. Dimostra che entrambe le formule hanno limite $\tfrac12$ per $x \to 0$ e spiega perché la seconda è il programma migliore.
:::

::: exercise exr:cont-lipschitz {level=2}
Una funzione $f$ su $D$ è di Lipschitz con costante $K$ se $|f(x) - f(y)| \le K|x - y|$ per ogni $x, y \in D$. Dimostra che una tale funzione è continua in ogni punto di $D$, con un $\delta$ che dipende solo da $\varepsilon$. Mostra che $|x|$, $\sqrt{x^2 + 1}$ e $1/x$ su $[1, \infty)$ sono di Lipschitz e trova una costante per ciascuna.
:::

::: exercise exr:cont-limit-composition {level=2}
Sia $\lim_{x \to a} g(x) = b$ e sia $f$ continua in $b$. Dimostra che $\lim_{x \to a} f(g(x)) = f(b)$. Usa questo risultato per calcolare $\lim_{x \to 0} \sqrt{4 + x^2}$ e $\lim_{x \to \infty} \sqrt{\dfrac{9x + 1}{x + 2}}$. Spiega perché il @pit:cont-limit-of-composition non contraddice il risultato.
:::

::: exercise exr:cont-monotone-jumps {level=3}
Sia $f$ crescente su $[a, b]$.

1. Siano $a < c_1 < c_2 < \dots < c_k < b$ punti in cui $f$ ha salti $j_1, \dots, j_k$. Dimostra che $j_1 + \dots + j_k \le f(b) - f(a)$.
2. Deduci che per ogni $n \ge 1$ al massimo $n\big(f(b) - f(a)\big)$ salti in $(a, b)$ sono maggiori di $1/n$.
3. Usa il punto 2 per dare una seconda dimostrazione della @prop:monotone-discontinuities-countable, elencando le discontinuità invece di farle corrispondere a $\mathbb{Q}$.
:::

::: exercise exr:cont-additive {level=3}
Sia $f : \mathbb{R} \to \mathbb{R}$ continua con $f(x + y) = f(x) + f(y)$ per ogni $x$ e $y$, e sia $c = f(1)$.

1. Dimostra che $f(0) = 0$, $f(-x) = -f(x)$ e $f(nx) = n f(x)$ per ogni intero $n$.
2. Dimostra che $f(p/q) = c\,p/q$ per ogni razionale $p/q$.
3. Usa la continuità e il @thm:reals-rationals-dense per dimostrare che $f(x) = cx$ per ogni $x$.
:::

::: exercise exr:cont-jumps-at-rationals {level=3}
Elenca i numeri razionali come $r_1, r_2, r_3, \dots$ (sono numerabili per F1, Capitolo 10) e sia
$$ f(x) = \sum_{n \,:\, r_n < x} \frac{1}{2^n} , $$
la somma di $2^{-n}$ sugli $n$ con $r_n < x$. Usa il Capitolo 4 per mostrare che la serie converge per ogni $x$. Dimostra che $f$ è crescente, che ha un salto di $2^{-n}$ in $r_n$ e che è continua in ogni numero irrazionale.
:::

::: exercise exr:cont-doubling {level=3}
Sia $f : \mathbb{R} \to \mathbb{R}$ continua con $f(2x) = f(x)$ per ogni $x$. Dimostra che $f$ è costante. Il risultato è valido senza la continuità?
:::

::: exercise exr:cont-thomae-volterra {level=4 source=abbott2015}
Dimostra che nessuna funzione $f : \mathbb{R} \to \mathbb{R}$ è continua in ogni numero razionale e discontinua in ogni numero irrazionale. La funzione di Thomae (@prop:cont-thomae) mostra che il caso opposto è possibile. Segui questi passi.

1. Per $n \ge 1$, chiama un punto $x$ buono per $n$ quando esiste un intorno aperto di $x$ su cui due valori qualsiasi di $f$ differiscono meno di $1/n$. Dimostra che $f$ è continua in $x$ se e solo se $x$ è buono per ogni $n$.
2. Dimostra che i punti buoni per $n$ formano un insieme $G_n$ con la proprietà seguente: ogni punto di $G_n$ appartiene a un intervallo aperto contenuto in $G_n$.
3. Supponiamo che $f$ sia continua esattamente nei razionali. Elenca i razionali come $r_1, r_2, \dots$ e costruisci intervalli chiusi $I_1 \supseteq I_2 \supseteq \dots$ con $I_n \subseteq G_n$ e $r_n \notin I_n$. Usa la @prop:reals-nested-intervals per trovare un punto comune a tutti essi e giungi a una contraddizione.
:::

## Parliamone

- A scuola si è trovato un limite sostituendo $x = a$. Discuti con un compagno quando questo dà la risposta corretta e fai un esempio in cui dà una risposta sbagliata e uno in cui non dà alcuna risposta.
- La definizione di limite ha la forma «per ogni $\varepsilon$ esiste un $\delta$». Discuti che cosa cambia se si inverte l'ordine in «esiste un $\delta$ tale che per ogni $\varepsilon$». Quali funzioni soddisfano l'enunciato invertito?
- Il grafico di una funzione continua si può sempre disegnare senza staccare la penna? Discuti con la @fig:cont-thomae e con $1/x$.
- Spiega a un amico, con la @fig:cont-epsilon-delta, che cosa significano i numeri $\varepsilon$ e $\delta$ e perché un $\varepsilon$ più piccolo richiede un $\delta$ più piccolo.
- Un piccolo progetto: per $f(x) = x^2$ in $a = 1$, il più grande $\delta$ che funziona per $\varepsilon < 1$ è la distanza da 1 alla più vicina delle due soluzioni di $x^2 = 1 \pm \varepsilon$. Scrivi un programma che stampi questo $\delta$ e il $\delta = \min(1, \varepsilon/3)$ dell'@ex:cont-limit-proofs per $\varepsilon = 0.5, 0.1, 0.01, 0.001$. Trova il limite del loro rapporto per $\varepsilon \to 0$ e spiegalo con la pendenza del grafico in 1.
