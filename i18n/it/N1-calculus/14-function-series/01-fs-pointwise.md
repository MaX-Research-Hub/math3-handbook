---
title: Convergenza puntuale e che cosa si perde
source: content/N1-calculus/14-function-series/01-fs-pointwise.md
source_hash: "04198a6d"
translator: agent
reviewed_by: ""
---

Le somme parziali della serie geometrica sono i polinomi $s_n(x) = 1 + x + \cdots + x^{n-1}$. Per la @prop:ser-geometric, per ogni $x$ fisso con $|x| < 1$ i numeri $s_n(x)$ tendono a $1/(1 - x)$. Abbiamo quindi una successione di funzioni $s_1, s_2, s_3, \dots$, e in ogni punto di $(-1, 1)$ i loro valori formano una successione di numeri convergente. La prima definizione chiede esattamente questo.

::: definition def:pointwise-convergence (Convergenza puntuale)
Sia $D \subseteq \mathbb{R}$ e siano $f_n : D \to \mathbb{R}$ per $n = 1, 2, 3, \dots$ e $f : D \to \mathbb{R}$ funzioni. La successione $(f_n)$ **converge puntualmente** a $f$ su $D$ quando $f_n(x) \to f(x)$ per ogni $x \in D$. Scritta con la @def:sequence-limit: per ogni $x \in D$ e ogni $\varepsilon > 0$ esiste un $N$ tale che
$$ |f_n(x) - f(x)| < \varepsilon \quad\text{per ogni } n \ge N . $$ {#eq:fs-pointwise}
Allora $f$ è il limite puntuale di $(f_n)$ e scriviamo $f_n \to f$ su $D$.
:::

L'$N$ nell'@eq:fs-pointwise può dipendere da $\varepsilon$ e da $x$. Il limite puntuale è unico, perché il limite di ogni successione di numeri $f_n(x)$ è unico.

::: example ex:fs-pointwise (Limiti puntuali)
1. $f_n(x) = x^n$ su $[0, 1]$. Per $0 \le x < 1$, $x^n \to 0$ per la @prop:geometric-sequence-limit, e $1^n = 1$. Quindi il limite è $f(x) = 0$ per $0 \le x < 1$ e $f(1) = 1$, la funzione della @fig:fs-xn-pointwise. L'$N$ dipende da $x$: $x^n < 0.1$ vale da $n = 4$ in poi per $x = 0.5$, da $n = 22$ in poi per $x = 0.9$ e da $n = 230$ in poi per $x = 0.99$.
2. $f_n(x) = x/n$ su $\mathbb{R}$. Per ogni $x$ fisso, $x/n \to 0$, quindi $f_n \to 0$ su $\mathbb{R}$.
3. $s_n(x) = 1 + x + \cdots + x^{n-1}$ su $(-1, 1)$. Qui $s_n \to f$ con $f(x) = 1/(1 - x)$.
:::

Un controesempio: $f_n(x) = x^n$ su $[0, 2]$ non converge puntualmente, perché $x^n \to \infty$ per $x > 1$. Su $[-1, 1]$ non converge nemmeno, perché $(-1)^n$ non ha limite. Il dominio fa parte dell'enunciato.

Le disuguaglianze in ogni punto passano al limite. Questo è l'aspetto della struttura che la convergenza puntuale conserva.

::: proposition prop:fs-pointwise-keeps (Che cosa conservano i limiti puntuali)
Siano $f_n \to f$ e $g_n \to g$ puntualmente su $D$.

1. $f_n + g_n \to f + g$ e $f_n g_n \to fg$ puntualmente su $D$.
2. Se $f_n(x) \le g_n(x)$ per ogni $n$ e ogni $x \in D$, allora $f(x) \le g(x)$ per ogni $x \in D$.
3. Se ogni $f_n$ è crescente su $D$, allora $f$ è crescente su $D$.
:::

::: proof
Fissa un $x \in D$. Il punto 1 è il @thm:limit-algebra per le successioni $(f_n(x))$ e $(g_n(x))$. Il punto 2 è la @prop:limit-preserves-le per le stesse successioni. Per il punto 3, siano $x < y$ in $D$. Allora $f_n(x) \le f_n(y)$ per ogni $n$, e il punto 2, applicato a $x$ e a $y$, dà $f(x) \le f(y)$.
:::

::: lean prop:fs-pointwise-keeps
:::

Le disuguaglianze strette non passano al limite: $x^n > 0$ per $x \in (0, 1)$ e ogni $n$, ma il limite lì è 0. Altre tre proprietà si perdono, e ogni perdita ha un esempio semplice.

La prima perdita è la continuità. Ogni $x^n$ è continua su $[0, 1]$ e il limite puntuale non è continuo in 1. La perdita riguarda l'ordine di due limiti. Prendi prima il limite in $x$ e poi quello in $n$:
$$ \lim_{n \to \infty} \lim_{x \to 1^-} x^n = \lim_{n \to \infty} 1 = 1 , \qquad \lim_{x \to 1^-} \lim_{n \to \infty} x^n = \lim_{x \to 1^-} 0 = 0 . $$ {#eq:fs-two-orders}
La continuità del limite in 1 renderebbe uguali i due risultati.

La seconda perdita è l'integrale. Per $n \ge 1$ sia $g_n$ la tenda su $[0, 1/n]$ con vertice $2n$ in $1/(2n)$:
$$ g_n(x) = \begin{cases} 4n^2 x & 0 \le x \le \tfrac{1}{2n} , \\ 4n - 4n^2 x & \tfrac{1}{2n} \le x \le \tfrac1n , \\ 0 & \tfrac1n \le x \le 1 . \end{cases} $$
Ogni $g_n$ è continua e il suo grafico delimita un triangolo di base $1/n$ e altezza $2n$, quindi $\int_0^1 g_n = 1$ nel senso della @def:riemann-integral. Ma $g_n \to 0$ puntualmente su $[0, 1]$: $g_n(0) = 0$ per ogni $n$, e per $x > 0$ si ha $g_n(x) = 0$ appena $1/n \le x$. Quindi
$$ \lim_{n \to \infty} \int_0^1 g_n = 1 \ne 0 = \int_0^1 \lim_{n \to \infty} g_n . $$
La @fig:fs-moving-bump mostra le tende e i valori in un punto.

::: figure fig:fs-moving-bump {fig=n1-moving-bump width=1}
(a) Le tende $g_1$, $g_2$ e $g_4$. Ognuna è alta il doppio e larga la metà della precedente, quindi ciascuna ha area 1. (b) I valori $g_n(0.3)$ per $n = 1, \dots, 10$: sono $1.2$, $3.2$, $1.2$ e poi 0, poiché $0.3$ sta fuori da $[0, 1/n]$ per $n \ge 4$. Gli integrali restano sulla linea tratteggiata a 1.
:::

La terza perdita è la derivata. Sia $f_n(x) = x^n/n$ su $[0, 1]$. Allora $0 \le f_n(x) \le 1/n$, quindi $f_n \to 0$. Con la derivata della @def:derivative, $f_n'(x) = x^{n-1}$. Questa tende alla funzione con un salto del primo esempio, e in $x = 1$ si ottiene $f_n'(1) = 1$ per ogni $n$, mentre la funzione limite 0 ha derivata 0. Quindi il limite delle derivate non è la derivata del limite.

::: pitfall pit:fs-n-depends-on-x
Nell'@eq:fs-pointwise l'$N$ è scelto dopo $x$. Non supporre che un solo $N$ valga per tutti gli $x$. Per $x^n$ su $[0, 1)$ e $\varepsilon = 0.1$, nessun $N$ va bene in tutti i punti: per ogni $N$ il punto $x = 0.1^{1/N}$ sta in $[0, 1)$ e ha $x^N = 0.1$. Le dimostrazioni che falliscono nelle tre perdite sopra falliscono tutte a questo passo.
:::

::: check chk:fs-pointwise
1. Trova il limite puntuale di $f_n(x) = \dfrac{nx}{1 + nx}$ su $[0, \infty)$. È continuo?
2. Trova il limite puntuale di $f_n(x) = \dfrac{1}{1 + nx^2}$ su $\mathbb{R}$.
3. Dai una successione di funzioni continue su $[0, 1]$ che tende a 0 in ogni punto e ha $\int_0^1 f_n = n$ per ogni $n$.
:::
