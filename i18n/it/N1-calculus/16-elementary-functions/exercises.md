---
title: Esercizi
source: content/N1-calculus/16-elementary-functions/exercises.md
source_hash: "e13b6ca1"
translator: agent
reviewed_by: ""
---

::: exercise exr:elem-derivatives {level=1}
Trova le derivate e indica per quale insieme vale ciascuna formula.

1. $e^{\sin x}$.
2. $\ln(\cos x)$.
3. $2^x$ e $x^{\sqrt 2}$.
4. $\arctan(e^x)$.
5. $x \ln x - x$.
:::

::: exercise exr:elem-series-values {level=1}
1. Calcola $\exp(0.1)$ con i termini fino a $x^3/3!$ e stima l'errore con la coda della serie.
2. Calcola $\cos(0.5)$ con i termini fino a $x^4/4!$ e stima l'errore con il termine successivo, per il @thm:alternating-series-test.
3. Calcola $\sinh(0.2)$ con due termini della sua serie.
:::

::: exercise exr:elem-log-rules {level=1}
1. Semplifica $\ln 8 / \ln 2$ e $e^{3 \ln 2 - \ln 4}$.
2. Risolvi $3^x = 7 \cdot 2^x$.
3. Risolvi $\ln x + \ln(x - 1) = \ln 6$ per $x > 1$.
4. Qual è maggiore, $2^{100}$ o $10^{30}$? Usa $\log_{10} 2 = 0.30103$.
:::

::: exercise exr:elem-limits {level=1}
Trova ciascun limite, con un motivo preso dal capitolo.

1. $\dfrac{e^x - 1}{x}$ per $x \to 0$.
2. $\dfrac{\ln(1 + x)}{x}$ per $x \to 0$.
3. $x \ln x$ per $x \to 0$ da destra.
4. $n^{1/n}$ per $n \to \infty$.
5. $\dfrac{x^{100}}{1.01^x}$ per $x \to \infty$.
:::

::: exercise exr:elem-special-values {level=1}
Usa solo le identità della @sec:elem-sin-cos alla @sec:elem-irrational.

1. Trova $\sin(\pi/3)$ e $\cos(\pi/3)$ da $\sin(\pi/6) = 1/2$.
2. Trova $\sin(3\pi/4)$, $\cos(-2\pi/3)$ e $\tan(5\pi/6)$.
3. Trova $\arctan \sqrt 3$ e $\arctan(-1)$.
:::

::: exercise exr:elem-exp-inequalities {level=2}
1. La @prop:elem-exp-positive dà $e^x \ge 1 + x$. Dimostra che $e^x > 1 + x$ per ogni $x \ne 0$: applica la @prop:derivative-sign-monotone a $e^x - 1 - x$ su $[0, \infty)$ e su $(-\infty, 0]$.
2. Deduci che $\ln(1 + x) < x$ e $\ln(1 + x) > x/(1 + x)$ per ogni $x > -1$ con $x \ne 0$.
3. Deduci che $(1 + 1/n)^n < e < (1 + 1/n)^{n+1}$ per $n \ge 1$.
:::

::: exercise exr:elem-double-angle {level=2}
1. Dimostra che $\cos 3x = 4 \cos^3 x - 3 \cos x$ e $\sin^2 x = (1 - \cos 2x)/2$.
2. Dimostra che $\tan 2x = 2 \tan x / (1 - \tan^2 x)$ dove entrambi i membri sono definiti.
3. Calcola $\int_0^\pi \sin^2 x \, dx$ con il punto 1.
:::

::: exercise exr:elem-arcsin {level=2}
1. Dimostra che $\sin$ è strettamente crescente su $[-\pi/2, \pi/2]$, con immagine $[-1, 1]$.
2. Sia $\arcsin : [-1, 1] \to [-\pi/2, \pi/2]$ la sua inversa. Dimostra che $\arcsin' y = 1/\sqrt{1 - y^2}$ per $-1 < y < 1$.
3. Spiega perché la formula non vale per $y = \pm 1$.
:::

::: exercise exr:elem-exp-unique {level=2}
1. Sia $f$ derivabile su $\mathbb{R}$ con $f' = f$ e $f(0) = 1$. Dimostra che $f = \exp$. Deriva $f(x) e^{-x}$.
2. Sia $f' = c f$ per una costante $c$. Dimostra che $f(x) = f(0) e^{cx}$.
3. Dimostra nello stesso modo che una funzione con $f'' = -f$, $f(0) = 0$ e $f'(0) = 1$ è $\sin$. Deriva $(f - \sin)^2 + (f' - \cos)^2$.
:::

::: exercise exr:elem-ln2-series {level=2 compute=true}
1. Sia $L(t) = \ln \dfrac{1 + t}{1 - t}$ per $|t| < 1$. Dimostra che $L'(t) = \dfrac{2}{1 - t^2}$ e deduci, per il @thm:power-series-differentiable, che $L(t) = 2\big(t + t^3/3 + t^5/5 + \cdots\big)$.
2. Con $t = 1/3$, mostra che $\ln 2 = 2 \sum_{k \ge 0} \dfrac{1}{(2k + 1)\, 3^{2k+1}}$. Stima la coda dopo $n$ termini con una serie geometrica.
3. Calcola le somme parziali per $n = 1, 2, 3, 5, 10$ con un programma e confrontale con $\ln 2 = 0.693147180559945$. Quanti termini servono per un errore inferiore a $10^{-15}$?
4. Quale $t$ dà $\ln m$, e quanto può essere grande $|t|$ per $m \in [1/\sqrt2, \sqrt2)$, come nella funzione `Log` della @sec:elem-powers?
:::

::: exercise exr:elem-hyperbolic {level=2}
1. Dimostra che $\cosh 2x = \cosh^2 x + \sinh^2 x$ e $\sinh 2x = 2 \sinh x \cosh x$.
2. Sia $\tanh x = \sinh x / \cosh x$. Dimostra che $\tanh$ è una bigezione strettamente crescente di $\mathbb{R}$ su $(-1, 1)$ e che la sua inversa è $\operatorname{artanh} y = \tfrac12 \ln \dfrac{1 + y}{1 - y}$.
3. Confronta il punto 2 con la funzione $L$ dell'@exr:elem-ln2-series.
:::

::: exercise exr:elem-tan-addition {level=2}
1. Dimostra che $\tan(x + y) = \dfrac{\tan x + \tan y}{1 - \tan x \tan y}$ dove tutti i termini sono definiti.
2. Deduci che $\arctan \tfrac12 + \arctan \tfrac13 = \pi/4$. Verifica prima che la somma appartiene a $(0, \pi/2)$.
3. Dimostra la formula di Machin $4 \arctan \tfrac15 - \arctan \tfrac1{239} = \pi/4$. Calcola prima $\tan(2 \arctan \tfrac15) = \tfrac5{12}$ e $\tan(4 \arctan \tfrac15) = \tfrac{120}{119}$.
:::

::: exercise exr:elem-addition-series {level=3}
Dimostra la formula di addizione $\sin(x + y) = \sin x \cos y + \cos x \sin y$ direttamente dalle serie, come fa il @thm:exp-add per $\exp$. Scrivi il membro di destra come somma di due prodotti di Cauchy, raggruppa i termini di grado $2n + 1$ e usa il teorema del binomio.
:::

::: exercise exr:elem-log-integral-route {level=3}
Percorri l'altra strada dell'@rem:elem-two-routes. Definisci $L(x) = \int_1^x dt/t$ per $x > 0$ e non usare serie.

1. Dimostra che $L(xy) = L(x) + L(y)$. Fissa $y$ e deriva $L(xy)$ rispetto a $x$.
2. Dimostra che $L$ è strettamente crescente, che $L(2^n) = n L(2)$ e che l'immagine di $L$ è $\mathbb{R}$.
3. Sia $E$ l'inversa di $L$. Dimostra che $E' = E$ e $E(0) = 1$ e deduci, dall'@exr:elem-exp-unique, che $E = \exp$.
:::

::: exercise exr:elem-functional-equation {level=3}
Sia $f : \mathbb{R} \to \mathbb{R}$ continua, non identicamente nulla, con $f(x + y) = f(x) f(y)$ per ogni $x$ e $y$.

1. Dimostra che $f(x) > 0$ per ogni $x$ e che $f(0) = 1$.
2. Sia $a = f(1)$. Dimostra che $f(r) = a^r$ per ogni $r$ razionale.
3. Deduci che $f(x) = a^x$ per ogni $x$ reale.
4. Trova tutte le funzioni continue $g : (0, \infty) \to \mathbb{R}$ con $g(xy) = g(x) + g(y)$.
:::

::: exercise exr:elem-e-bounds {level=3}
1. Dall'@exr:elem-exp-inequalities, dimostra che $0 < e - (1 + 1/n)^n < e/n$.
2. Dimostra l'enunciato più preciso $n\big(e - (1 + 1/n)^n\big) \to e/2$. Usa $\ln(1 + x) = x - x^2/2 + R(x)$ con $|R(x)| \le |x|^3$ per $|x| \le \tfrac12$.
3. Confronta: quanti termini di $\sum 1/k!$ e quanto grande deve essere $n$ in $(1 + 1/n)^n$ per ottenere un errore inferiore a $10^{-6}$ per $e$?
:::

::: exercise exr:elem-pi-three {level=3}
Sia $s_n = n \sin(\pi/n)$ e $t_n = n \tan(\pi/n)$ per $n \ge 3$.

1. Dimostra che $t_{2n} = \dfrac{2 s_n t_n}{s_n + t_n}$ e $s_{2n} = \sqrt{s_n t_{2n}}$. Usa $\tan(x/2) = \sin x / (1 + \cos x)$.
2. Parti da $s_6 = 3$ e $t_6 = 2\sqrt3$ e calcola $s_{12}, t_{12}, s_{24}, t_{24}$ con queste due regole. Confronta con la tabella della @sec:elem-irrational.
3. Dimostra che $t_{2n} - s_{2n} < (t_n - s_n)/2$, cosicché il metodo converge.
:::

::: exercise exr:elem-float-cos-tan {level=3 compute=true}
1. Scrivi una funzione `Cos` nello stile di `Sin` della @sec:elem-pi, con la stessa riduzione e la stessa serie, e confrontala con `math.Cos` su $[-10^5, 10^5]$. Quale caso del `switch` cambia?
2. In `float64`, il numero più vicino a $\pi/2$ è `math.Pi/2` $= 1.5707963267948966$, e differisce da $\pi/2$ di circa $6.12 \times 10^{-17}$. Prevedi $\tan$ di questo numero con $\tan(\pi/2 - h) = 1/\tan h \approx 1/h$ e confronta con `math.Tan(math.Pi/2)`.
3. Spiega perché `math.Cos(math.Pi/2)` non è 0 e trova il suo valore dal punto 2.
:::

::: exercise exr:elem-pi-squared {level=4 source=aigner2018}
Dimostra che $\pi^2$ è irrazionale. Supponi $\pi^2 = a/b$, poni $f(x) = x^n (1 - x)^n / n!$ e studia
$$ G(x) = b^n \big(\pi^{2n} f(x) - \pi^{2n-2} f''(x) + \pi^{2n-4} f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x)\big) . $$
Mostra che $G(0)$ e $G(1)$ sono interi, che $\big(G'(x) \sin \pi x - \pi G(x) \cos \pi x\big)' = \pi^2 a^n f(x) \sin \pi x$ e che $\pi a^n \int_0^1 f(x) \sin \pi x \, dx$ è un intero strettamente compreso tra 0 e 1 per $n$ abbastanza grande.
:::

## Parliamone

- La scuola definisce $\sin$ con i triangoli e questo capitolo lo definisce con una serie. Discuti con un compagno quali fatti rende facili ciascuna definizione e quali richiede invece uno sforzo maggiore. Dove la definizione con il triangolo usa una nozione che non abbiamo definito?
- Il numero $\pi$ qui è il doppio del primo zero di una serie. Discuti perché si tratta dello stesso numero del rapporto tra la lunghezza di una circonferenza e il suo diametro e che cosa manca ancora per dimostrarlo.
- Spiega a un amico, con la @fig:elem-exp-partial-sums, perché la serie di $\exp$ converge per ogni $x$ e perché il computer riduce comunque $x$ a un valore piccolo $r$ prima di sommare la serie.
- Un piccolo progetto: scrivi un programma che calcoli $\pi$ con la serie di Leibniz, con i poligoni di Archimede come nell'@exr:elem-pi-three e con la formula di Machin. Per ogni metodo, stampa il numero di cifre corrette dopo 10, 100 e 1000 passi e disegna le tre curve in un unico grafico.
