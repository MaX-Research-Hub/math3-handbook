---
title: Esercizi
source: content/N1-calculus/11-fundamental-theorem-calculus/exercises.md
source_hash: "c74b1946"
translator: agent
reviewed_by: ""
---

::: exercise exr:ftc-antiderivatives {level=1}
Calcola gli integrali con le primitive.

1. $\int_{-1}^{2} (x^2 + 1) \, dx$
2. $\int_0^4 (x - 2)^2 \, dx$
3. $\int_1^8 x^{1/3} \, dx$
4. $\int_1^4 \Big( \frac{1}{\sqrt x} + x \Big) \, dx$
5. $\int_1^2 \frac{x^2 - 1}{x^2} \, dx$
6. Trova la primitiva $G$ di $3x^2 - 2$ su $\mathbb{R}$ con $G(1) = 4$.
:::

::: exercise exr:ftc-derivatives-of-integrals {level=1}
Trova le derivate delle funzioni. Non calcolare gli integrali.

1. $\int_0^x \sqrt{1 + t^4} \, dt$
2. $\int_x^2 \frac{t^3}{1 + t^2} \, dt$
3. $\int_0^{x^3} \frac{dt}{1 + t^2}$
4. $\int_{-x}^{x} \sqrt{1 + t^2} \, dt$
:::

::: exercise exr:ftc-parts-practice {level=1}
1. Calcola $\int_0^1 x^2 (1 - x)^2 \, dx$ integrando due volte per parti, e verifica il risultato sviluppando il prodotto.
2. Calcola $\int_0^1 x \sqrt{1 - x} \, dx$ per parti.
3. Calcola $\int_1^2 x (x - 1)^5 \, dx$ per parti.
4. Siano $f$ e $g$ di classe $C^2$ su un intervallo aperto che contiene $[a, b]$. Dimostra che
$$ \int_a^b f g'' = \big[ f g' - f' g \big]_a^b + \int_a^b f'' g . $$
:::

::: exercise exr:ftc-substitution-practice {level=1}
Calcola gli integrali per sostituzione.

1. $\int_0^2 \frac{x}{(x^2 + 1)^2} \, dx$
2. $\int_0^1 \sqrt{3x + 1} \, dx$
3. $\int_1^4 \frac{dx}{\sqrt{x} \, (1 + \sqrt{x})^2}$
4. $\int_{-2}^{2} x^3 (4 + x^2)^7 \, dx$
:::

::: exercise exr:ftc-variable-limits {level=2}
1. Sia $f$ continua su $\mathbb{R}$ e $G(x) = \int_x^{x^2} f(t) \, dt$. Dimostra che $G'(x) = 2x \, f(x^2) - f(x)$.
2. Verifica la formula per $f(t) = t$ calcolando $G$.
3. Sia $H(x) = \int_x^{2x} \frac{dt}{1 + t^2}$ per $x > 0$. Trova $H'$, dimostra che $H$ ha il suo massimo in $x = 1/\sqrt2$, e dimostra che $H(x) \le x/(1 + x^2)$.
:::

::: exercise exr:ftc-jumps {level=2}
Sia $f$ integrabile su $[a, b]$, sia $a < c < b$, ed esistano i limiti unilaterali $f(c^-) = \lim_{t \to c^-} f(t)$ e $f(c^+) = \lim_{t \to c^+} f(t)$. Sia $F$ la funzione integrale di $f$.

1. Dimostra che $F$ ha derivata destra $f(c^+)$ e derivata sinistra $f(c^-)$ in $c$.
2. Deduci che $F$ è derivabile in $c$ se e solo se $f(c^-) = f(c^+)$. Confronta con l'@ex:ftc-one-point e la @fig:ftc-chain.
:::

::: exercise exr:ftc-needs-integrable {level=2}
Sia $G(x) = x^2 \sin(1/x^2)$ per $x \ne 0$ e $G(0) = 0$, con $\sin$ e $\cos$ come nel Capitolo 16.

1. Dimostra che $G$ è derivabile su $\mathbb{R}$ con $G'(0) = 0$, e calcola $G'(x)$ per $x \ne 0$.
2. Dimostra che $G'$ non è limitata su $[0, 1]$. Usa i punti $x_n = 1/\sqrt{2\pi n}$.
3. Spiega perché il @thm:ftc-second non si applica a $G$ su $[0, 1]$, benché $G$ sia una primitiva di $G'$ lì.
4. Spiega perché questo non può accadere per una funzione continua: se $f$ è continua su $[a, b]$ e $G$ è una primitiva di $f$ su $[a, b]$, allora $\int_a^b f = [G]_a^b$.
:::

::: exercise exr:ftc-beta {level=2}
Per interi $m, n \ge 0$ sia $B(m, n) = \int_0^1 x^m (1 - x)^n \, dx$.

1. Dimostra che $B(m, n) = \frac{n}{m + 1} B(m + 1, n - 1)$ per $n \ge 1$.
2. Deduci che $B(m, n) = \frac{m! \, n!}{(m + n + 1)!}$.
3. Verifica i valori $\tfrac1{30}$ dell'@ex:ftc-parts-polynomial e $\tfrac1{20}$ del @chk:ftc-parts.
:::

::: exercise exr:ftc-wallis-integrals {level=2}
Sia $I_n = \int_0^1 (1 - x^2)^n \, dx$ come nell'@ex:ftc-parts-recursion.

1. Dimostra per induzione che $I_n = \frac{2^{2n} (n!)^2}{(2n + 1)!}$.
2. Sviluppa $(1 - x^2)^n$ con il teorema del binomio e deduci l'identità
$$ \sum_{k=0}^{n} \binom{n}{k} \frac{(-1)^k}{2k + 1} = \frac{2^{2n} (n!)^2}{(2n + 1)!} . $$
3. Dimostra senza usare la formula, con la proprietà del confronto del @thm:integral-properties, che $I_n$ decresce al crescere di $n$ e che $I_n \ge \frac{1}{n + 1}$. Usa $1 - x^2 \ge 1 - x$ su $[0, 1]$.
:::

::: exercise exr:ftc-functional-equation {level=2}
Trova tutte le funzioni continue $f$ su $[0, \infty)$ con $f(x) > 0$ per $x > 0$ e
$$ f(x)^2 = 2 \int_0^x f(t) \, dt \qquad\text{per ogni } x \ge 0 . $$
Dimostra prima che $f$ è derivabile su $(0, \infty)$.
:::

::: exercise exr:ftc-log-rules {level=2}
Sia $\ell$ la funzione dell'@eq:ftc-log.

1. Dimostra che $\ell(x^r) = r \, \ell(x)$ per $x > 0$ e per ogni numero razionale $r$.
2. Dimostra che $1 - \frac1x \le \ell(x) \le x - 1$ per $x > 0$, con uguaglianza solo per $x = 1$.
3. Dimostra che $\ell(x)/x \to 0$ per $x \to \infty$. Usa $\ell(x) = 2 \, \ell(\sqrt x)$.
4. Dimostra che $n \big( 1 - x^{-1/n} \big) \le \ell(x) \le n \big( x^{1/n} - 1 \big)$ per $x > 0$ e $n \ge 1$, e calcola i due valori estremi per $x = 2$ e $n = 10$.
:::

::: exercise exr:ftc-log-two {level=2 compute=true}
1. Esegui il programma della @sec:ftc-logarithm, oppure scrivine uno tuo, e riproduci la tabella delle somme inferiori e superiori per $\ell(2)$. Quanto deve essere grande $n$ perché la differenza sia inferiore a $10^{-6}$?
2. Dimostra che la somma inferiore con $n$ pezzi soddisfa
$$ \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} = 1 - \frac12 + \frac13 - \frac14 + \dots - \frac{1}{2n} . $$
3. Deduci che la serie armonica alternata $\sum_{k \ge 1} (-1)^{k+1}/k$ del Capitolo 4 ha somma $\ell(2)$.
:::

::: exercise exr:ftc-mean-value-link {level=2}
1. Sia $f$ continua su $[a, b]$. Applica il teorema di Lagrange (@thm:mean-value) alla funzione integrale di $f$ e ottieni un punto $c$ nell'intervallo aperto $(a, b)$ tale che $\int_a^b f = f(c)(b - a)$. Confronta con la @prop:mean-value-integral.
2. Sia $G$ derivabile su $[a, b]$ con derivata continua. Usa il @thm:ftc-second e la @prop:mean-value-integral per dimostrare che $G(b) - G(a) = G'(c)(b - a)$ per un opportuno $c \in [a, b]$.
:::

::: exercise exr:ftc-log-characterization {level=2}
Sia $h : (0, \infty) \to \mathbb{R}$ tale che $h(xy) = h(x) + h(y)$ per ogni $x, y > 0$, e sia $h$ derivabile in 1.

1. Dimostra che $h(1) = 0$.
2. Dimostra che $h$ è derivabile in ogni $x > 0$, con $h'(x) = h'(1)/x$. Scrivi $h(x + k) - h(x) = h(1 + k/x)$.
3. Deduci che $h = h'(1) \, \ell$.
:::

::: exercise exr:ftc-riemann-lebesgue {level=3}
Usa le funzioni $\sin$ e $\cos$ del Capitolo 16, con $\cos' = -\sin$ e $|\sin|, |\cos| \le 1$.

1. Sia $s$ una funzione a gradini su $[a, b]$ (@exr:ri-step-functions). Dimostra che $\int_a^b s(x) \sin(\lambda x) \, dx \to 0$ per $\lambda \to \infty$.
2. Sia $f$ integrabile su $[a, b]$. Dimostra che $\int_a^b f(x) \sin(\lambda x) \, dx \to 0$ per $\lambda \to \infty$. Prendi una partizione $P$ tale che $\int_a^b f - L(f, P) < \varepsilon$ e una funzione a gradini $s \le f$ con $\int_a^b s = L(f, P)$.
:::

::: exercise exr:ftc-young {level=3}
Sia $f$ continua e strettamente crescente su $[0, \infty)$, con $f(0) = 0$ e $f(x) \to \infty$ al crescere di $x$. Sia $f^{-1}$ la sua inversa su $[0, \infty)$.

1. Disegna il grafico di $f$, il rettangolo $[0, a] \times [0, b]$, e le regioni le cui aree sono $\int_0^a f$ e $\int_0^b f^{-1}$. Spiega con il disegno perché $ab \le \int_0^a f + \int_0^b f^{-1}$.
2. Supponi inoltre che $f$ sia derivabile con derivata continua. Dimostra che $\int_0^a f + \int_0^{f(a)} f^{-1} = a f(a)$ con la sostituzione $y = f(x)$ e l'integrazione per parti.
3. Dimostra la disuguaglianza di Young $ab \le \int_0^a f + \int_0^b f^{-1}$ per ogni $a, b \ge 0$ nell'ipotesi del punto 2, con uguaglianza solo per $b = f(a)$.
4. Siano $p, q > 1$ con $\frac1p + \frac1q = 1$. Deduci che $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ per $a, b \ge 0$.
:::

::: exercise exr:ftc-taylor-integral {level=3}
Sia $f$ di classe $C^{n+1}$ su un intervallo aperto che contiene $[a, x]$.

1. Dimostra per induzione su $n$, con integrazione per parti, che
$$ f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!} (x - a)^k + \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt . $$
2. Sia $|f^{(n+1)}| \le M$ su $[a, x]$. Dimostra che l'ultimo termine ha valore assoluto al massimo $M (x - a)^{n+1}/(n+1)!$, e confronta con il resto del Capitolo 9.
:::

::: exercise exr:ftc-integral-inequality {level=3}
Sia $f$ derivabile su $[0, 1]$ con derivata continua, e sia $f(0) = 0$.

1. Usa il @thm:ftc-second e l'@exr:ri-cauchy-schwarz per dimostrare che $f(x)^2 \le x \int_0^1 f'^2$ per $x \in [0, 1]$.
2. Deduci che $\int_0^1 f^2 \le \frac12 \int_0^1 f'^2$.
3. Calcola entrambi i membri per $f(x) = x$ e per $f(x) = x(2 - x)$.
:::

::: exercise exr:ftc-volterra {level=4 source=oconnor2013v}
Nel 1881 Vito Volterra, allora studente a Pisa, costruì una funzione $V$ su $[0, 1]$ derivabile, con derivata limitata $V'$ non integrabile. Segui questi passi.

1. Costruisci un insieme di Cantor «grasso» $C$. Da $[0, 1]$ rimuovi l'intervallo aperto centrale di lunghezza $\tfrac14$. Da ciascuno dei due intervalli chiusi rimasti, rimuovi l'intervallo aperto centrale di lunghezza $\tfrac1{16}$. Al passo $k$ rimuovi $2^{k-1}$ intervalli aperti di lunghezza $4^{-k}$. Dimostra che gli intervalli rimossi hanno lunghezza totale $\tfrac12$, e che $C$ non contiene alcun intervallo.
2. Sia $k(x) = x^2 \sin(1/x)$ per $x > 0$ e $k(0) = 0$. Su un intervallo rimosso $(\alpha, \beta)$, sia $\gamma$ il più grande punto in $(\alpha, \tfrac{\alpha + \beta}{2}]$ tale che $k'(\gamma - \alpha) = 0$. Definisci $V(x) = k(x - \alpha)$ su $(\alpha, \gamma]$, $V(x) = k(\gamma - \alpha)$ su $[\gamma, \alpha + \beta - \gamma]$, e $V(x) = k(\beta - x)$ su $[\alpha + \beta - \gamma, \beta)$. Sia $V = 0$ su $C$. Dimostra che $V$ è derivabile su ogni intervallo rimosso, con $|V'| \le 3$.
3. Dimostra che $V'(c) = 0$ in ogni $c \in C$. Usa $|V(x)| \le (x - c)^2$, che vale poiché la distanza da $x$ all'estremo più vicino del suo intervallo rimosso è al massimo $|x - c|$.
4. Dimostra che intorno a ogni punto di $C$ ci sono punti in cui $V'$ è vicino a 1 e punti in cui $V'$ è vicino a $-1$. Deduci che $M_k - m_k \ge 1$ su ogni pezzo di una partizione che contiene un punto di $C$ al suo interno.
5. I pezzi che non contengono punti di $C$ stanno in intervalli rimossi, quindi la loro lunghezza totale è al massimo $\tfrac12$. Deduci che $U(V', P) - L(V', P)$ è almeno circa $\tfrac12$ per ogni partizione $P$, dunque $V'$ non è integrabile. Confronta con il @rem:ri-lebesgue.
:::

## Parliamone

- La prima forma dice che la derivazione annulla l'integrazione, e la seconda che l'integrazione annulla la derivazione. Discuti con un compagno o una compagna quale delle due affermazioni richieda quale ipotesi, e perché le due non siano lo stesso teorema.
- Spiega a un amico, con la @fig:ftc-strip, perché la derivata dell'area sotto un grafico è l'altezza del grafico. Poi spiega con la @fig:ftc-chain cosa succede in un salto.
- Nella dimostrazione del @thm:ftc-second, il teorema di Lagrange sceglie un punto in ogni pezzo. Discuti perché ciò produce un'uguaglianza esatta e non un'approssimazione, e dove la dimostrazione usa che $G'$ è integrabile.
- A scuola si scrive $\int \frac{dx}{x} = \ln|x| + C$. Discuti con il @pit:ftc-not-an-interval che cosa nasconde questa formula, e perché l'@eq:ftc-log fa partire l'integrale da 1.
- Un piccolo progetto: scrivi un programma che calcoli le somme inferiori e superiori di $1/t$ su $[1, x]$ per molti valori di $x$ e rappresenti il punto medio tra le due somme in funzione di $x$. Poi fai verificare al programma la regola $\ell(ab) = \ell(a) + \ell(b)$ su una griglia di valori. Quanto piccola deve essere la differenza perché la verifica funzioni a sei cifre?
