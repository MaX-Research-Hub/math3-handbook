---
title: Esercizi
source: content/N1-calculus/01-real-numbers/exercises.md
source_hash: "7b16580c"
translator: agent
reviewed_by: ""
---

::: exercise exr:reals-abs-inequalities {level=1}
Scrivi l'insieme dei reali $x$ che soddisfano ciascuna disuguaglianza come intervallo o unione di intervalli.

1. $\lvert x + 1 \rvert < 3$.
2. $\lvert 3x - 2 \rvert \ge 4$.
3. $\lvert x \rvert < \lvert x - 4 \rvert$.
4. $\lvert x - 1 \rvert + \lvert x + 2 \rvert \le 5$.
:::

::: exercise exr:reals-sup-inf-sets {level=1}
Trova l'estremo superiore e l'estremo inferiore di ciascun insieme, se esistono, e di' se sono massimo o minimo.

1. $\{ 1/n : n = 1, 2, 3, \dots \}$.
2. $\{ (n - 1)/(n + 1) : n = 1, 2, 3, \dots \}$.
3. $\{ x \in \mathbb{R} : x^2 < 3x \}$.
4. $\{ (-1)^n (1 - 1/n) : n = 1, 2, 3, \dots \}$.
5. $\{ x \in \mathbb{Q} : x^3 < 8 \}$.
:::

::: exercise exr:reals-order-axioms {level=1}
Dimostra ciascun enunciato a partire dagli assiomi della @def:reals-ordered-field e dalle regole della @prop:reals-order-rules. Indica la regola che usi a ogni passo.

1. Se $0 < x < 1$, allora $0 < x^2 < x$.
2. Se $x < y$, allora $x < (x + y)/2 < y$.
3. Se $x \ge 0$, $y \ge 0$ e $x^2 < y^2$, allora $x < y$.
:::

::: exercise exr:reals-floor {level=1}
1. Calcola $\lfloor 3.99 \rfloor$, $\lfloor -3.01 \rfloor$, $\lfloor 100/7 \rfloor$ e $\lfloor -100/7 \rfloor$.
2. Dimostra che $\lfloor x + n \rfloor = \lfloor x \rfloor + n$ per ogni numero reale $x$ e ogni intero $n$.
3. Trova reali $x$ e $y$ tali che $\lfloor x + y \rfloor \neq \lfloor x \rfloor + \lfloor y \rfloor$.
:::

::: exercise exr:reals-sup-sum {level=2}
Per insiemi non vuoti $A$ e $B$ di numeri reali, poni $A + B = \{ a + b : a \in A, b \in B \}$. Dimostra che se $A$ e $B$ sono limitati superiormente, allora $\sup (A + B) = \sup A + \sup B$.
:::

::: exercise exr:reals-irrationals-dense {level=2}
Dimostra che i numeri irrazionali sono densi in $\mathbb{R}$: per ogni coppia di reali $x < y$ esiste un irrazionale $z$ con $x < z < y$. Usa il @thm:reals-rationals-dense con i numeri $x/\sqrt{2}$ e $y/\sqrt{2}$.
:::

::: exercise exr:reals-reverse-triangle {level=2}
Dimostra che $\bigl\lvert \lvert x \rvert - \lvert y \rvert \bigr\rvert \le \lvert x - y \rvert$ per ogni $x$ e $y$ reali. Dai un esempio in cui la disuguaglianza è stretta, e di' a parole quando vale l'uguaglianza.
:::

::: exercise exr:reals-sup-scaled {level=2}
Sia $A$ un insieme non vuoto e limitato superiormente di numeri reali e sia $c$ un numero reale. Poni $cA = \{ ca : a \in A \}$. Dimostra che $\sup (cA) = c \sup A$ quando $c > 0$, e $\sup (cA) = c \inf A$ quando $c < 0$.
:::

::: exercise exr:reals-epsilon-room {level=2}
1. Siano $x$ e $y$ reali e supponi che $x \le y + \varepsilon$ per ogni $\varepsilon > 0$. Dimostra che $x \le y$.
2. Deduci che se $\lvert x - y \rvert < \varepsilon$ per ogni $\varepsilon > 0$, allora $x = y$.
3. Il primo enunciato è vero in $\mathbb{Q}$, con $x$, $y$ e $\varepsilon$ razionali?
:::

::: exercise exr:reals-complex-not-ordered {level=2}
Dimostra che il campo $\mathbb{C}$ dei numeri complessi non ammette un ordine che soddisfi le regole da O1 a O4. Usa il punto 3 della @prop:reals-order-rules con il numero $i$.
:::

::: exercise exr:reals-interval-uncountable {level=2}
Sia $a < b$. Dimostra che gli intervalli $[a, b]$ e $(a, b)$ sono non numerabili. Usa l'applicazione $t \mapsto a + (b - a)t$ e il @thm:reals-uncountable.
:::

::: exercise exr:reals-sqrt-digits {level=2 compute=true}
1. Usa la funzione Go `SqrtBisect` della @sec:real-roots, oppure un programma tuo che usa razionali esatti, per calcolare $\sqrt{2}$ con 30 cifre decimali. Quanti passi da $[1, 2]$ servono, secondo la stima $(b - a)/2^k$?
2. Cambia la condizione $m^2 < x$ in $m^3 < x$ e calcola la radice cubica di 2 con 20 cifre.
3. Stampa il numero di cifre del denominatore dell'estremo sinistro dopo 10, 50 e 100 passi. Come cresce?
:::

::: exercise exr:reals-bisection-proof {level=3}
Sia $x > 0$ e siano $[a_k, b_k]$ gli intervalli dell'@alg:reals-bisection-sqrt, partendo da $a_0 = 0$ e $b_0 = 1 + x$. Sia $y$ il punto comune che fornisce la @prop:reals-nested-intervals. Dimostra che $y^2 = x$, senza usare il @thm:reals-nth-root. Stima prima $b_k^2 - a_k^2$.
:::

::: exercise exr:reals-nested-implies-complete {level=3}
Sia $F$ un campo ordinato con la proprietà archimedea: per ogni $x \in F$ esiste un naturale $n$ tale che $n > x$. Supponiamo che in $F$ ogni catena di intervalli chiusi e limitati incapsulati abbia un punto comune. Dimostra che $F$ è completo. Parti da un insieme non vuoto $A$ limitato superiormente, e dimezza più volte un intervallo $[a, b]$ dove $a$ non è un maggiorante di $A$ e $b$ lo è.
:::

::: exercise exr:reals-rational-functions {level=3}
Sia $F$ il campo delle frazioni $p(t)/q(t)$ di polinomi a coefficienti reali, con $q \neq 0$. Chiama $p/q$ positivo quando i coefficienti direttori di $p$ e $q$ hanno lo stesso segno, e poni $f < g$ quando $g - f$ è positivo.

1. Dimostra che la definizione è ben posta: il segno non cambia quando sostituisci $p/q$ con $(rp)/(rq)$.
2. Dimostra che l'ordine soddisfa le regole da O1 a O4.
3. Dimostra che $t > n$ per ogni naturale $n$, e che $\{1, 2, 3, \dots\}$ non ha estremo superiore in $F$.
:::

::: exercise exr:reals-diagonal {level=3}
Dai una seconda dimostrazione del @thm:reals-uncountable, con gli sviluppi decimali. Da una lista $x_1, x_2, \dots$ di numeri in $[0, 1)$, definisci $y = 0.d_1 d_2 d_3 \dots$ con $d_n = 5$ se la $n$-esima cifra decimale di $x_n$ non è 5, e $d_n = 4$ se lo è. Dimostra che $y$ non è nella lista. In quale punto la dimostrazione usa il fatto che $y$ non ha cifre 0 né 9?
:::

::: exercise exr:reals-unique-outline {level=3}
Siano $F$ e $G$ campi ordinati e sia $\phi : F \to G$ un'applicazione con $\phi(x + y) = \phi(x) + \phi(y)$, $\phi(xy) = \phi(x)\phi(y)$ e $\phi(1) = 1$.

1. Dimostra che $\phi(0) = 0$, $\phi(-x) = -\phi(x)$ e $\phi(x^{-1}) = \phi(x)^{-1}$ per $x \neq 0$.
2. Dimostra che $\phi(m/n) = m/n$ per tutti gli interi $m$ e $n \ge 1$, dove il $m/n$ a sinistra è l'elemento di $F$ e quello a destra è l'elemento di $G$.
3. Supponiamo che $F = G = \mathbb{R}$. Dimostra che $\phi$ preserva l'ordine, usando che $x \ge 0$ esattamente quando $x$ è un quadrato, e poi che $\phi(x) = x$ per ogni $x$.
:::

::: exercise exr:reals-dedekind {level=4 source=rudin1976}
Svolgi la costruzione di $\mathbb{R}$ mediante tagli di Dedekind della @sec:constructions-of-r. Definisci l'ordine, la somma e il prodotto dei tagli. Dimostra che i tagli formano un campo ordinato completo e che l'applicazione $r \mapsto r^*$ rispetta somme, prodotti e ordine. L'appendice di Rudin al suo primo capitolo è una guida [@rudin1976, Capitolo 1, appendice].
:::

## Parliamone

- Discuti con un compagno perché l'assioma di completezza riguarda gli insiemi e non i numeri. Quale enunciato su un singolo numero potrebbe sostituirlo, se esiste?
- Spiega a un amico perché $0.999\dots = 1$, usando gli intervalli incapsulati e senza fare calcoli con decimali infiniti.
- Discuti se un computer può memorizzare un numero reale. Che cosa memorizza `SqrtBisect` e che cosa ti dà su $\sqrt{2}$?
- Insegna a qualcuno la dimostrazione che tra due reali esiste un razionale. Fatti disegnare la griglia di passo $1/n$ per $x = 0.3$ e $y = 0.35$.
- Un piccolo progetto: leggi il saggio di Dedekind sulla continuità [@dedekind1872]. Verso la fine egli afferma che prima dei tagli nessuno aveva dimostrato che $\sqrt{2} \cdot \sqrt{3} = \sqrt{6}$. Scrivi mezza pagina su ciò che egli trovava mancante, e dimostra l'uguaglianza con il @thm:reals-nth-root.
