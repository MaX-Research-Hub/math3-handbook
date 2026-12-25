---
title: Limiti uniformi di funzioni continue
source: content/N1-calculus/14-function-series/03-fs-continuity.md
source_hash: "f411c611"
translator: agent
reviewed_by: ""
---

Le potenze $x^n$ sono continue su $[0, 1]$ e il loro limite puntuale no. Per l'@ex:fs-uniform la convergenza non è uniforme. Non è un caso: un limite uniforme non può presentare un salto, perché vicino al salto le $f_n$ dovrebbero seguirlo, e le $f_n$ sono continue.

::: theorem thm:uniform-limit-continuous (Limiti uniformi di funzioni continue)
Sia $f_n \to f$ uniformemente su $D$ e sia ogni $f_n$ continua in un punto $a \in D$. Allora $f$ è continua in $a$. In particolare, un limite uniforme di funzioni continue su $D$ è continuo su $D$.
:::

::: proof
Sia $\varepsilon > 0$. Scegliamo $n$ tale che $|f_n(x) - f(x)| < \varepsilon/3$ per ogni $x \in D$. Poiché $f_n$ è continua in $a$ (@def:continuous-at), esiste $\delta > 0$ tale che $|f_n(x) - f_n(a)| < \varepsilon/3$ per ogni $x \in D$ con $|x - a| < \delta$. Per tali $x$,
$$ |f(x) - f(a)| \le |f(x) - f_n(x)| + |f_n(x) - f_n(a)| + |f_n(a) - f(a)| < \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} + \tfrac{\varepsilon}{3} = \varepsilon . $$
:::

::: lean thm:uniform-limit-continuous
:::

La dimostrazione usa una funzione $f_n$ che è vicina a $f$ in $x$ e in $a$ contemporaneamente. La convergenza puntuale fornisce un $n$ per $x$ e forse un altro $n$ per $a$, e il passo non funziona. Nel linguaggio dell'@eq:fs-two-orders, la convergenza uniforme ci permette di scambiare $\lim_{x \to a}$ e $\lim_{n \to \infty}$: entrambi gli ordini danno $f(a)$.

::: corollary cor:fs-jump-not-uniform (Come riconoscere che la convergenza non è uniforme)
Se delle funzioni continue $f_n$ su $D$ convergono puntualmente a una funzione non continua su $D$, allora la convergenza non è uniforme.
:::

::: proof
Se fosse uniforme, il limite sarebbe continuo per il @thm:uniform-limit-continuous.
:::

Ad esempio, $f_n(x) = 1/(1 + nx^2)$ su $[-1, 1]$ tende a 1 in 0 e a 0 altrove, quindi la convergenza non è uniforme. L'inverso del corollario è falso. Le gobbe $h_n$ dell'@ex:fs-uniform sono continue con limite continuo 0, e la convergenza non è uniforme.

Una condizione aggiuntiva dà l'enunciato inverso su un intervallo chiuso e limitato: la successione deve essere monotona in ogni punto. Ad esempio, definiamo i polinomi mediante
$$ p_0(x) = 0 , \qquad p_{n+1}(x) = p_n(x) + \tfrac12\big(x - p_n(x)^2\big) . $$ {#eq:fs-sqrt-iteration}
Quindi $p_1(x) = x/2$ e $p_2(x) = x - x^2/8$. Affermiamo che $0 \le p_n(x) \le p_{n+1}(x) \le \sqrt x$ per $x \in [0, 1]$. Supponiamo $0 \le p_n(x) \le \sqrt x$. Allora $x - p_n(x)^2 \ge 0$, quindi $p_{n+1}(x) \ge p_n(x)$, e
$$ \sqrt x - p_{n+1}(x) = \big(\sqrt x - p_n(x)\big)\Big(1 - \tfrac12\big(\sqrt x + p_n(x)\big)\Big) \ge 0 , $$
poiché $\sqrt x + p_n(x) \le 2$. L'induzione a partire da $p_0 = 0$ dimostra l'affermazione. In ogni $x$ la successione cresce ed è limitata, quindi ha un limite $L \ge 0$ per il @thm:monotone-convergence, e l'@eq:fs-sqrt-iteration dà $L = L + \tfrac12(x - L^2)$, quindi $L = \sqrt x$. La convergenza è monotona e il limite $\sqrt x$ è continuo. La @fig:fs-dini lo mostra, insieme alle gobbe $h_n$, che non sono monotone in $n$.

::: figure fig:fs-dini {fig=n1-dini width=1}
(a) I polinomi $p_1$, $p_2$, $p_4$ e $p_8$ dell'@eq:fs-sqrt-iteration sotto $\sqrt x$ (grigio pieno). In ogni punto crescono con $n$. Gli errori massimi su $[0, 1]$ sono $0.5$, $0.2590$, $0.1336$ e $0.0681$, quindi la convergenza è uniforme. (b) Le gobbe $h_n(x) = nx/(1 + n^2x^2)$ per $n = 2$, $5$ e $20$. Ognuna ha la vetta $\tfrac12$ in $1/n$. Tendono a 0 in ogni punto, ma non in modo monotono e non uniformemente.
:::

::: proposition prop:fs-dini (Teorema di Dini)
Siano $f_n$ e $f$ continue su $[a, b]$, con $f_n(x) \le f_{n+1}(x)$ per ogni $n$ e ogni $x \in [a, b]$, e $f_n \to f$ puntualmente su $[a, b]$. Allora $f_n \to f$ uniformemente su $[a, b]$. Lo stesso vale se $f_n(x) \ge f_{n+1}(x)$ per ogni $n$ e $x$.
:::

::: proof
Poniamo $g_n = f - f_n$. Ogni $g_n$ è continua, $g_n \ge g_{n+1}$ e $g_n(x) \to 0$ in ogni $x$. Inoltre $g_n \ge 0$: per $m \ge n$ si ha $f_n(x) \le f_m(x)$, e con la @prop:limit-preserves-le facendo tendere $m \to \infty$ si ottiene $f_n(x) \le f(x)$. Per il @thm:extreme-value ogni $g_n$ ha un massimo $M_n = \lVert g_n \rVert$ in un punto $x_n \in [a, b]$. La successione $(M_n)$ decresce, poiché $g_{n+1} \le g_n$, ed è limitata inferiormente da 0. Supponiamo che $M_n \not\to 0$. Allora esiste $\varepsilon > 0$ tale che $M_n \ge \varepsilon$ per ogni $n$. Per il @thm:bolzano-weierstrass una sottosuccessione $(x_{n_k})$ converge a un punto $c$, e $c \in [a, b]$ per la @prop:limit-preserves-le. Fissiamo $m$. Per ogni $k$ con $n_k \ge m$,
$$ g_m(x_{n_k}) \ge g_{n_k}(x_{n_k}) = M_{n_k} \ge \varepsilon . $$
Facendo tendere $k \to \infty$: poiché $g_m$ è continua, $g_m(x_{n_k}) \to g_m(c)$ per il @cor:cont-sequential, quindi $g_m(c) \ge \varepsilon$. Ciò vale per ogni $m$, in contradizione con $g_m(c) \to 0$. Quindi $M_n \to 0$ e la convergenza è uniforme per la @prop:fs-uniform-norm. Per una successione decrescente, applichiamo il risultato a $-f_n$.
:::

Quindi $p_n \to \sqrt x$ uniformemente su $[0, 1]$. Una conseguenza ci servirà più avanti. Per $t \in [-1, 1]$ si ha $t^2 \in [0, 1]$, quindi i polinomi $q_n(t) = p_n(t^2)$ soddisfano $\lVert q_n - |t| \rVert_{[-1, 1]} = \lVert p_n - \sqrt x \rVert_{[0, 1]} \to 0$. La funzione $|t|$, che ha un punto angoloso, è limite uniforme di polinomi. La @sec:fs-approximation dimostra questo fatto per ogni funzione continua.

::: pitfall pit:fs-dini-hypotheses
Ogni ipotesi della @prop:fs-dini è necessaria. Le potenze $x^n$ su $[0, 1]$ decrescono in ogni punto, ma il limite non è continuo. Su $[0, 1)$ le stesse potenze decrescono verso il limite continuo 0, ma l'intervallo non è chiuso e la convergenza non è uniforme. Le gobbe $h_n$ su $[0, 1]$ hanno un limite continuo su un intervallo chiuso, ma non sono monotone in $n$: $h_5(0.1) > h_2(0.1)$ e $h_5(0.5) < h_2(0.5)$.
:::

::: check chk:fs-continuity
1. Una successione di funzioni continue su $[0, 1]$ può convergere uniformemente alla funzione che vale 0 su $[0, \tfrac12)$ e 1 su $[\tfrac12, 1]$?
2. $\dfrac{x^n}{1 + x^n}$ converge uniformemente su $[0, 1]$?
3. Dimostra con la @prop:fs-dini che $f_n(x) = x/n$ tende a 0 uniformemente su $[0, 1]$, e calcola $\lVert f_n \rVert_{[0, 1]}$.
:::
