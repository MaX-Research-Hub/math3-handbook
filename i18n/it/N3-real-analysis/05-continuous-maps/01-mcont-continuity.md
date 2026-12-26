---
title: Continuità in un punto
source: content/N3-real-analysis/05-continuous-maps/01-mcont-continuity.md
source_hash: "170c74a5"
translator: agent
reviewed_by: ""
---

In questo capitolo, $X$ e $Y$ sono spazi metrici con le metriche $d_X$ e $d_Y$. Scriviamo $d$ per entrambe quando non può sorgere confusione. Un'applicazione $f \colon X \to Y$ associa un punto di $Y$ a ogni punto di $X$.

::: definition def:mcont-continuous (Applicazione continua)
Un'applicazione $f \colon X \to Y$ è continua nel punto $x \in X$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ d_Y(f(x'), f(x)) < \varepsilon \quad \text{per ogni } x' \in X \text{ con } d_X(x', x) < \delta . $$
L'applicazione $f$ è una **applicazione continua** quando è continua in ogni punto di $X$.
:::

::: lean def:mcont-continuous
:::

Nel linguaggio delle palle, $f$ è continua in $x$ quando ogni palla $B(f(x), \varepsilon)$ contiene l'immagine $f(B(x, \delta))$ di una palla centrata in $x$. Per una funzione su un insieme di numeri reali con la distanza $|x - y|$, questa è la definizione di N1 (@def:continuous-at). Il numero $\delta$ può dipendere da $\varepsilon$ e dal punto $x$.

La continuità in $x$ riguarda solo i punti vicini a $x$. Quindi quando $x$ è un punto isolato di $X$ (@def:mtop-isolated-point), ogni applicazione su $X$ è continua in $x$: una palla $B(x, \delta)$ che contiene solo $x$ va bene per ogni $\varepsilon$. In particolare, ogni applicazione da uno spazio con la metrica discreta è continua. Ogni applicazione costante è continua, e così pure l'applicazione identità di $X$.

## La forma sequenziale

In N1, una funzione è continua in $x$ esattamente quando manda ogni successione che converge a $x$ in una successione che converge a $f(x)$ (@cor:cont-sequential). La dimostrazione usa solo le distanze, quindi si generalizza.

::: proposition prop:mcont-sequential (Continuità tramite successioni)
Un'applicazione $f \colon X \to Y$ è continua in $x \in X$ esattamente quando $f(x_n) \to f(x)$ per ogni successione $(x_n)$ di $X$ con $x_n \to x$.
:::

::: proof
Supponiamo che $f$ sia continua in $x$, sia $x_n \to x$ e sia $\varepsilon > 0$. Scegliamo $\delta$ come nella @def:mcont-continuous, e poi $N$ tale che $d(x_n, x) < \delta$ per $n \ge N$. Per $n \ge N$ si ha $d(f(x_n), f(x)) < \varepsilon$. Quindi $f(x_n) \to f(x)$.

Viceversa, supponiamo che $f$ non sia continua in $x$. Allora esiste un $\varepsilon > 0$ per cui non esiste alcun $\delta$. Quindi per ogni $n$ il numero $\delta = 1/n$ non funziona, ed esiste un punto $x_n$ con $d(x_n, x) < 1/n$ e $d(f(x_n), f(x)) \ge \varepsilon$. La successione $(x_n)$ converge a $x$, mentre $(f(x_n))$ non converge a $f(x)$.
:::

::: lean prop:mcont-sequential
:::

La forma sequenziale rende brevi le regole per combinare applicazioni continue.

::: proposition prop:mcont-composition (Composizioni e combinazioni)
1. Sia $f \colon X \to Y$ continua in $x$ e sia $g \colon Y \to Z$ continua in $f(x)$, dove $Z$ è uno spazio metrico. Allora $g \circ f$ è continua in $x$. Quindi la composizione di due applicazioni continue è continua.
2. Siano $f, g \colon X \to \mathbb{R}$ continue in $x$. Allora $f + g$, $fg$, $\max(f, g)$ e $\min(f, g)$ sono continue in $x$, e così pure $f/g$ quando $g$ non si annulla.
:::

::: proof
1. Sia $x_n \to x$. Allora $f(x_n) \to f(x)$ per la @prop:mcont-sequential, e quindi $g(f(x_n)) \to g(f(x))$, ancora per la @prop:mcont-sequential.
2. Sia $x_n \to x$. Allora $f(x_n) \to f(x)$ e $g(x_n) \to g(x)$, e le regole sui limiti per successioni reali danno i limiti di $f(x_n) + g(x_n)$, $f(x_n) g(x_n)$ e $f(x_n)/g(x_n)$. Per il massimo usiamo $\max(a, b) = \tfrac12 (a + b + |a - b|)$ e la continuità del valore assoluto.
:::

::: lean prop:mcont-composition
:::

## Esempi

I primi esempi derivano dalla metrica stessa. Ciascuno soddisfa una disuguaglianza della forma $d(f(x), f(y)) \le L\, d(x, y)$. Un'applicazione di questo tipo è continua, con $\delta = \varepsilon / L$ in ogni punto. La @sec:mcont-uniform chiama queste applicazioni applicazioni lipschitziane.

::: example ex:mcont-distance (Distanze)
Sia $A$ un sottoinsieme non vuoto di $X$. L'applicazione $x \mapsto d(x, A)$ da $X$ a $\mathbb{R}$ è continua, poiché $|d(x, A) - d(y, A)| \le d(x, y)$ per la @prop:ms-distance-to-set-lipschitz. Per $A = \{ p \}$, l'applicazione $x \mapsto d(x, p)$ è continua. Quindi la palla aperta $B(p, r)$ e la palla chiusa sono gli insiemi in cui una funzione continua è rispettivamente minore di $r$ e al più $r$.
:::

::: example ex:mcont-coordinates (Coordinate e applicazioni in $\mathbb{R}^m$)
L'applicazione coordinata $x \mapsto x_j$ da $\mathbb{R}^m$ a $\mathbb{R}$ è continua, poiché $|x_j - y_j| \le d_2(x, y)$. Con la @prop:mcont-composition, ogni polinomio in $x_1, \dots, x_m$ è una funzione continua su $\mathbb{R}^m$, e ogni rapporto di polinomi è continuo lontano dagli zeri del denominatore. Un'applicazione $f = (f_1, \dots, f_m)$ da $X$ a $\mathbb{R}^m$ è continua esattamente quando ogni $f_j$ è continua. Un verso si ottiene componendo con le applicazioni coordinate, e l'altra segue da $d_2(f(x), f(y)) \le \sum_j |f_j(x) - f_j(y)|$.
:::

I due esempi successivi riguardano applicazioni sullo spazio $C[a, b]$ delle funzioni continue su $[a, b]$. I suoi punti sono funzioni, e ogni applicazione qui sotto associa un numero a una funzione. Il Capitolo 1 ha dato a questo spazio due metriche: la distanza uniforme $d_\infty$ e la distanza integrale $d_1$ (@thm:ms-uniform-distance, @prop:ms-l1-distance e l'@eq:ms-l1-uniform).

::: example ex:mcont-evaluation (Valutazione in un punto)
Fissiamo $t \in [a, b]$ e poniamo $e_t(f) = f(t)$ per $f \in C[a, b]$. Per la distanza uniforme, $|e_t(f) - e_t(g)| = |f(t) - g(t)| \le d_\infty(f, g)$, quindi $e_t$ è continua.

Per la distanza integrale $d_1$, l'applicazione $e_t$ non è continua in nessun punto. Sia $g_n$ la funzione a tenda con $g_n(t) = 1$ che cala linearmente a $0$ in $t \pm 1/n$ e vale $0$ all'esterno. Allora $d_1(g_n, 0) \le 1/n$, quindi $g_n \to 0$ rispetto a $d_1$, mentre $e_t(g_n) = 1$ per ogni $n$. Quindi $e_t$ non è continua in $0$, e aggiungere una funzione fissiamo $f$ a ogni $g_n$ mostra lo stesso in $f$.
:::

Quindi la stessa applicazione può essere continua rispetto a una metrica e non rispetto a un'altra. Un valore piccolo di $d_1(f, g)$ consente un picco alto e stretto di $f - g$, e la valutazione in $t$ vede il picco.

::: example ex:mcont-integral (L'integrale)
Sia $I(f) = \int_a^b f(t)\, dt$ per $f \in C[a, b]$. Allora
$$ |I(f) - I(g)| \le \int_a^b |f(t) - g(t)|\, dt = d_1(f, g) \le (b - a)\, d_\infty(f, g) . $$
Quindi $I$ è continua per entrambe le metriche. La continuità dell'integrale per $d_\infty$ è una versione del teorema di N1 sull'integrale di un limite uniforme (@thm:uniform-limit-integral).
:::

::: check chk:mcont-continuity
1. Dimostra che l'applicazione $(x, y) \mapsto x^2 y - \sin(xy)$ da $\mathbb{R}^2$ a $\mathbb{R}$ è continua.
2. Sia $f(x) = 1$ per $x \ge 0$ e $f(x) = 0$ per $x < 0$. Trova una successione $x_n \to 0$ con $f(x_n) \not\to f(0)$. La restrizione di $f$ a $\mathbb{Z}$ è continua?
3. Dimostra che l'applicazione $f \mapsto \max_{[a, b]} f$ da $C[a, b]$ con $d_\infty$ a $\mathbb{R}$ è continua.
:::
