---
title: Soluzioni
source: content/N1-calculus/15-power-series/solutions.md
source_hash: "bccb2008"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ps-radius
1. Il rapporto tra i coefficienti è $\frac{(n + 1)^2}{3 n^2} \to \tfrac13$, quindi $R = 3$ per la @prop:ps-ratio-radius.
2. $R = 2$. Per $x = 4$ la serie $\sum \frac1n$ diverge, mentre per $x = 0$ la serie $\sum \frac{(-1)^n}{n}$ converge, quindi l'intervallo è $[0, 4)$.
3. No, per il @lem:ps-domination.
:::

::: answer chk:ps-uniform
1. $\bigl|\frac{x^4}{1 - x}\bigr| \le \frac{0.2^4}{0.8} = 0.002$.
2. Su $[-\tfrac12, \tfrac12]$ si ha $|x^n/n| \le 2^{-n}$, e il criterio M (@thm:weierstrass-m-test) dà la convergenza uniforme. Su $[-1, 0]$ i termini si alternano e decrescono in modulo, quindi per l'@eq:ser-alternating-bound la coda dopo $n$ termini è al massimo $1/(n + 1)$, e la convergenza è uniforme.
3. Dà la convergenza uniforme su $[-r, r]$ solo per $r < 1$, e nessun intervallo di questo tipo contiene $-1$. Il punto 2, con il @thm:uniform-limit-continuous, dà la continuità.
:::

::: answer chk:ps-termwise
1. $\frac{2}{(1 - x)^3} = \sum_{n=0}^\infty (n + 2)(n + 1) x^n$ per $|x| < 1$.
2. Per l'@eq:ps-coefficient, $f^{(5)}(0) = 5! \, c_5 = 120 \cdot 36 = 4320$.
3. $\frac{1}{1 - t^2} = \sum t^{2n}$ per $|t| < 1$, e la @prop:ps-integrate dà $\sum_{n=0}^\infty \frac{x^{2n+1}}{2n + 1}$.
:::

::: answer chk:ps-taylor-series
1. $\frac{1}{2 - x} = \sum_{n=0}^\infty \frac{x^n}{2^{n+1}}$ con raggio 2, per il @cor:ps-uniqueness.
2. Le derivate in 1 sono $1, 3, 6, 6$, quindi $x^3 = 1 + 3(x - 1) + 3(x - 1)^2 + (x - 1)^3$.
3. $f = 0$, per il @thm:taylor-series-converges con $M = 1$ e $K = 2$.
:::

::: answer chk:ps-binomial
1. $(1 + x)^{1/3} = 1 + \frac{x}{3} - \frac{x^2}{9} + \frac{5 x^3}{81} - \cdots$.
2. $(1 + u)^{-1/2} = 1 - \frac{u}{2} + \frac{3 u^2}{8} - \cdots$. Con $u = -x^2$ si ottiene $1 + \frac{x^2}{2} + \frac{3 x^4}{8} + \cdots$ per $|x| < 1$.
3. Il punto 9 è esterno al raggio 1. Scrivi $\sqrt{10} = 3 \sqrt{1 + 1/9}$ e usa la serie in $x = \frac19$.
:::

::: answer chk:ps-abel
1. $\sum 1$ diverge, e $\frac{1}{1 - x} \to \infty$.
2. Il limite è $\frac12$, mentre $\sum (-1)^n$ diverge.
3. Il ciclo scorre finché $2k + 1 \le 110/\log_{10} 5 \approx 157.4$, quindi $K_5 = 79$ termini.
:::

::: answer chk:ps-product
1. Il coefficiente di $x^n$ è il numero di interi pari $k \le n$, che vale $1, 1, 2, 2$ per $n = 0, 1, 2, 3$.
2. $e_n = e_{n-1} - e_{n-2}$ dà $1, 1, 0, -1$.
3. Il raggio è almeno 2 per la @prop:ps-product. Può essere maggiore: $\frac{1 - x/3}{1 - x/2}$ e $\frac{1 - x/2}{1 - x/3}$ hanno raggi 2 e 3, e il loro prodotto è 1.
:::

## Esercizi

::: solution exr:ps-radii
1. Il rapporto tra i coefficienti è $\frac{n}{3(n + 1)} \to \frac13$, quindi $R = 3$.
2. $\frac{c_{n+1}}{c_n} = \frac{n^n}{(n + 1)^n} = \frac{1}{(1 + 1/n)^n} \to \frac1e$, quindi $R = e$.
3. La serie è la serie geometrica $\sum (x^3/8)^n$. Converge esattamente quando $|x^3| < 8$, cioè $|x| < 2$, quindi $R = 2$.
4. Per $x \ne 0$ il rapporto tra i valori assoluti di due termini consecutivi è $\frac{x^2}{(2n + 2)(2n + 3)} \to 0$, quindi il @thm:ratio-test dà $R = \infty$.
:::

::: solution exr:ps-interval-ends
1. $R = 1$ con centro $-1$. Per $x = 0$ la serie $\sum 1/\sqrt n$ diverge per la @prop:p-series, mentre per $x = -2$ la serie $\sum (-1)^n/\sqrt n$ converge per il @thm:alternating-series-test. L'intervallo è $[-2, 0)$.
2. $R = 1$, e per $x = \pm 1$ i termini $n (\pm 1)^n$ non tendono a 0. L'intervallo è $(-1, 1)$.
3. $R = 4$, e per $x = \pm 4$ la serie è $\sum (\pm 1)^n/n^2$, che converge assolutamente. L'intervallo è $[-4, 4]$.
:::

::: solution exr:ps-coefficients
1. $f(x) = \sum (-1)^n x^{2n}$ per $|x| < 1$. Il coefficiente di $x^3$ è 0, quindi $f'''(0) = 0$. Il coefficiente di $x^{10}$ è $(-1)^5 = -1$, quindi $f^{(10)}(0) = -10! = -3628800$.
2. $g(x) = \sum_{n \ge 2} x^n$ per $|x| < 1$. Il coefficiente di $x^5$ è 1, quindi $g^{(5)}(0) = 5! = 120$.
:::

::: solution exr:ps-differentiate-geometric
1. Per il @thm:power-series-differentiable, $\sum_{n \ge 1} n x^{n-1} = \frac{1}{(1 - x)^2}$. Moltiplica per $x$ e poni $x = \frac12$.
2. Deriva $\sum n x^n = \frac{x}{(1 - x)^2}$:
$$ \sum_{n \ge 1} n^2 x^{n-1} = \frac{(1 - x)^2 + 2x(1 - x)}{(1 - x)^4} = \frac{1 + x}{(1 - x)^3} . $$
Moltiplica per $x$. Per $x = \frac12$ la somma è $\frac{(1/2)(3/2)}{1/8} = 6$.
:::

::: solution exr:ps-artanh
1. $L(-x) = -\sum \frac{x^n}{n}$, quindi $L(x) - L(-x) = \sum \frac{(-1)^{n+1} + 1}{n} x^n$, il cui coefficiente è $\frac2n$ per $n$ dispari e 0 per $n$ pari.
2. $L(\frac13) - L(-\frac13) = \ln \frac43 - \ln \frac23 = \ln 2$.
3. Ciascun termine è al massimo $\frac19$ del termine precedente, quindi la coda è al massimo il primo termine omesso moltiplicato per $1 + \frac19 + \frac{1}{81} + \dots = \frac98$. La stima è $1.02 \times 10^{-10}$ per $N = 9$ e $1.02 \times 10^{-11}$ per $N = 10$, quindi bastano 10 termini. La loro somma è $0.6931471805498\ldots$, con errore $1.01 \times 10^{-11}$. I 20 termini dell'@ex:ps-ln2 danno solo $4.6 \times 10^{-8}$, perché quella serie ha rapporto $\frac12$.
:::

::: solution exr:ps-ratio-not-enough
1. Per $n$ pari, $\frac{c_{n+1}}{c_n} = \frac{1}{3^n} \to 0$. Per $n$ dispari, $\frac{c_{n+1}}{c_n} = 3^{n+1} \to \infty$. Quindi i rapporti non hanno limite.
2. $\sqrt[n]{c_n}$ vale 3 per $n$ pari e 1 per $n$ dispari, quindi $R = \frac13$.
3. Per $x = \pm \frac13$ i termini con $n$ pari valgono 1, quindi la serie diverge in entrambi gli estremi.
:::

::: solution exr:ps-cube-root
1. $\bigl(\frac54\bigr)^3 \cdot \frac{128}{125} = \frac{125}{64} \cdot \frac{128}{125} = 2$.
2. I coefficienti sono $1, \frac13, -\frac19, \frac{5}{81}, -\frac{10}{243}$, e i due successivi sono $\frac{22}{729}$ e $-\frac{154}{6561}$. Poiché $\binom{1/3}{n+1} = \binom{1/3}{n} \cdot \frac{1/3 - n}{n + 1}$ e il fattore è negativo con valore assoluto minore di 1 per $n \ge 1$, i termini si alternano e decrescono. Per il @thm:alternating-series-test l'errore è al massimo il primo termine omesso.
3. Sia $S_n$ la somma dei termini fino a $x^n$. L'errore di $\frac54 S_n$ è al massimo $\frac54 \bigl|\binom{1/3}{n+1}\bigr| x^{n+1}$. Questo vale $3.0 \times 10^{-10}$ per $n = 4$ e $5.6 \times 10^{-12}$ per $n = 5$. Quindi bastano sei termini, e
$$ \frac54 S_5 = \frac{23069843443}{18310546875} = 1.2599210499003\ldots , $$
con errore effettivo $5.5 \times 10^{-12}$.
:::

::: solution exr:ps-ode
1. Per il @thm:power-series-differentiable e il @cor:ps-uniqueness, $y' = y$ significa $(n + 1) c_{n+1} = c_n$. Con $c_0 = 1$ si ottiene $c_n = \frac{1}{n!}$, con $R = \infty$, e questa serie è una soluzione.
2. $y'' = -y$ significa $c_{n+2} = -\frac{c_n}{(n + 2)(n + 1)}$. Nel primo caso questo dà $c_{2k+1} = \frac{(-1)^k}{(2k + 1)!}$ e $c_{2k} = 0$, nel secondo $c_{2k} = \frac{(-1)^k}{(2k)!}$ e $c_{2k+1} = 0$, entrambi con $R = \infty$.
:::

::: solution exr:ps-machin
1. La funzione restituisce $(K_5, K_{239}, E) = (14, 4, 260)$ per $n = 10$, $(79, 23, 1376)$ per $n = 100$ e $(722, 212, 12420)$ per $n = 1000$. Il ciclo si ferma quando $t = \lfloor S/m^{2k+1} \rfloor = 0$, cioè al più piccolo $k$ tale che $m^{2k+1} > S$, quindi $2K_m + 1 \approx (n + g)/\log_{10} m$. Per $n = 1000$ e $g = 10$ questa stima predice $1010/1.398 \approx 722.5$ e $1010/4.757 \approx 212.3$.
2. $E = 16(K_5 + 1) + 4(K_{239} + 1)$ cresce come $12(n + g)$, circa $1.2 \times 10^7$ per $n = 10^6$, quindi $E/10^g \approx 10^{-3}$. Il passo 9 fallisce solo se le $g$ cifre dopo la cifra $n$ sono entro $E$ da un multiplo di $10^g$, cosa rara. Allora `Pi` restituisce `ErrUndecided`, e un $g$ maggiore decide.
3. I termini $b_k = \frac{1}{2k + 1}$ sono convessi, quindi le code $R_K = b_K - b_{K+1} + \cdots$ decrescono, e $R_K + R_{K+1} = b_K$ dà $R_K \ge \frac{b_K}{2}$. L'errore di $K$ termini è almeno $\frac{2}{2K + 1}$, quindi per 1000 cifre serve $K > 10^{1000}$.
:::

::: solution exr:ps-fibonacci
1. $\frac{F_{n+2}}{F_{n+1}} \to \varphi$, quindi $R = \frac{1}{\varphi}$ per la @prop:ps-ratio-radius.
2. Gli zeri di $1 - x - x^2$ sono $\frac{-1 \pm \sqrt 5}{2}$, cioè $0.618\ldots$ e $-1.618\ldots$, e $\frac{\sqrt 5 - 1}{2} = \frac{2}{1 + \sqrt 5} = \frac{1}{\varphi}$. Per l'@ex:ps-fibonacci la somma è $\frac{1}{1 - x - x^2}$ per $|x| < \frac{1}{\varphi}$. Se la serie convergesse in $\frac{1}{\varphi}$ con somma $s$, allora, essendo i termini positivi, si avrebbe $\frac{1}{1 - x - x^2} \le s$ per $0 < x < \frac{1}{\varphi}$. Ma $1 - x - x^2 \to 0^+$ per $x \to \frac{1}{\varphi}$.
:::

::: hint exr:ps-binomial-end
1. Usa $\binom{1/2}{n+1} = \binom{1/2}{n} \frac{1/2 - n}{n + 1}$ e $\bigl|\binom{1/2}{n}\bigr| \le \frac{1}{2n}$, poi il @thm:alternating-series-test e il @thm:abel. 2. Per $0 < y < 1$ si ha $\sum_{n=1}^N \bigl|\binom{1/2}{n}\bigr| y^n \le 1 - \sqrt{1 - y} \le 1$, quindi le somme parziali in $x = -1$ decrescono e restano almeno 0. Usa poi il @thm:abel.
:::

::: hint exr:ps-log2-direct
$\frac{1}{1 + t} = \sum_{k=0}^{n-1} (-t)^k + \frac{(-t)^n}{1 + t}$. Integrando su $[0, 1]$ si ottiene $\ln 2 = \sum_{k=0}^{n-1} \frac{(-1)^k}{k + 1} + (-1)^n \int_0^1 \frac{t^n}{1 + t} \, dt$, e $0 \le \int_0^1 \frac{t^n}{1 + t} \, dt \le \int_0^1 t^n \, dt = \frac{1}{n + 1}$.
:::

::: hint exr:ps-recenter
Sviluppa $(a + h)^n$ con il teorema del binomio. La serie doppia dei valori assoluti ha somma $\sum |c_n| (|a| + |h|)^n < \infty$, quindi si può sommare in qualunque ordine [@knopp1990]. Applica poi il @cor:ps-smooth a $h \mapsto f(a + h)$.
:::

::: hint exr:ps-harmonic-product
1. Confronta con $\sum x^n$ e $\sum n x^n$. 2. La somma è $\frac{\ln 2}{1/2} = 2 \ln 2 \approx 1.3863$. 3. Ponendo $H_0 = 0$, i coefficienti di $(1 - x) \sum H_n x^n$ sono $H_n - H_{n-1} = \frac1n$. Quindi $(1 - x) \sum H_n x^n = \sum_{n \ge 1} \frac{x^n}{n}$, la cui derivata è $\frac{1}{1 - x}$. Confronta con la derivata di $-\ln(1 - x)$ e usa la @prop:zero-derivative-constant.
:::

::: hint exr:ps-tauber
Sia $s_N = \sum_{n \le N} c_n$. Allora $s_N - f(x) = \sum_{n \le N} c_n (1 - x^n) - \sum_{n > N} c_n x^n$. Usa $1 - x^n \le n(1 - x)$ per la prima somma e $|c_n| \le \varepsilon/n$ per $n$ grande nella seconda, e poni $x = 1 - \frac1N$. La media $\frac1N \sum_{n \le N} n |c_n|$ tende a 0 perché $n c_n \to 0$. Per la seconda parte poni $c_n = \frac1n$ quando $n$ è un quadrato perfetto e $c_n = 0$ altrimenti.
:::
