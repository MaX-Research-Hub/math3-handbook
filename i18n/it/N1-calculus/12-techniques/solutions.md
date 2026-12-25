---
title: Soluzioni
source: content/N1-calculus/12-techniques/solutions.md
source_hash: "db26970a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tech-table
1. $\int_0^1 \frac{dx}{2x + 1} = \big[ \tfrac12 \ln(2x + 1) \big]_0^1 = \tfrac12 \ln 3 \approx 0.5493$, e $\int_0^{\pi/2} \cos 2x \, dx = \big[ \tfrac12 \sin 2x \big]_0^{\pi/2} = 0$.
2. $\ln(1 + e^x)$, per la regola $g'/g$ con $g = 1 + e^x > 0$.
3. La funzione $1/x$ non è definita in 0, e nemmeno $\ln \lvert x \rvert$ lo è. La seconda forma del teorema fondamentale richiede una primitiva sull'intero intervallo chiuso. L'integrale $\int_{-1}^1 dx/x$ non esiste come integrale di Riemann, poiché $1/x$ non è limitata vicino a 0.
:::

::: answer chk:tech-partial-fractions
1. $\frac{1}{x^2 - 4} = \frac{1/4}{x - 2} - \frac{1/4}{x + 2}$. La regola della copertura dà $\frac{1}{2 + 2}$ in $x = 2$ e $\frac{1}{-2 - 2}$ in $x = -2$.
2. $\tfrac14 \big[ \ln(x - 2) - \ln(x + 2) \big]_3^5 = \tfrac14 (\ln 3 - \ln 7 + \ln 5) = \tfrac14 \ln \tfrac{15}{7} \approx 0.1905$.
3. Si tratta già di una parte semplice $\frac{Bx + C}{(x^2 + 1)^2}$ con $B = 1$ e $C = 0$. La regola per $g^r g'$ con $g = x^2 + 1$ e $r = -2$ dà la primitiva $-\frac{1}{2 (x^2 + 1)}$.
:::

::: answer chk:tech-trigonometric
1. $\cos^2 x = \tfrac12 (1 + \cos 2x)$ dà $\frac\pi4$. Con $\sin x \cos x = \tfrac12 \sin 2x$, il secondo integrale è $\big[ -\tfrac14 \cos 2x \big]_0^{\pi/2} = \tfrac12$.
2. $\sin 2x \sin 3x = \tfrac12 (\cos x - \cos 5x)$, ed entrambi i coseni hanno integrale 0 su $[0, \pi]$. Quindi l'integrale è 0, come afferma l'@eq:tech-orthogonality.
3. Con $x = \sin \theta$ per $\theta \in [0, \pi/6]$, si ha $dx = \cos \theta \, d\theta$ e $\sqrt{1 - \sin^2 \theta} = \cos \theta$, poiché lì $\cos \theta > 0$. L'integrale è $\int_0^{\pi/6} d\theta = \frac\pi6$. Anche la tabella dà $\arcsin \tfrac12 - \arcsin 0 = \frac\pi6$.
:::

::: answer chk:tech-improper
1. $\int_0^b x e^{-x^2} \, dx = \tfrac12 (1 - e^{-b^2}) \to \tfrac12$. Per $c < 1$, $\int_0^c \frac{dx}{\sqrt{1 - x}} = 2 - 2 \sqrt{1 - c} \to 2$.
2. Sì all'infinito: $0 < \frac{1}{x^3 + x} \le \frac{1}{x^3}$, e la @prop:improper-comparison si applica. No in 0: su $(0, 1]$, $\frac{1}{x^3 + x} = \frac{1}{x (1 + x^2)} \ge \frac{1}{2x}$, e $\int_0^1 \frac{dx}{x}$ diverge.
3. No. La parte 1 dell'@exr:tech-tail-not-zero dà una funzione continua $f \ge 0$ con integrale convergente e $f(n) = 1$ per ogni $n \ge 2$. Se $f$ decresce, oppure se $f(x)$ ha un limite, il limite è 0 (parti 2 e 3).
:::

::: answer chk:tech-integral-test
1. Sia $f(x) = \frac{x}{x^2 + 1}$. Allora $f'(x) = \frac{1 - x^2}{(x^2 + 1)^2} \le 0$ per $x \ge 1$, quindi $f$ decresce su $[1, \infty)$. Poiché $\int_1^b f = \tfrac12 \ln \frac{b^2 + 1}{2} \to \infty$, la serie diverge.
2. La somma parziale è $1 + \tfrac18 + \tfrac{1}{27} + \tfrac{1}{64} + \tfrac{1}{125} \approx 1.18566$. La coda è compresa tra $\int_6^\infty x^{-3} \, dx = \tfrac{1}{72}$ e $\int_5^\infty x^{-3} \, dx = \tfrac{1}{50}$. Quindi $1.19955 < \sum 1/k^3 < 1.20567$. La somma è circa $1.20206$.
3. $H_{1000} \approx \ln 1000 + \gamma + \frac{1}{2000} \approx 6.9078 + 0.5772 + 0.0005 = 7.4855$.
:::

::: answer chk:tech-gaussian
1. Sostituisci $u = 2x$ su $[-b, b]$ (@cor:ftc-linear-substitution). L'integrale è $\tfrac12 \int_{-\infty}^\infty e^{-u^2} \, du = \frac{\sqrt \pi}{2}$.
2. $-\tfrac12 e^{-x^2}$ è una primitiva, quindi l'integrale vale $\tfrac12$. Il fattore $x$ è, a meno della costante $-2$, la derivata della funzione interna $-x^2$, quindi si applica la regola per $e^{g} g'$. Senza il fattore $x$ non esiste una primitiva in forma chiusa.
3. Il lemma viene applicato su $J = (-T, T)$, un intervallo aperto che contiene 0, e la @prop:zero-derivative-constant viene applicata su $\mathbb{R}$. Entrambi richiedono valori di $t$ da tutte e due le parti di 0. La dimostrazione può evitare i valori negativi di $t$: su $[0, T]$ le funzioni $G$ e $H$ sono continue, e le loro derivate su $(0, T)$ hanno somma 0, quindi il teorema di Lagrange dà $G(t) + H(t) = G(0) + H(0)$ per $t \in [0, T]$.
:::

::: answer chk:tech-gamma-stirling
1. $\Gamma(4) = 3! = 6$. La sostituzione $u = 2t$ dà $\int_0^\infty t^3 e^{-2t} \, dt = \frac{1}{16} \int_0^\infty u^3 e^{-u} \, du = \frac{6}{16} = \frac38$.
2. $W_4 = \frac\pi2 \cdot \frac{1 \cdot 3}{2 \cdot 4} = \frac{3\pi}{16}$ e $W_5 = \frac{2 \cdot 4}{3 \cdot 5} = \frac{8}{15}$.
3. $\sqrt{40\pi} \, (20/e)^{20} \approx 2.4228 \times 10^{18}$. Il rapporto con $20!$ è circa $1.0042$, quindi l'errore è circa dello $0.4$ per cento, vicino a $\frac{1}{12 \cdot 20} \approx 0.0042$.
:::

## Esercizi

::: solution exr:tech-table-practice
1. $\big[ e^x + x^2 \big]_0^1 = e + 1 - 1 = e$.
2. $\big[ \tfrac12 \sin 2x \big]_0^{\pi/4} = \tfrac12$.
3. $\big[ \tfrac12 (\ln x)^2 \big]_1^e = \tfrac12$, per la regola di $g^r g'$ con $g = \ln$.
4. $\big[ e^{x^2} \big]_0^1 = e - 1$.
5. $\big[ 2 \sqrt{1 + x} \big]_0^3 = 4 - 2 = 2$.
:::

::: solution exr:tech-parts-practice
1. $\int_0^1 x e^x \, dx = \big[ x e^x \big]_0^1 - \int_0^1 e^x \, dx = e - (e - 1) = 1$.
2. Con $f = \ln x$ e $g = x^2/2$: $\big[ \tfrac12 x^2 \ln x \big]_1^e - \int_1^e \tfrac12 x \, dx = \tfrac{e^2}{2} - \tfrac{e^2 - 1}{4} = \tfrac{e^2 + 1}{4} \approx 2.0973$.
3. Due passi danno la primitiva $-x^2 \cos x + 2x \sin x + 2 \cos x$. I suoi valori sono $\pi^2 - 2$ in $\pi$ e $2$ in 0, quindi l'integrale è $\pi^2 - 4 \approx 5.8696$.
4. Come nell'@ex:tech-exp-sine, due passi danno la primitiva $\tfrac12 e^x (\sin x + \cos x)$. L'integrale è $\tfrac12 e^{\pi/2} - \tfrac12 = \frac{e^{\pi/2} - 1}{2} \approx 1.9052$.
:::

::: solution exr:tech-pf-practice
1. $\frac{1}{x^2 - 1} = \frac12 \big( \frac{1}{x - 1} - \frac{1}{x + 1} \big)$, quindi l'integrale è $\tfrac12 \big[ \ln \frac{x - 1}{x + 1} \big]_2^3 = \tfrac12 \big( \ln \tfrac12 - \ln \tfrac13 \big) = \tfrac12 \ln \tfrac32 \approx 0.2027$.
2. Esegui prima la divisione: $\frac{x^2}{x + 1} = x - 1 + \frac{1}{x + 1}$. L'integrale è $\tfrac12 - 1 + \ln 2 = \ln 2 - \tfrac12 \approx 0.1931$.
3. $\frac{1}{x^2 (x + 1)} = \frac{1}{x^2} - \frac1x + \frac{1}{x + 1}$. L'integrale è $\tfrac12 - \ln 2 + (\ln 3 - \ln 2) = \tfrac12 + \ln \tfrac34 \approx 0.2123$.
4. $x^2 + x + 1 = (x + \tfrac12)^2 + \tfrac34$, quindi una primitiva è $\frac{2}{\sqrt 3} \arctan \frac{2x + 1}{\sqrt 3}$. L'integrale è $\frac{2}{\sqrt 3} \big( \frac\pi3 - \frac\pi6 \big) = \frac{\pi}{3 \sqrt 3} \approx 0.6046$.
:::

::: solution exr:tech-improper-practice
1. $\int_1^b x^{-3} \, dx = \tfrac12 (1 - b^{-2}) \to \tfrac12$. Converge.
2. $\int_c^1 \ln x \, dx = \big[ x \ln x - x \big]_c^1 = -1 - c \ln c + c \to -1$, poiché $c \ln c \to 0$ per la @prop:elem-log-slow. Converge a $-1$.
3. Per parti, $\int_0^b x e^{-x} \, dx = 1 - (b + 1) e^{-b} \to 1$. Converge a $1 = \Gamma(2)$.
4. $\int_2^b \frac{dx}{x \ln x} = \ln \ln b - \ln \ln 2 \to \infty$. Diverge.
5. $\int_c^1 x^{-2} \, dx = \frac1c - 1 \to \infty$ per $c \to 0^+$. La parte su $[0, 1]$ diverge, quindi l'integrale intero diverge. La formula $\big[ -\frac1x \big]_{-1}^{1} = -2$ è sbagliata, poiché l'integranda è positiva.
:::

::: solution exr:tech-trig-powers
1. $\sin^4 x = \tfrac14 (1 - \cos 2x)^2 = \tfrac14 \big( 1 - 2 \cos 2x + \tfrac12 + \tfrac12 \cos 4x \big)$. Su $[0, \pi/2]$ i coseni hanno integrale 0, quindi l'integrale è $\tfrac14 \cdot \tfrac32 \cdot \tfrac\pi2 = \tfrac{3\pi}{16}$.
2. Con $s = \sin x$, la regola per $g^r g'$ dà $\big[ s - \tfrac23 s^3 + \tfrac15 s^5 \big]_0^1 = 1 - \tfrac23 + \tfrac15 = \tfrac{8}{15}$.
3. $\sin^2 x \cos^2 x = \tfrac14 \sin^2 2x = \tfrac18 (1 - \cos 4x)$. L'integrale su $[0, \pi]$ è $\tfrac\pi8$.
:::

::: solution exr:tech-weierstrass
1. Poniamo $\theta = \arctan t$, quindi $\tan \theta = t$ e $\cos \theta > 0$. Da $\cos^2 \theta + \sin^2 \theta = 1$ si ricava $\cos^2 \theta = \frac{1}{1 + t^2}$. Le formule di addizione danno $\cos 2\theta = \cos^2 \theta - \sin^2 \theta = \cos^2 \theta \, (1 - t^2) = \frac{1 - t^2}{1 + t^2}$ e $\sin 2\theta = 2 \sin \theta \cos \theta = 2t \cos^2 \theta = \frac{2t}{1 + t^2}$.
2. $g(0) = 0$, $g(1) = \frac\pi2$ e $g'(t) = \frac{2}{1 + t^2}$. Poiché $2 + \cos g(t) = \frac{3 + t^2}{1 + t^2}$, per il @thm:substitution si ottiene $\int_0^1 \frac{2 \, dt}{3 + t^2} = \frac{2}{\sqrt 3} \big[ \arctan \frac{t}{\sqrt 3} \big]_0^1 = \frac{2}{\sqrt 3} \cdot \frac\pi6 = \frac{\pi}{3 \sqrt 3} \approx 0.6046$.
3. Le funzioni $\cos g$, $\sin g$ e $g'$ sono funzioni razionali di $t$, e somme, prodotti e quozienti di funzioni razionali sono razionali. Quindi la nuova integranda è razionale e si applica il @cor:tech-rational-antiderivative.
:::

::: solution exr:tech-quadratic-recursion
1. Con $f = (1 + x^2)^{-k}$ e $g = x$: $J_k = \big[ x (1 + x^2)^{-k} \big]_0^1 + 2k \int_0^1 \frac{x^2}{(1 + x^2)^{k+1}} \, dx$. Scrivi $x^2 = (1 + x^2) - 1$. Allora $J_k = 2^{-k} + 2k (J_k - J_{k+1})$, che è la formula.
2. $J_1 = \arctan 1 = \frac\pi4$. Allora $J_2 = \frac{1/2 + \pi/4}{2} = \frac14 + \frac\pi8 \approx 0.6427$, come nell'@ex:tech-tan-substitution, e $J_3 = \frac{1/4 + 3 J_2}{4} = \frac14 + \frac{3\pi}{32} \approx 0.5445$.
3. La regola del prodotto dà $\big( x (1 + x^2)^{-k} \big)' = (1 + x^2)^{-k} - 2k x^2 (1 + x^2)^{-k-1} = (1 - 2k)(1 + x^2)^{-k} + 2k (1 + x^2)^{-k-1}$. Risolvi rispetto a $(1 + x^2)^{-k-1}$.
:::

::: solution exr:tech-sin-over-x
1. $\int_1^b \frac{\sin x}{x} \, dx = \big[ -\frac{\cos x}{x} \big]_1^b - \int_1^b \frac{\cos x}{x^2} \, dx$. Il termine agli estremi tende a $\cos 1$, poiché $\lvert \cos b / b \rvert \le 1/b$. L'ultimo integrale converge assolutamente, poiché $\lvert \cos x \rvert / x^2 \le 1/x^2$ (@prop:tech-absolute-convergence). Quindi l'integrale converge.
2. $\lvert \sin x \rvert \le 1$ dà $\lvert \sin x \rvert \ge \sin^2 x$. Allora $\int_1^b \frac{\lvert \sin x \rvert}{x} \, dx \ge \frac12 \int_1^b \frac{dx}{x} - \frac12 \int_1^b \frac{\cos 2x}{x} \, dx$. L'ultimo integrale ha un limite per $b \to \infty$, con il metodo della parte 1, e $\frac12 \ln b \to \infty$. Quindi l'integrale diverge.
3. Sia $f(0) = 1$ e $f(x) = \frac{\sin x}{x}$ per $x > 0$. Allora $f$ è continua su $[0, 1]$, quindi $\int_0^1 f$ è un integrale ordinario, e l'integrale improprio su $(0, 1]$ ha lo stesso valore per la continuità della funzione integrale. Su $[1, \infty)$ l'integrale converge per la parte 1. L'integrale di $\lvert f \rvert$ diverge per la parte 2. Il valore è $\frac\pi2$, come dimostra un volume successivo.
:::

::: solution exr:tech-gamma-recursion
1. Su $[c, b]$, $\int_c^b t^x e^{-t} \, dt = \big[ -t^x e^{-t} \big]_c^b + x \int_c^b t^{x-1} e^{-t} \, dt$. Per $c \to 0^+$, $c^x e^{-c} \to 0$ poiché $x > 0$. Per $b \to \infty$, $b^x e^{-b} \le b^n e^{-b} \to 0$ per un intero $n \ge x$ e $b \ge 1$. Quindi $\Gamma(x + 1) = x \Gamma(x)$.
2. $\Gamma(\tfrac52) = \tfrac32 \cdot \tfrac12 \sqrt \pi = \tfrac34 \sqrt \pi \approx 1.3293$ e $\Gamma(\tfrac72) = \tfrac52 \Gamma(\tfrac52) = \tfrac{15}{8} \sqrt \pi \approx 3.3234$.
3. Per induzione, $\Gamma(n + \tfrac12) = (n - \tfrac12)(n - \tfrac32) \cdots \tfrac12 \sqrt \pi = \frac{1 \cdot 3 \cdots (2n - 1)}{2^n} \sqrt \pi$. Moltiplica il numeratore e il denominatore per $2 \cdot 4 \cdots (2n) = 2^n n!$.
:::

::: solution exr:tech-which-converge
1. Converge, poiché l'integranda è al massimo $x^{-3/2}$. Con $u = \sqrt{1 + x}$ l'integrale diventa $\int_{\sqrt 2}^\infty \frac{2 \, du}{u^2 - 1} = \ln \frac{\sqrt 2 + 1}{\sqrt 2 - 1} = 2 \ln(1 + \sqrt 2) \approx 1.7627$.
2. Diverge, poiché l'integranda è almeno $\frac{1}{2x}$ su $(0, 1]$.
3. Con $x = u^2$ l'integrale diventa $\int_0^\infty \frac{2 \, du}{1 + u^2} = \pi$. Converge.
4. Una primitiva è $2 \sqrt x \ln x - 4 \sqrt x$, e $\sqrt x \ln x \to 0$ per $x \to 0^+$ per la @prop:elem-log-slow. L'integrale converge a $-4$.
5. Una primitiva è $-\frac{\ln x + 1}{x}$, che tende a 0 per $x \to \infty$. L'integrale converge a 1.
6. $0 < \sin x \le x$ su $(0, \pi/2]$, quindi $\frac{1}{\sin x} \ge \frac1x$, e l'integrale diverge in 0.
:::

::: solution exr:tech-tail-not-zero
1. Per $n \ge 2$ sia $f$ la tenda di altezza 1 su $[n - n^{-2}, n + n^{-2}]$, e sia $f = 0$ altrove. Le tende non si sovrappongono, poiché $n^{-2} \le \frac14$. La tenda in $n$ ha area $n^{-2}$. Quindi $\int_1^b f \le \sum_{n \ge 2} n^{-2} < 1$ per ogni $b$. La funzione integrale cresce ed è limitata, quindi ammette un limite.
2. Sia $F(x) = \int_a^x f$, con limite $I$. Per $x > a$ sia $m = \frac{a + x}{2}$. Poiché $f$ decresce, $f \ge f(x)$ su $[m, x]$, quindi $0 \le f(x) \cdot \frac{x - a}{2} \le F(x) - F(m)$. Per $x \to \infty$, $F(x) - F(m) \to I - I = 0$, e dunque $f(x) \le \frac{2}{x - a} (F(x) - F(m)) \to 0$.
3. Supponi $L > 0$. Allora $f \ge \frac L2$ su qualche $[x_0, \infty)$, quindi $\int_{x_0}^b f \ge \frac L2 (b - x_0) \to \infty$, ed è una contraddizione. Il caso $L < 0$ è analogo con $-f$.
:::

::: solution exr:tech-zeta-tails
1. La coda dopo $n$ termini è compresa tra $\frac{1}{n + 1}$ e $\frac1n$. Ti servono circa un milione di termini: $n = 10^6$ dà una coda leggermente inferiore a $10^{-6}$, mentre $n < 10^6 - 1$ dà una coda superiore a $10^{-6}$.
2. Aggiungi la somma parziale agli estremi della coda. L'ampiezza è $\frac1n - \frac{1}{n + 1} = \frac{1}{n (n + 1)} \approx 10^{-6}$ per $n = 1000$. Con $\sum_{k=1}^{1000} 1/k^2 \approx 1.6439346$ si ottiene $1.6449336 \le \sum 1/k^2 \le 1.6449346$.
3. La coda dopo $n$ termini è compresa tra $\frac{1}{3 (n + 1)^3}$ e $\frac{1}{3n^3}$. Per $n = 70$ la stima superiore è circa $9.7 \times 10^{-7}$, mentre per $n = 68$ la stima inferiore è circa $1.01 \times 10^{-6}$. Quindi 70 termini bastano, 68 no.
:::

::: solution exr:tech-harmonic-compute
1. La tabella della @sec:tech-integral-test prosegue con $\varepsilon_n \approx 5.0 \times 10^{-6}$ per $n = 10^5$ e $\varepsilon_n \approx 5.0 \times 10^{-7}$ per $n = 10^6$. In ogni riga $n \varepsilon_n$ è vicino a $\frac12$.
2. Il più piccolo $n$ è 12367. Poiché $e^{10 - \gamma} \approx 12366.97$, la stima $H_n \approx \ln n + \gamma$ lo prevede, e il termine $\frac{1}{2n}$ è troppo piccolo per spostarlo.
3. Con i numeri in virgola mobile a 32 bit, la somma da $k = 1$ in su si arresta a $15.403683$ dopo $2097151$ termini. Da lì in poi $1/k$ è minore di metà della distanza tra due numeri in virgola mobile consecutivi vicino a 15.4, quindi ogni addizione si arrotonda di nuovo allo stesso numero. La somma da $k = 10^7$ verso il basso dà circa $16.68603$, vicino al valore esatto $H_{10^7} \approx 16.69531$. Se aggiungi prima i termini piccoli, questi si accumulano fino a un valore abbastanza grande da non perdersi nell'arrotondamento.
:::

::: solution exr:tech-gaussian-moments
1. Su $[0, b]$, con $f = x$ e $g = -\frac12 e^{-x^2}$: $\int_0^b x^2 e^{-x^2} \, dx = -\tfrac12 b e^{-b^2} + \tfrac12 \int_0^b e^{-x^2} \, dx \to \frac{\sqrt \pi}{4}$. Per simmetria l'integrale su $(-\infty, \infty)$ vale $\frac{\sqrt \pi}{2}$.
2. Su $[c, b]$, il @thm:substitution con $g(x) = x^2$ dà $\int_c^b x^{2n} e^{-x^2} \, dx = \frac12 \int_c^b (x^2)^{n - 1/2} e^{-x^2} \, 2x \, dx = \frac12 \int_{c^2}^{b^2} t^{n - 1/2} e^{-t} \, dt$. Poi si passa al limite per $c \to 0^+$ e $b \to \infty$.
3. Sostituisci $x = \sqrt 2 \, u$. L'integrale diventa $\frac{1}{\sqrt{2\pi}} \int 2u^2 e^{-u^2} \sqrt 2 \, du = \frac{2 \sqrt 2}{\sqrt{2\pi}} \cdot \frac{\sqrt \pi}{2} = 1$.
:::

::: solution exr:tech-limit-comparison
1. Prendi $x_0$ tale che $\lvert f/g - L \rvert < \frac L2$ per $x \ge x_0$. Allora $\frac L2 g \le f \le \frac{3L}{2} g \le 2L g$ su $[x_0, \infty)$, e la @prop:improper-comparison dà entrambe le direzioni. Su $[a, x_0]$ entrambi gli integrali sono ordinari.
2. $\frac{1}{\sqrt{x^3 + 1}} \big/ x^{-3/2} \to 1$, quindi il primo integrale converge. $\frac{x + 1}{x^2 + 5} \big/ \frac1x \to 1$, quindi il secondo diverge.
3. $\sqrt{x + 1} - \sqrt x = \frac{1}{\sqrt{x + 1} + \sqrt x}$, quindi l'integranda divisa per $\frac12 x^{-3/2}$ tende a 1. L'integrale converge.
:::

::: solution exr:tech-euler-constant
1. $d_k - d_{k+1} = \ln(k + 1) - \ln k - \frac{1}{k + 1} = \int_k^{k+1} \frac{dx}{x} - \frac{1}{k + 1}$. Sostituisci nella definizione di $t_k$. Poiché $d_k \to \gamma$, si ha $\varepsilon_n = d_n - \gamma = \sum_{k \ge n} (d_k - d_{k+1})$ e le prime parti danno una somma telescopica che vale $\frac{1}{2n}$.
2. La funzione $1/x$ è convessa su $(0, \infty)$, poiché la sua derivata seconda $2/x^3$ è positiva. Quindi il suo grafico sta sotto la corda sull'intervallo $[k, k + 1]$, e questo dà $t_k \ge 0$, e sta sopra la tangente in $m = k + \frac12$, e questo dà $\int_k^{k+1} \frac{dx}{x} \ge \frac1m$, poiché la parte lineare della tangente ha integrale 0. Allora $t_k \le \frac{2k + 1}{2k (k + 1)} - \frac{2}{2k + 1} = \frac{1}{2k (k + 1)(2k + 1)}$.
3. Il secondo membro è $\frac{2k + 1}{8 k^2 (k + 1)^2}$. La disuguaglianza si riduce a $4k (k + 1) \le (2k + 1)^2$, che è vera. Somma su $k \ge n$: al secondo membro la somma è telescopica e vale $\frac{1}{8n^2}$.
4. $\varepsilon_{10}$ è compreso tra $0.05 - 0.00125$ e $0.05$, quindi $\gamma = d_{10} - \varepsilon_{10}$ è compreso tra $0.57638$ e $0.57763$.
:::

::: solution exr:tech-central-binomial
1. Da $n W_n = (n - 1) W_{n-2}$ si ottiene $n W_n W_{n-1} = (n - 1) W_{n-1} W_{n-2}$. Quindi $n W_n W_{n-1}$ è costante, pari a $1 \cdot W_1 W_0 = \frac\pi2$.
2. $1 \cdot 3 \cdots (2n - 1) = \frac{(2n)!}{2^n n!}$ e $2 \cdot 4 \cdots (2n) = 2^n n!$. Quindi $W_{2n} = \frac\pi2 \cdot \frac{(2n)!}{4^n (n!)^2}$.
3. Sia $b = \binom{2n}{n} 4^{-n}$. Allora $W_{2n}^2 \ge W_{2n} W_{2n+1} = \frac{\pi}{2 (2n + 1)}$ e $W_{2n}^2 \le W_{2n} W_{2n-1} = \frac{\pi}{4n}$. Con $W_{2n} = \frac\pi2 b$ queste danno $\frac{1}{\pi (n + 1/2)} \le b^2 \le \frac{1}{\pi n}$.
4. $182570 \le 184756 \le 187079$.
:::

::: solution exr:tech-dirichlet-test
1. Poiché $F(a) = 0$, si ha $\int_a^b f g = F(b) g(b) - \int_a^b F g'$. Il primo termine tende a 0, dato che $\lvert F(b) \rvert \le M$ e $g(b) \to 0$. Inoltre $g' \le 0$, quindi $\lvert F g' \rvert \le -M g'$ e $\int_a^b (-M g') = M (g(a) - g(b)) \le M g(a)$. Quindi $\int_a^\infty F g'$ converge assolutamente e di conseguenza $\int_a^\infty f g$ converge.
2. Prendi $f = \sin$, con $\lvert F(x) \rvert = \lvert \cos 1 - \cos x \rvert \le 2$, e $g(x) = x^{-p}$.
3. Per $p > 1$ si ha $\lvert \sin x \rvert x^{-p} \le x^{-p}$, quindi l'integrale converge assolutamente. Per $0 < p \le 1$ invece $\lvert \sin x \rvert x^{-p} \ge \lvert \sin x \rvert / x$ su $[1, \infty)$, quindi non converge, per l'@exr:tech-sin-over-x.
:::

::: hint exr:tech-stirling-bounds
1. $r_n = s_n / \sqrt{2\pi}$, e $\ln s_n = 1 - \sum_{k < n} a_k$, mentre $\ln \sqrt{2\pi} = 1 - \sum_{k \ge 1} a_k$.
2. Poniamo $u = \frac{1}{2k + 1}$. Allora $1 + \frac1k = \frac{1 + u}{1 - u}$ e $k + \frac12 = \frac{1}{2u}$. Sia $\varphi(u) = \ln \frac{1 + u}{1 - u} - 2u - \frac23 \cdot \frac{u^3}{1 - u^2}$ su $[0, 1)$. Dimostra che $\varphi(0) = 0$ e $\varphi'(u) = -\frac43 \cdot \frac{u^4}{(1 - u^2)^2} \le 0$. Deduci $a_k \le \frac{u^2}{3 (1 - u^2)} = \frac{1}{12 k (k + 1)}$.
3. La serie telescopica dà $\sum_{k \ge n} \frac{1}{k (k + 1)} = \frac1n$.
4. I due valori sono circa $3.0363 \times 10^{64}$ e $3.0414 \times 10^{64}$.
:::
