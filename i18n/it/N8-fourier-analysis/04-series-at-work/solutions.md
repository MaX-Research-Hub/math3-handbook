---
title: Soluzioni
source: content/N8-fourier-analysis/04-series-at-work/solutions.md
source_hash: "11e039ec"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fwrk-examples
1. $\frac{\pi}{3} \cot \frac{\pi}{3} = \frac{\pi}{3\sqrt3} = 0.60460$. Un triangolo di lato $s$ ha $L = 3s$ e $A = \frac{\sqrt3}{4} s^2$, quindi $4\pi A/L^2 = \frac{\pi\sqrt3}{9} = 0.60460$ ancora una volta.
2. Tre: $0.41421$, $0.24264$ e $0.07107$.
3. Solo $\hat f(\pm 1) = \frac12$ sono non nulli, quindi $u(\theta, t) = e^{-t} \cos\theta$.
:::

::: answer chk:fwrk-wirtinger
1. $\lVert \sin 2\theta \rVert_2^2 = \frac12$ e $f' = 2 \cos 2\theta$ ha $\lVert f' \rVert_2^2 = 2$. Quindi $\frac12 \le 2$ e il rapporto tra le norme è $\frac12$.
2. La sua media è $1$, non $0$. Infatti $\lVert f \rVert_2^2 = 1 + \frac12$ è maggiore di $\lVert f' \rVert_2^2 = \frac12$.
3. Con $\ell = 1$ la costante è $\frac{1}{4\pi^2}$.
:::

::: answer chk:fwrk-isoperimetric
1. Solo $c_{-1} = 1$ è non nullo, quindi $\mathcal{A}(z) = \pi \cdot (-1) \cdot 1 = -\pi$. La curva è la circonferenza unitaria percorsa in senso orario, e il segno registra la direzione.
2. $z = (1 + \varepsilon) \cos\theta + i (1 - \varepsilon) \sin\theta$, con i semiassi $1 + \varepsilon$ e $1 - \varepsilon$. L'@eq:fwrk-area dà $\pi (1 - \varepsilon^2)$, che è $\pi$ volte il prodotto dei semiassi.
3. Nel passo $n(n - 1) \ge 0$. Per $0 < n < 1$ il prodotto sarebbe negativo. Nessun numero intero sta strettamente tra $0$ e $1$.
:::

::: answer chk:fwrk-weyl
1. I termini assumono solo i dieci valori $0, 0.1, \dots, 0.9$ modulo $1$. L'intervallo $[0.01, 0.1)$ ha lunghezza $0.09$ ma non contiene alcun termine, quindi la proporzione è $0$.
2. Usa la condizione (3) del @thm:fwrk-weyl-criterion. Le medie per $x_n + c$ sono quelle per $x_n$ moltiplicate per $e^{2\pi i k c}$, che ha valore assoluto $1$, quindi tendono ancora a $0$.
3. $\log_{10} 3 = 0.47712 \le 0.50515 < 0.60206 = \log_{10} 4$, quindi la cifra è $3$. Infatti $2^5 = 32$.
:::

::: answer chk:fwrk-heat
1. Qui $\hat f(0) = 2$ e $\hat f(\pm 1) = \pm \frac{1}{2i}$, quindi $u = 2 + e^{-t} \sin\theta$. Tende alla media $2$.
2. In un massimo interno di $u$ sai solo che $u_t \ge 0$ e $u_{\theta\theta} \le 0$. Questo è coerente con $u_t = u_{\theta\theta}$ quando entrambi si annullano, quindi non c'è contraddizione. Il termine $-\varepsilon t$ rende $v_t - v_{\theta\theta} = -\varepsilon$ strettamente negativo.
:::

::: answer chk:fwrk-heat-kernel
1. $\hat H_t(n) = e^{-n^2 t}$. Per il @thm:fser-convolution, $H_s * H_t$ ha coefficienti $e^{-n^2 s} e^{-n^2 t} = e^{-n^2 (s + t)}$. Entrambi i membri sono continui con gli stessi coefficienti, quindi sono uguali per il @thm:fser-uniqueness.
2. La dimostrazione usa $1 - \cos\theta \ge 1 - \cos\delta$ sulla coda ed elimina l'integrale su $|\theta| < \delta$. Entrambi i passaggi richiedono una funzione integranda non negativa. Valgono anche per la coda di $|H_t|$, come richiede la @def:fejr-good-kernel, solo perché $|H_t| = H_t$.
3. $\cos 2\theta$ ha coefficienti $\frac12$ in $\pm 2$, quindi $H_t * f = e^{-4t} \cos 2\theta$.
:::

::: answer chk:fwrk-nowhere
1. Per l'@eq:fwrk-vallee-poussin con $N = 2$, $\hat T_2(n) = 1$ per $|n| \le 3$, poi $\frac23$, $\frac13$ e $0$ per $|n| = 4, 5, 6$, e $0$ oltre. Quindi $T_2(0) = \sum_n \hat T_2(n) = 7 + 2 = 9$. Per la @prop:fejr-fejer-formula, $F_N(0) = N + 1$, e $2 F_5(0) - F_2(0) = 12 - 3 = 9$.
2. Le frequenze $m$ con $b^n < |m| < 2b^n$. La serie di $g$ non ha frequenze in questo intervallo, poiché $b^{n+1} \ge 2b^n$. Quindi questi fattori moltiplicano solo coefficienti nulli.
3. Le due maggiorazioni $C_1 (1 + b) n (ab)^{-n}$ e $2 C_1 n (ab)^{-n}$ crescono e non danno nessuna contraddizione. N3 mostra che allora la serie delle derivate converge uniformemente e $W$ è derivabile in ogni punto.
:::

## Soluzioni

::: solution exr:fwrk-ellipse
1. $2 \cos\theta + i \sin\theta = \frac32 e^{i\theta} + \frac12 e^{-i\theta}$, quindi $c_1 = \frac32$, $c_{-1} = \frac12$ e gli altri coefficienti sono $0$. Allora $A = \pi (\frac94 - \frac14) = 2\pi$.
2. $\frac{1}{2\pi} \int |z'|^2 = \frac94 + \frac14 = \frac52$. Per la disuguaglianza di Cauchy-Schwarz, $L = \int |z'| \le \sqrt{2\pi} \big( \int |z'|^2 \big)^{1/2} = 2\pi \sqrt{5/2} = 9.93459$. L'uguaglianza richiederebbe una velocità costante, ma $|z'|^2 = 4 \sin^2\theta + \cos^2\theta$ varia.
3. $4\pi A/L^2 = 8\pi^2/9.68845^2 = 0.84117$, che è inferiore a $1$, come dice il @thm:fwrk-isoperimetric.
:::

::: solution exr:fwrk-third
I numeri $e^{2\pi i k n/3}$ si ripetono con periodo $3$ in $n$. Se $3$ divide $k$, sono tutti uguali a $1$ e le medie sono $1$. Altrimenti la loro somma su un periodo è $1 + \omega + \omega^2 = 0$ con $\omega = e^{2\pi i k/3} \ne 1$, quindi le medie per $N = 3, 6, 9, \dots$ sono $0$. La condizione (3) non è soddisfatta esattamente per i multipli non nulli di $3$. Le parti frazionarie sono $0$, $\frac13$ e $\frac23$, e l'intervallo $[0.1, 0.3)$ non ne contiene nessuno.
:::

::: solution exr:fwrk-cos3
Gli unici coefficienti non nulli sono $\hat f(\pm 3) = \frac12$, quindi $u = e^{-9t} \cos 3\theta$, con valore massimo $e^{-9t}$. È inferiore a $0.01$ per $t > \frac{\log 100}{9} = 0.51169$. Per $\cos\theta$ la soluzione è $e^{-t} \cos\theta$, che richiede $t > \log 100 = 4.60517$, nove volte più a lungo. Le onde rapide muoiono in fretta.
:::

::: solution exr:fwrk-digit-seven
Come nella dimostrazione del @cor:fwrk-benford, $2^n$ inizia con $7$ esattamente quando la parte frazionaria di $n \log_{10} 2$ appartiene a $[\log_{10} 7, \log_{10} 8)$. Per il @thm:fwrk-equidistribution la proporzione tende a $\log_{10} \frac87 = 0.05799$. Per $n \ge 4$, $2^n$ inizia con $12$ esattamente quando $2^n = y \cdot 10^m$ con $1.2 \le y < 1.3$. Questo accade quando la parte frazionaria appartiene a $[\log_{10} 1.2, \log_{10} 1.3)$, e il limite è $\log_{10} \frac{13}{12} = 0.03476$.
:::

::: solution exr:fwrk-deltoid
1. $c_1 = 2$ e $c_{-2} = 1$, quindi $A = \pi (1 \cdot 4 + (-2) \cdot 1) = 2\pi$.
2. $z' = 2i (e^{i\theta} - e^{-2i\theta}) = 2i e^{-i\theta/2} (e^{3i\theta/2} - e^{-3i\theta/2}) = -4 e^{-i\theta/2} \sin \frac{3\theta}{2}$, quindi $|z'| = 4 |\sin \frac{3\theta}{2}|$. La funzione $|\sin \frac{3\theta}{2}|$ ha periodo $\frac{2\pi}{3}$ e il suo integrale su un periodo è $\frac23 \int_0^\pi \sin u \, du = \frac43$. Quindi $L = 4 \cdot 3 \cdot \frac43 = 16$.
3. $4\pi A/L^2 = 8\pi^2/256 = \frac{\pi^2}{32} = 0.30843$. La dimostrazione richiede una velocità non nulla per rendere la parametrizzazione per lunghezza d'arco $\gamma$ di classe $C^1$. In una cuspide la tangente unitaria si inverte, quindi qui $\gamma$ è solo continua e di classe $C^1$ a tratti. Questo basta. Le dimostrazioni della @prop:fwrk-area e dell'@eq:fwrk-deficit valgono per una $z$ continua di classe $C^1$ a tratti, usando il teorema di Green (@thm:green-general) per l'area.
:::

::: solution exr:fwrk-wirtinger-neumann
Poni $F(x) = f(|x|)$ su $[-\pi, \pi]$ e prolungala con periodo $2\pi$. Le due metà coincidono in $0$ e i valori in $\pm\pi$ sono entrambi $f(\pi)$. Quindi $F$ è continua su $\mathbb{T}$ e di classe $C^1$ a tratti, con un possibile punto angoloso in $0$ e in $\pi$. La sua media è $\frac1\pi \int_0^\pi f = 0$. Gli integrali di $F^2$ e $(F')^2$ su $[-\pi, \pi]$ sono il doppio di quelli di $f^2$ e $(f')^2$ su $[0, \pi]$, e il @thm:fwrk-wirtinger dà la disuguaglianza. Nel caso di uguaglianza $F = a \cos x + b \sin x$, e $F$ è pari, quindi $b = 0$ e $f = a \cos x$. Con estremi nulli anche la costante è $1$, ma la funzione estremale è $\sin x$. Su $[0, \pi]$ le funzioni $\cos nx$ sono le autofunzioni per le condizioni $f'(0) = f'(\pi) = 0$, e la condizione di media elimina $\cos 0x$.
:::

::: solution exr:fwrk-squares
1. Sia $x_n = n^2 \alpha$ e $h \ge 1$. Allora $x_{n+h} - x_n = 2h\alpha \, n + h^2 \alpha$. Il numero $2h\alpha$ è irrazionale, quindi $2h\alpha \, n$ è uniformemente distribuito modulo $1$ per il @thm:fwrk-equidistribution. Per la parte 2 del @chk:fwrk-weyl, lo è anche il suo traslato di $h^2 \alpha$. Il teorema di van der Corput dà la tesi.
2. Sia $P(d)$ l'enunciato: per ogni polinomio a coefficienti reali $p$ di grado $d$ con coefficiente direttivo irrazionale, $p(n)$ è uniformemente distribuito modulo $1$. Caso base $d = 1$: $p(n) = \alpha n + \beta$, che è uniformemente distribuito per il @thm:fwrk-equidistribution e la parte 2 del @chk:fwrk-weyl, come nella parte 1. Passo: supponi $P(d)$ e sia $p$ di grado $d + 1$ con coefficiente direttivo $\alpha$. Per $h \ge 1$, $p(n + h) - p(n)$ è un polinomio in $n$ di grado $d$ con coefficiente direttivo $(d + 1) h \alpha$, che è irrazionale. Per $P(d)$ queste differenze sono uniformemente distribuite, e il teorema di van der Corput dà $P(d + 1)$.
:::

::: solution exr:fwrk-log
La parte frazionaria di $\log n$ appartiene a $[0, \frac12)$ esattamente quando $e^j \le n < e^{j + 1/2}$ per un intero $j \ge 0$. Questo intervallo contiene $e^{j + 1/2} - e^j + r_j$ interi, con $|r_j| \le 1$.

1. Per $N = \lfloor e^M \rfloor$ contano gli intervalli con $j = 0, \dots, M - 1$, poiché $N < e^M$. Quindi $c(N) = (\sqrt e - 1) \frac{e^M - 1}{e - 1} + O(M)$, e $N = e^M + O(1)$. Quindi $c(N)/N \to \frac{\sqrt e - 1}{e - 1} = \frac{1}{1 + \sqrt e} = 0.37754$.
2. Per $N = \lfloor e^{M + 1/2} \rfloor$ contano gli intervalli con $j = 0, \dots, M$, l'ultimo fino a un errore $O(1)$. Quindi $c(N) = (\sqrt e - 1) \frac{e^{M+1} - 1}{e - 1} + O(M)$, e $c(N)/N \to \frac{(\sqrt e - 1) \sqrt e}{e - 1} = \frac{\sqrt e}{1 + \sqrt e} = 0.62246$. I due limiti sono diversi, quindi $c(N)/N$ non ha limite, e in particolare non ha limite $\frac12$.
:::

::: solution exr:fwrk-energy
1. Per il @thm:fser-convolution, $u(\cdot, t)$ ha coefficienti $e^{-n^2 t} \hat f(n)$. Per l'identità di Parseval, $\lVert u(\cdot, t) - \hat f(0) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 t} |\hat f(n)|^2 \le e^{-2t} \sum_{n \ne 0} |\hat f(n)|^2 = e^{-2t} \lVert f - \hat f(0) \rVert_2^2$.
2. $\lVert u(\cdot, t) \rVert_2^2 = \sum_n e^{-2n^2 t} |\hat f(n)|^2$. Per $t \ge t_0 > 0$ le derivate $-2n^2 e^{-2n^2 t} |\hat f(n)|^2$ sono maggiorate dai termini della serie convergente $2n^2 e^{-2n^2 t_0} \lVert f \rVert_2^2$. Quindi la serie delle derivate converge uniformemente per il @thm:weierstrass-m-test, e il @thm:uniform-limit-derivative permette di derivare termine a termine, e la derivata è $-2 \sum n^2 e^{-2n^2 t} |\hat f(n)|^2 = -2 \lVert u_\theta \rVert_2^2$. Sia $v = u - \hat f(0)$. Ha media $0$ e $v_\theta = u_\theta$, e $\lVert v \rVert_2^2 = \lVert u \rVert_2^2 - |\hat f(0)|^2$. La disuguaglianza di Wirtinger dà $\frac{d}{dt} \lVert v \rVert_2^2 = -2 \lVert v_\theta \rVert_2^2 \le -2 \lVert v \rVert_2^2$. Quindi $e^{2t} \lVert v(\cdot, t) \rVert_2^2$ decresce su $(0, \infty)$. Per $s \to 0$, $\lVert v(\cdot, s) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 s} |\hat f(n)|^2 \to \lVert f - \hat f(0) \rVert_2^2$ per convergenza monotona, e questo dà la parte 1.
:::

::: solution exr:fwrk-block
La dimostrazione del @thm:fwrk-nowhere mostra che $T_{b^n - 1} * g = s_n$ per ogni $n \ge 0$. Per $n \ge 1$ la differenza è $s_n - s_{n-1} = a^n \cos(b^n \theta)$. In generale, facendo la convoluzione termine per termine, $T_N * g = \sum_k a^k \hat T_N(b^k) \cos(b^k \theta)$. Per l'@eq:fwrk-vallee-poussin, $\hat T_N(b^k)$ vale $1$ per $b^k \le N + 1$, vale $0$ per $b^k \ge 2N + 2$ e sta strettamente tra $0$ e $1$ per $N + 1 < b^k < 2N + 2$. Se nessuna potenza di $b$ cade in $(N + 1, 2N + 2)$, allora $T_N * g = s_m$ con $b^m \le N + 1 < b^{m+1}$. Se invece $b^k$ cade lì dentro, il coefficiente di $T_N * g$ in $b^k$ è $\frac12 a^k \hat T_N(b^k)$. Non è né $0$ né $\frac12 a^k$, quindi per il @thm:fser-uniqueness $T_N * g$ non è una somma parziale.
:::

::: solution exr:fwrk-discrete-wirtinger
1. Sia $\omega = e^{2\pi i/n}$ e $X_m = \sum_{k} x_k \omega^{-km}$ per $m = 0, \dots, n - 1$. L'identità di Parseval discreta dà $\sum_k |x_k|^2 = \frac1n \sum_m |X_m|^2$, e $X_0 = \sum_k x_k = 0$. Le differenze $y_k = x_{k+1} - x_k$ hanno $Y_m = (\omega^m - 1) X_m$, e $|\omega^m - 1|^2 = 4 \sin^2 \frac{\pi m}{n}$. Per $1 \le m \le n - 1$ questo è almeno $4 \sin^2 \frac{\pi}{n}$, quindi $\sum_k y_k^2 = \frac1n \sum_{m \ge 1} 4 \sin^2 \frac{\pi m}{n} |X_m|^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_k x_k^2$. L'uguaglianza vale esattamente quando $X_m = 0$ per $m \ne 1, n - 1$, cioè $x_k = a \cos \frac{2\pi k}{n} + b \sin \frac{2\pi k}{n}$.
2. Poni $h = \frac{2\pi}{n}$ e sottrai la media $\bar x$ dei $x_k$, che tende alla media $0$ di $f$. Allora $\sum (x_{k+1} - x_k)^2$ è vicino a $h \int f'^2$, e $4 \sin^2 \frac{\pi}{n} \sum (x_k - \bar x)^2$ è vicino a $h^2 \cdot \frac1h \int f^2$. Dividi per $h$ e passa al limite per $n \to \infty$: $\int f'^2 \ge \int f^2$, poiché $4 \sin^2(\pi/n)/h^2 \to 1$.
:::

::: solution exr:fwrk-stability
1. Per un intero $n \ge 2$, $n(n - 1) \ge 2 \cdot 1$. Per $n \le -1$, $n(n - 1) = |n| (|n| + 1) \ge 2$. Per l'@eq:fwrk-deficit, $\sum_{n \ne 0, 1} |c_n|^2 \le \frac12 \sum_n (n^2 - n) |c_n|^2 = \frac{L^2 - 4\pi A}{8\pi^2}$.
2. $\frac{1}{n(n - 1)} = \frac{1}{n - 1} - \frac1n$, e la somma su $n \ge 2$ si cancella a catena e vale $1$. Per $n = -m \le -1$, $\frac{1}{n(n - 1)} = \frac{1}{m(m + 1)}$, e la somma su $m \ge 1$ è ancora $1$.
3. Per la disuguaglianza di Cauchy-Schwarz e per le parti 1 e 2,
$$ \sum_{n \ne 0, 1} |c_n| \le \Big( \sum_{n \ne 0, 1} (n^2 - n) |c_n|^2 \Big)^{1/2} \Big( \sum_{n \ne 0, 1} \frac{1}{n^2 - n} \Big)^{1/2} = \Big( \frac{L^2 - 4\pi A}{4\pi^2} \Big)^{1/2} \sqrt2 . $$
Quindi i coefficienti di $z$ sono sommabili, e $z$ è la somma della sua serie per il @thm:fser-absolute-convergence. Quindi $|z(\theta) - c_0 - c_1 e^{i\theta}| \le \sum_{n \ne 0, 1} |c_n| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$.
:::

::: solution exr:fwrk-two-dimensions
1. La dimostrazione del @thm:fwrk-weyl-criterion si può ripetere. Dai rettangoli passi alle funzioni continue di periodo $1$ in ogni variabile con la continuità uniforme e le funzioni a gradini su una griglia di rettangoli. Le onde sono funzioni continue particolari. Per passare dalle onde alle funzioni continue, i prodotti $K_N(x, y) = F_N(2\pi x) F_N(2\pi y)$ sono non negativi con media $1$ su $[0, 1)^2$, e la loro massa all'esterno di un intorno di $(0, 0)$ tende a $0$. Così $K_N * f \to f$ uniformemente, come nella dimostrazione del @thm:fejr-good-kernel, e $K_N * f$ è un polinomio trigonometrico in due variabili. Per passare dalle funzioni continue ai rettangoli, racchiudi l'indicatrice di $[a, b) \times [c, d)$ tra i prodotti $g_-(x) h_-(y)$ e $g_+(x) h_+(y)$ delle funzioni unidimensionali della dimostrazione, tutte a valori in $[0, 1]$.
2. Se $(k, l) \ne (0, 0)$, allora $k\alpha + l\beta$ è irrazionale, altrimenti $1$, $\alpha$, $\beta$ sarebbero dipendenti. Le medie di $e^{2\pi i n (k\alpha + l\beta)}$ sono geometriche e tendono a $0$ per l'@eq:fwrk-geometric.
3. Con $k = 1$ e $l = -1$, $n\sqrt2 - n(\sqrt2 + 1) = -n$ è un intero, quindi ogni termine è $1$ e le medie valgono $1$. I punti stanno sulla retta $y = x$ modulo $1$.
:::

::: solution exr:fwrk-backward
1. I coefficienti $a_n(t)$ di $u(\cdot, t)$ devono soddisfare $a_n' = n^2 a_n$, poiché $-u_{\theta\theta}$ ha per coefficienti $n^2 a_n$. Con $a_n(0) = \hat f(n)$ ottieni $a_n(t) = e^{n^2 t} \hat f(n)$.
2. Vale $|f_N| \le \frac1N$, quindi $f_N \to 0$ uniformemente. La soluzione all'indietro è $\frac1N e^{N^2 t} \cos N\theta$, con valore massimo $\frac1N e^{N^2}$ in $t = 1$. Piccole variazioni dei dati provocano variazioni enormi della soluzione.
3. Sia $g = u(\cdot, T)$. Per la parte 1, $\hat g(n) = e^{n^2 T} \hat f(n)$, e $|\hat g(n)| \le \lVert g \rVert_2$ per la disuguaglianza di Bessel. Quindi $|\hat f(n)| \le \lVert g \rVert_2 e^{-n^2 T}$. Allora $\sum |n|^k |\hat f(n)| < \infty$ per ogni $k$. Quindi $f$, una temperatura iniziale continua, è la somma della sua serie per il @thm:fser-absolute-convergence, e per il @thm:uniform-limit-derivative la serie si può derivare termine per termine un numero qualsiasi di volte. Per $|\theta|$ i coefficienti $-\frac{2}{\pi n^2}$ con $n$ dispari non sono $O(e^{-n^2 T})$, e infatti $|\theta|$ non è derivabile in $0$.
:::

::: solution exr:fwrk-weyl-differencing
1. Sviluppa $\big| \sum_n u_n \big|^2 = \sum_{n, m} u_n \overline{u_m}$. I termini con $n = m$ danno $\sum |u_n|^2 \le N$. I termini con $n - m = h \ne 0$ danno $\sum_{h=1}^{N-1} 2 \operatorname{Re} \sum_{m=1}^{N-h} u_{m+h} \overline{u_m}$, e ogni parte reale è al più il valore assoluto.
2. $u_{n+h} \overline{u_n} = e^{2\pi i k ((n + h)^2 - n^2) \alpha} = e^{2\pi i k h^2 \alpha} r^n$ con $r = e^{4\pi i k h \alpha}$. La somma interna ha al più $N$ termini di valore assoluto $1$. Poiché $r \ne 1$, è al più $\frac{2}{|1 - r|} = \frac{1}{|\sin 2\pi k h \alpha|}$.
3. Sia $0 < \delta \le 1$ e $c = \frac1\pi \arcsin \delta$. Allora $|\sin 2\pi k h \alpha| < \delta$ esattamente quando la parte frazionaria di $2kh\alpha$ appartiene a $[0, c) \cup (1 - c, 1)$, a meno degli estremi. Per il @thm:fwrk-equidistribution applicato all'irrazionale $2k\alpha$, la proporzione di questi $h \le N$ tende a $2c$, che tende a $0$ con $\delta$. Per questi $h$ sfavorevoli maggiora la somma con $N$, per gli altri con $\frac1\delta$. La parte 1 dà $\frac{1}{N^2} \big| \sum_{n \le N} u_n \big|^2 \le \frac1N + 2 \cdot \frac{\#\{h \text{ sfavorevoli}\}}{N} + \frac{2}{N\delta}$. Nel limite la maggiorazione è $4c$ per ogni $\delta$, quindi le medie tendono a $0$ e si applica il @thm:fwrk-weyl-criterion.
:::

::: solution exr:fwrk-hurwitz
1. La velocità è $\frac{L}{2\pi}$, quindi $\frac{1}{2\pi} \int (x'^2 + y'^2) = \frac{L^2}{4\pi^2}$. L'identità di Parseval per serie reali dà $\frac{1}{2\pi} \int x'^2 = \frac12 \sum n^2 (a_n^2 + b_n^2)$, e lo stesso per $y'$. Per l'area, $A = \int x y' \, d\theta$ per la @prop:area-line-integral. La funzione $y'$ ha coefficienti $n d_n$ per $\cos n\theta$ e $-n c_n$ per $\sin n\theta$, e l'identità polarizzata dà $\frac{1}{2\pi} \int x y' = \frac12 \sum n (a_n d_n - b_n c_n)$.
2. Sviluppa il secondo membro. I quadrati danno $n^2 (a_n^2 + b_n^2) - 2n (a_n d_n - b_n c_n) + c_n^2 + d_n^2$, e l'ultimo termine aggiunge $(n^2 - 1)(c_n^2 + d_n^2)$. La somma è $n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2) - 2n (a_n d_n - b_n c_n)$, e la parte 1 dà $L^2 - 4\pi A$.
3. L'uguaglianza impone $c_n = d_n = 0$ per $n \ge 2$, quindi $a_n = b_n = 0$ per $n \ge 2$, e $d_1 = a_1$, $c_1 = -b_1$. Allora $x = \frac{a_0}{2} + a_1 \cos\theta + b_1 \sin\theta$ e $y = \frac{c_0}{2} - b_1 \cos\theta + a_1 \sin\theta$, una circonferenza. Nell'@eq:fwrk-deficit le stesse condizioni si scrivono $c_n = 0$ per $n \ne 0, 1$. La forma complessa richiede un termine per ogni $n$, la forma reale tre quadrati.
:::

::: solution exr:fwrk-counts-compute
1. I conteggi sono $501$ e $500002$. Il test con i numeri interi conta gli $n$ per cui $\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$ è pari, calcolando la parte intera della radice in modo esatto, e dà gli stessi numeri.
2. Le discrepanze sono $0.0147186$, $0.0016944$, $0.000264698$, $3.17697 \cdot 10^{-5}$ e $3.76123 \cdot 10^{-6}$. I valori di $N D_N / \log N$ sono $0.3196$, $0.2453$, $0.2874$, $0.2759$ e $0.2722$. Restano limitati: per $\sqrt2$, con la frazione continua $[1; 2, 2, \dots]$, la discrepanza è dell'ordine di $\log N / N$ [@kuipers1974, Capitolo 2].
:::

::: solution exr:fwrk-lean
Il lemma di Mathlib dà il coefficiente di $f$ con il termine al bordo $f(b) - f(a)$. L'ipotesi $f(b) = f(a)$ lo elimina e `field_simp` cancella i denominatori, usando $n \ne 0$ e $\pi \ne 0$.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open Complex Real Set MeasureTheory
open scoped Interval

example {a b : ℝ} (hab : a < b) {f f' : ℝ → ℂ} {n : ℤ} (hn : n ≠ 0)
    (hf : ∀ x, x ∈ [[a, b]] → HasDerivAt f (f' x) x)
    (hf' : IntervalIntegrable f' volume a b) (hper : f b = f a) :
    fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n := by
  have hn' : (n : ℂ) ≠ 0 := Int.cast_ne_zero.mpr hn
  have hpi : (π : ℂ) ≠ 0 := ofReal_ne_zero.mpr pi_ne_zero
  rw [fourierCoeffOn_of_hasDerivAt hab hn hf hf', hper, sub_self, mul_zero, zero_sub]
  field_simp
```

Per $b - a = 2\pi$ il fattore è $\frac{1}{in}$, cioè la regola $\widehat{f'}(n) = in \hat f(n)$ risolta rispetto a $\hat f(n)$. Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
