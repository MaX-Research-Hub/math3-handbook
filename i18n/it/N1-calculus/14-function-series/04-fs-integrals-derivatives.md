---
title: Integrali e derivate di limiti
source: content/N1-calculus/14-function-series/04-fs-integrals-derivatives.md
source_hash: "9fe46afb"
translator: agent
reviewed_by: ""
---

Le tende $g_n$ della @sec:fs-pointwise hanno integrale 1 e tendono a 0 in ogni punto. Le loro norme sono $\lVert g_n \rVert_{[0, 1]} = 2n$, quindi la convergenza è ben lontana dall'essere uniforme. Se invece la convergenza è uniforme, l'area tra i grafici di $f_n$ e $f$ è contenuta in una striscia di altezza $2\lVert f_n - f \rVert$ su $[a, b]$, quindi tende a 0. Il teorema seguente rende preciso questo fatto per le funzioni continue, il caso del @thm:continuous-integrable.

::: theorem thm:uniform-limit-integral (Integrali di limiti uniformi)
Sia $f_n$ continua su $[a, b]$ e sia $f_n \to f$ uniformemente su $[a, b]$. Allora $f$ è continua e
$$ \left| \int_a^x f_n - \int_a^x f \right| \le (b - a)\, \lVert f_n - f \rVert_{[a, b]} \quad\text{per ogni } x \in [a, b] . $$ {#eq:fs-integral-bound}
In particolare $\int_a^b f_n \to \int_a^b f$, e le funzioni $x \mapsto \int_a^x f_n$ convergono uniformemente su $[a, b]$ a $x \mapsto \int_a^x f$.
:::

::: proof
Il limite $f$ è continuo per il @thm:uniform-limit-continuous, quindi tutti gli integrali esistono per il @thm:continuous-integrable. Poniamo $\varepsilon_n = \lVert f_n - f \rVert_{[a, b]}$. Allora $-\varepsilon_n \le f_n(t) - f(t) \le \varepsilon_n$ per $t \in [a, x]$. L'integrale è lineare e conserva le disuguaglianze (@thm:integral-properties), quindi
$$ -(x - a)\varepsilon_n \le \int_a^x f_n - \int_a^x f \le (x - a)\varepsilon_n , $$
e $x - a \le b - a$ dà l'@eq:fs-integral-bound. Il membro di destra dell'@eq:fs-integral-bound non dipende da $x$ e tende a 0 per la @prop:fs-uniform-norm.
:::

::: lean thm:uniform-limit-integral
:::

::: example ex:fs-integral-limits (Limiti di integrali)
1. Con $f_n(x) = \sqrt{x^2 + 1/n^2}$ dell'@ex:fs-uniform su $[0, 1]$, il teorema dà $\int_0^1 f_n \to \int_0^1 x \,dx = \tfrac12$, con un errore al massimo $1/n$. Non serve alcuna formula per $\int_0^1 f_n$.
2. Il teorema dà una condizione sufficiente, non necessaria. Su $[0, 1]$, $\int_0^1 x^n\,dx = 1/(n + 1) \to 0 = \int_0^1 f$, dove $f$ è il limite puntuale, benché la convergenza non sia uniforme.
:::

Le derivate richiedono di più. La convergenza uniforme di $f_n$ dice che i grafici si avvicinano; non dice nulla sulle loro pendenze. La @fig:fs-uniform-not-derivative mostra $f_n(x) = \sin(nx)/n$, con $\sin$ del Capitolo 16. Poiché $|\sin| \le 1$, $\lVert f_n \rVert \le 1/n$, quindi $f_n \to 0$ uniformemente su $\mathbb{R}$. Ma $f_n'(x) = \cos(nx)$, che non ha limite nella maggior parte dei punti; in $x = 0$ vale 1 per ogni $n$, mentre il limite 0 ha derivata 0.

::: figure fig:fs-uniform-not-derivative {fig=n1-uniform-not-derivative width=1}
(a) $\sin(nx)/n$ su $[0, \pi]$ per $n = 4$ (tratteggiata) e $n = 16$, all'interno della fascia tra $-\tfrac14$ e $\tfrac14$. Quando $n$ cresce, le onde si appiattiscono e $f_n \to 0$ uniformemente. (b) Le derivate $\cos(nx)$ per gli stessi valori di $n$. Oscillano tra $-1$ e $1$ per ogni $n$ e non tendono alla derivata 0 del limite.
:::

Quindi l'ipotesi deve riguardare le derivate. Enunciamo il teorema per funzioni con derivate continue (la classe $C^1$ della @def:class-ck), dove il teorema fondamentale del calcolo dà una dimostrazione breve. L'@exr:fs-derivative-mvt elimina l'ipotesi di continuità delle derivate.

::: theorem thm:uniform-limit-derivative (Derivate di limiti)
Ogni $f_n$ abbia derivata continua su $[a, b]$, sia $f_n' \to g$ uniformemente su $[a, b]$ e sia $(f_n(c))$ convergente per un certo $c \in [a, b]$. Allora $(f_n)$ converge uniformemente su $[a, b]$ a una funzione $f$, e $f$ è derivabile su $[a, b]$ con $f' = g$.
:::

::: proof
Sia $L = \lim f_n(c)$. Per il @thm:ftc-second, $f_n(x) = f_n(c) + \int_c^x f_n'$ per $x \in [a, b]$, dove $\int_c^x = -\int_x^c$ per $x < c$. Il limite $g$ è continuo per il @thm:uniform-limit-continuous. Definiamo
$$ f(x) = L + \int_c^x g . $$
Per $x \in [a, b]$, per la disuguaglianza del @thm:uniform-limit-integral sull'intervallo tra $c$ e $x$,
$$ |f_n(x) - f(x)| \le |f_n(c) - L| + \left| \int_c^x (f_n' - g) \right| \le |f_n(c) - L| + (b - a)\lVert f_n' - g \rVert_{[a, b]} . $$
Il membro di destra non dipende da $x$ e tende a 0, quindi $f_n \to f$ uniformemente. Poiché $g$ è continua, il @thm:ftc-first dà $f'(x) = g(x)$ per $x \in [a, b]$.
:::

::: example ex:fs-derivative-limit (Un limite con derivata nota)
Sia $f_n(x) = x + \dfrac{x^2}{2} + \dfrac{x^3}{3} + \cdots + \dfrac{x^n}{n}$ su $[-\tfrac12, \tfrac12]$. Allora $f_n(0) = 0$ e $f_n'(x) = 1 + x + \cdots + x^{n-1}$. Per $|x| \le \tfrac12$,
$$ \left| f_n'(x) - \frac{1}{1 - x} \right| = \frac{|x|^n}{1 - x} \le \frac{2^{-n}}{1/2} = 2^{1-n} , $$
quindi $f_n' \to 1/(1 - x)$ uniformemente. Per il @thm:uniform-limit-derivative, $f_n$ converge uniformemente a una funzione $f$ con $f(0) = 0$ e $f'(x) = 1/(1 - x)$. Nel Capitolo 16 si vede che $f(x)$ è $-\ln(1 - x)$.
:::

::: pitfall pit:fs-smooth-to-corner
Un limite uniforme di funzioni derivabili può non essere derivabile. Le funzioni $\sqrt{x^2 + 1/n^2}$ dell'@ex:fs-uniform hanno derivate in tutti i punti e convergono uniformemente a $|x|$, che non è derivabile in 0. Le loro derivate $x/\sqrt{x^2 + 1/n^2}$ tendono a $-1$ per $x < 0$, a 0 in 0 e a 1 per $x > 0$, un limite con un salto, quindi non possono convergere uniformemente. Il @thm:uniform-limit-derivative non si applica e la sua conclusione non vale.
:::

::: check chk:fs-integrals-derivatives
1. Dimostra che $\dfrac{x}{1 + x^n} \to x$ uniformemente su $[0, \tfrac12]$ e calcola $\lim_n \int_0^{1/2} \dfrac{x}{1 + x^n}\,dx$.
2. Sia $f_n(x) = x^n/n$ su $[0, 1]$. $f_n$ converge uniformemente? Le derivate $f_n'$ convergono uniformemente?
3. Nella dimostrazione del @thm:uniform-limit-derivative, dove si usa che $(f_n(c))$ converge? Fai un esempio che mostri che questa ipotesi è necessaria.
:::
