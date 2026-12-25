---
title: La funzione gamma, il prodotto di Wallis e la formula di Stirling
source: content/N1-calculus/12-techniques/07-tech-gamma-stirling.md
source_hash: "4f9a224e"
translator: agent
reviewed_by: ""
---

Il fattoriale $n! = 1 \cdot 2 \cdots n$ è definito per interi. Esiste un valore naturale per $(\tfrac12)!$? Eulero rispose con un integrale improprio.

## La funzione gamma

::: definition def:gamma-function (Funzione gamma)
Per un reale $x > 0$, la **funzione gamma** è
$$ \Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt . $$ {#eq:tech-gamma}
:::

L'integrale è improprio a entrambi gli estremi quando $x < 1$, e a $\infty$ per ogni $x$. Converge per ogni $x > 0$. Lo spezziamo in 1, come nella @def:improper-converges. Su $(0, 1]$, $0 < t^{x-1} e^{-t} \le t^{x-1}$, e $\int_0^1 t^{x-1} \, dt$ converge per $x > 0$ per la parte 2 dell'@ex:tech-power-integrals con $p = 1 - x < 1$. Su $[1, \infty)$, prendi un intero $n \ge x + 1$. Allora $t^{x+1} \le t^n$ per $t \ge 1$, e $t^n e^{-t} \to 0$ per $t \to \infty$ per la @prop:exp-dominates-polynomials. Esiste quindi un $t_0$ tale che $t^{x+1} e^{-t} \le 1$ per $t \ge t_0$, cioè $t^{x-1} e^{-t} \le t^{-2}$. L'integrale su $[t_0, \infty)$ converge per confronto con $t^{-2}$, mentre l'integrale su $[1, t_0]$ è un integrale ordinario di una funzione continua.

::: proposition prop:gamma-factorial (La funzione gamma estende il fattoriale)
$\Gamma(1) = 1$, e $\Gamma(n + 1) = n \, \Gamma(n)$ per ogni intero $n \ge 1$. Quindi $\Gamma(n + 1) = n!$ per ogni intero $n \ge 0$.
:::

::: proof
$\Gamma(1) = \int_0^\infty e^{-t} \, dt = 1$ per l'@ex:tech-exponential-tail. Sia $n \ge 1$. L'integranda $t^n e^{-t}$ è continua su $[0, \infty)$, quindi l'integrale è improprio solo in $\infty$. Integra per parti su $[0, b]$, con $f(t) = t^n$ e $g(t) = -e^{-t}$:
$$ \int_0^b t^n e^{-t} \, dt = \big[ -t^n e^{-t} \big]_0^b + n \int_0^b t^{n-1} e^{-t} \, dt = -b^n e^{-b} + n \int_0^b t^{n-1} e^{-t} \, dt . $$
Per $b \to \infty$, $b^n e^{-b} \to 0$ per la @prop:exp-dominates-polynomials, e gli integrali tendono a $\Gamma(n + 1)$ e a $\Gamma(n)$. Per $n = 1$ l'ultimo integrale è $\int_0^b e^{-t} \, dt$, e il limite è di nuovo $\Gamma(1)$. Quindi $\Gamma(n + 1) = n \, \Gamma(n)$, e l'induzione da $\Gamma(1) = 1 = 0!$ dà $\Gamma(n + 1) = n!$.
:::

::: lean prop:gamma-factorial
:::

La stessa integrazione per parti su $[c, b]$ dà $\Gamma(x + 1) = x \, \Gamma(x)$ per ogni numero reale $x > 0$ (@exr:tech-gamma-recursion). La @fig:tech-gamma mostra il grafico, che passa per i fattoriali.

::: figure fig:tech-gamma {fig=n1-gamma width=0.9}
La funzione gamma su $(0, 4.2]$. Passa per i punti $(n, (n - 1)!)$: $(1, 1)$, $(2, 1)$, $(3, 2)$ e $(4, 6)$, e poi cresce rapidamente, con $\Gamma(5) = 24$. Il suo valore minimo su $(0, \infty)$ è circa $0.8856$, vicino a $x \approx 1.4616$. In $x = \tfrac12$ assume il valore $\sqrt \pi \approx 1.7725$, e $\Gamma(x) \to \infty$ per $x \to 0^+$.
:::

::: example ex:tech-gamma-half (Il valore in un mezzo)
In $\Gamma(\tfrac12) = \int_0^\infty t^{-1/2} e^{-t} \, dt$, sostituisci $t = u^2$ su $[c, b]$ con $0 < c < b$ (@thm:substitution con $g(u) = u^2$, $g'(u) = 2u$):
$$ \int_{c}^{b} t^{-1/2} e^{-t} \, dt = \int_{\sqrt c}^{\sqrt b} \frac{1}{u} e^{-u^2} \cdot 2u \, du = 2 \int_{\sqrt c}^{\sqrt b} e^{-u^2} \, du . $$
Per $c \to 0^+$ e $b \to \infty$, il secondo membro tende a $2 \cdot \frac{\sqrt \pi}{2}$ per il @thm:gaussian-integral. Quindi $\Gamma(\tfrac12) = \sqrt \pi$ e, con la formula ricorsiva, $(\tfrac12)! = \Gamma(\tfrac32) = \tfrac12 \sqrt \pi \approx 0.8862$.
:::

## Il prodotto di Wallis

Per $n \ge 0$ sia
$$ W_n = \int_0^{\pi/2} \sin^n x \, dx . $$
Allora $W_0 = \pi/2$ e $W_1 = [-\cos x]_0^{\pi/2} = 1$. Per $n \ge 2$, integra $\sin^{n-1} x \cdot \sin x$ per parti, con $g = -\cos$:
$$ W_n = \big[ -\sin^{n-1} x \cos x \big]_0^{\pi/2} + (n - 1) \int_0^{\pi/2} \sin^{n-2} x \cos^2 x \, dx = (n - 1)(W_{n-2} - W_n) , $$
poiché $\cos^2 = 1 - \sin^2$ e il termine agli estremi è 0. Quindi $n W_n = (n - 1) W_{n-2}$, e
$$ W_{2n} = \frac\pi2 \cdot \frac{1 \cdot 3 \cdots (2n - 1)}{2 \cdot 4 \cdots (2n)} , \qquad W_{2n+1} = \frac{2 \cdot 4 \cdots (2n)}{3 \cdot 5 \cdots (2n + 1)} . $$ {#eq:tech-wallis-integrals}
Quelli con indice dispari sono gli integrali $I_n = \int_0^1 (1 - x^2)^n \, dx$ dell'@ex:ftc-parts-recursion. La sostituzione $x = \cos \theta$ mostra che $I_n = W_{2n+1}$, e la formula dell'@exr:ftc-wallis-integrals dà lo stesso risultato. Il numero $\pi$ compare solo in quelli con indice pari. Confrontando i due tipi si ottiene un prodotto per $\pi$.

::: theorem thm:wallis-product (Prodotto di Wallis)
$$ \lim_{n \to \infty} \prod_{k=1}^{n} \frac{2k}{2k - 1} \cdot \frac{2k}{2k + 1} = \frac\pi2 , \qquad\text{cioè}\qquad \frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdot \frac65 \cdot \frac67 \cdots = \frac\pi2 . $$ {#eq:tech-wallis-product}
:::

::: proof
Su $[0, \pi/2]$ si ha $0 \le \sin x \le 1$, quindi $\sin^{n+1} x \le \sin^n x$, e $W_{n+1} \le W_n$ per la proprietà del confronto del @thm:integral-properties. Quindi $W_{2n+1} \le W_{2n} \le W_{2n-1}$. Dividiamo per $W_{2n+1} > 0$ e usiamo $W_{2n-1}/W_{2n+1} = (2n + 1)/(2n)$:
$$ 1 \le \frac{W_{2n}}{W_{2n+1}} \le \frac{2n + 1}{2n} . $$
Quindi $W_{2n}/W_{2n+1} \to 1$ per il teorema del confronto. Per l'@eq:tech-wallis-integrals, $W_{2n}/W_{2n+1} = \frac\pi2 / P_n$, dove $P_n$ è il prodotto dell'@eq:tech-wallis-product fino a $k = n$. Quindi $P_n \to \pi/2$.
:::

Il prodotto converge lentamente. La dimostrazione dà $P_n \le \frac\pi2 \le P_n \frac{2n + 1}{2n}$, quindi l'errore dopo $n$ fattori è al massimo $P_n/(2n) < \frac{\pi}{4n}$. Con $n = 10$, $P_{10} \approx 1.5339$ contro $\pi/2 \approx 1.5708$, un errore di circa $0.037$.

## La formula di Stirling

Quanto è grande $n!$? Il logaritmo trasforma il prodotto in una somma, $\ln n! = \sum_{k=1}^n \ln k$, e la @sec:tech-integral-test confronta tali somme con integrali. Qui il confronto usa i trapezi sotto il grafico concavo di $\ln$. La @fig:tech-stirling-ratio mostra il risultato.

::: theorem thm:stirling (Formula di Stirling)
$$ \lim_{n \to \infty} \frac{n!}{\sqrt{2\pi n} \, (n/e)^n} = 1 . $$ {#eq:tech-stirling}
Inoltre, il rapporto decresce al crescere di $n$, quindi $n! \ge \sqrt{2\pi n} \, (n/e)^n$ per ogni $n \ge 1$.
:::

::: proof
Passo 1: i trapezi. La funzione $\ln$ è concava su $(0, \infty)$, poiché $\ln'' x = -1/x^2 < 0$ (@prop:convex-second-derivative). Per $k \ge 1$ sia
$$ a_k = \int_k^{k+1} \ln x \, dx - \frac{\ln k + \ln(k + 1)}{2} , $$
l'area tra il grafico di $\ln$ e la sua corda su $[k, k + 1]$. Un grafico concavo sta sopra le sue corde, quindi $a_k \ge 0$. Sta anche sotto la sua tangente in $m = k + \tfrac12$, quindi $\ln x \le \ln m + (x - m)/m$ su $[k, k + 1]$ (parte 3 della @prop:convex-second-derivative, applicata a $-\ln$). Il termine lineare ha integrale 0 su $[k, k + 1]$, quindi
$$ a_k \le \ln\big( k + \tfrac12 \big) - \frac{\ln k + \ln(k + 1)}{2} = \frac12 \ln \Big( 1 + \frac{1}{4k(k + 1)} \Big) \le \frac{1}{8k(k + 1)} , $$
dove l'ultimo passo usa $\ln(1 + u) \le u$, che equivale a $e^u \ge 1 + u$ (@prop:elem-exp-positive). Poiché $\sum_{k \ge 1} \frac{1}{k(k + 1)} = 1$ perché la somma è telescopica, $\sum_{k \ge 1} a_k$ converge, con somma $A \le \tfrac18$.

Passo 2: la somma. La primitiva $x \ln x - x$ della @sec:tech-table dà $\int_1^n \ln x \, dx = n \ln n - n + 1$. I trapezi su $[1, n]$ hanno somma $\sum_{k=1}^{n-1} \frac{\ln k + \ln(k + 1)}{2} = \ln n! - \frac12 \ln n$. Quindi
$$ \sum_{k=1}^{n-1} a_k = n \ln n - n + 1 - \ln n! + \frac12 \ln n . $$
Sia $s_n = \dfrac{n! \, e^n}{n^{n + 1/2}}$. L'ultima equazione dice $\ln s_n = 1 - \sum_{k=1}^{n-1} a_k$. Quindi $(s_n)$ decresce, e $s_n \to C = e^{1 - A}$, con $C \ge e^{7/8} > 0$.

Passo 3: la costante. Per la definizione di $s_n$, si ha $n! = s_n \, n^{n + 1/2} e^{-n}$ e $(2n)! = s_{2n} (2n)^{2n + 1/2} e^{-2n}$. Mettiamo queste espressioni in un rapporto di cui il prodotto di Wallis dà il limite:
$$ \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} = \frac{2^{2n} s_n^2 \, n^{2n+1} e^{-2n}}{s_{2n} \, 2^{2n + 1/2} \, n^{2n + 1/2} e^{-2n} \sqrt n} = \frac{s_n^2}{\sqrt 2 \, s_{2n}} \to \frac{C}{\sqrt 2} . $$
Dall'altra parte, il prodotto dell'@eq:tech-wallis-product è $P_n = \frac{2^{4n} (n!)^4}{((2n)!)^2 (2n + 1)}$. Verifica scrivendo $\prod (2k)^2 = (2^n n!)^2$ e $\prod (2k - 1)(2k + 1) = \frac{(2n)! \, (2n + 1)!}{(2^n n!)^2}$. Quindi
$$ \Big( \frac{2^{2n} (n!)^2}{(2n)! \sqrt n} \Big)^2 = P_n \cdot \frac{2n + 1}{n} \to \frac\pi2 \cdot 2 = \pi . $$
Dunque $C^2/2 = \pi$ e $C = \sqrt{2\pi}$. Infine $\frac{n!}{\sqrt{2\pi n} (n/e)^n} = \frac{s_n}{\sqrt{2\pi}}$, che decresce e tende a 1.
:::

::: figure fig:tech-stirling-ratio {fig=n1-stirling-ratio width=0.9}
Il rapporto $n! / \big( \sqrt{2\pi n} \, (n/e)^n \big)$ per $n = 1, \dots, 20$ (punti). Parte da $e/\sqrt{2\pi} \approx 1.0844$ e decresce verso 1. La curva tratteggiata è il maggiorante $e^{1/(12n)}$ dell'@exr:tech-stirling-bounds. Per $n = 10$ il rapporto vale circa $1.00837$, quindi la formula sbaglia di meno dell'1 per cento.
:::

Nella formula è piccolo l'errore relativo, non quello assoluto. Per $n = 10$, $10! = 3628800$ e $\sqrt{20\pi} (10/e)^{10} \approx 3598696$. La differenza è di circa 30000, ma è inferiore all'1 per cento di $10!$. L'errore relativo è vicino a $\frac{1}{12n}$ e l'@exr:tech-stirling-bounds dimostra la stima $e^{1/(12n)}$. Per la formula di Stirling, $\binom{2n}{n} \approx \frac{4^n}{\sqrt{\pi n}}$ (@exr:tech-central-binomial), quindi la probabilità di ottenere esattamente $n$ teste in $2n$ lanci di una moneta equilibrata è circa $1/\sqrt{\pi n}$.

::: check chk:tech-gamma-stirling
1. Calcola $\Gamma(4)$ e $\int_0^\infty t^3 e^{-2t} \, dt$.
2. Calcola $W_4$ e $W_5$ dall'@eq:tech-wallis-integrals.
3. Usa la formula di Stirling per stimare $20!$, e confronta con $20! \approx 2.4329 \times 10^{18}$.
:::
