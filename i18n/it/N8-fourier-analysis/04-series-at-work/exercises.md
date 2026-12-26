---
title: Esercizi
source: content/N8-fourier-analysis/04-series-at-work/exercises.md
source_hash: "265c6ee2"
translator: agent
reviewed_by: ""
---

::: exercise exr:fwrk-ellipse {level=1}
Sia $z(\theta) = 2 \cos\theta + i \sin\theta$, l'ellisse con semiassi $2$ e $1$.

1. Trova i coefficienti $c_n$ di $z$ e l'area $A$ dall'@eq:fwrk-area.
2. Trova $\frac{1}{2\pi} \int_{-\pi}^{\pi} |z'|^2$ dall'@eq:fwrk-area e deduci $L \le 2\pi \sqrt{5/2} = 9.93459$ con la disuguaglianza di Cauchy-Schwarz. Perché non vale l'uguaglianza?
3. La lunghezza è $L = 9.68845$. Calcola $4\pi A/L^2$ e controlla il @thm:fwrk-isoperimetric.
:::

::: exercise exr:fwrk-third {level=1}
Sia $\alpha = \frac13$. Calcola le medie $\frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha}$ per $N = 3, 6, 9, \dots$ e per ogni intero $k$. Per quali $k$ la condizione (3) del @thm:fwrk-weyl-criterion non è soddisfatta? Trova un intervallo di lunghezza $\frac15$ che non contiene nessuna parte frazionaria di $n/3$.
:::

::: exercise exr:fwrk-cos3 {level=1}
Trova la soluzione dell'equazione del calore sulla circonferenza che parte da $f(\theta) = \cos 3\theta$. Dopo quanto tempo il suo valore massimo scende sotto $0.01$? Confronta con la condizione iniziale $\cos\theta$.
:::

::: exercise exr:fwrk-digit-seven {level=1}
Trova il limite della proporzione di $n \le N$ per cui $2^n$ inizia con la cifra $7$. Trova il limite della proporzione per cui $2^n$ inizia con le due cifre $12$.
:::

::: exercise exr:fwrk-deltoid {level=2}
Sia $z(\theta) = 2 e^{i\theta} + e^{-2i\theta}$, una curva con tre cuspidi.

1. Trova la sua area orientata dall'@eq:fwrk-area.
2. Dimostra che $|z'(\theta)| = 4 |\sin \frac{3\theta}{2}|$ e trova la sua lunghezza $L$.
3. Calcola $4\pi A/L^2$. La velocità si annulla nelle cuspidi. Quale passaggio della dimostrazione del @thm:fwrk-isoperimetric richiede una velocità che non si annulla, e perché qui la disuguaglianza vale comunque?
:::

::: exercise exr:fwrk-wirtinger-neumann {level=2}
Sia $f$ di classe $C^1$ su $[0, \pi]$ con $\int_0^\pi f = 0$. Prolunga $f$ a una funzione pari di periodo $2\pi$ e dimostra che $\int_0^\pi f^2 \le \int_0^\pi (f')^2$. Trova i casi di uguaglianza e confronta con la @prop:fwrk-wirtinger-interval, dove gli estremi sono $0$.
:::

::: exercise exr:fwrk-squares {level=2}
Il teorema delle differenze di van der Corput dice: se per ogni intero $h \ge 1$ la successione $x_{n+h} - x_n$ è uniformemente distribuita modulo $1$, allora lo è anche $x_n$ [@kuipers1974, Capitolo 1]. Puoi usarlo senza dimostrarlo.

1. Dimostra che $n^2 \alpha$ è uniformemente distribuita modulo $1$ per $\alpha$ irrazionale. Usa il @chk:fwrk-weyl.
2. Dimostra per induzione su $d \ge 1$ che $p(n)$ è uniformemente distribuita modulo $1$ quando $p$ è un polinomio reale di grado $d$ con coefficiente direttivo irrazionale. Scrivi il caso base e il passo induttivo.
:::

::: exercise exr:fwrk-log {level=2}
Sia $x_n = \log n$, il logaritmo naturale. Sia $c(N)$ il numero di $n \le N$ la cui parte frazionaria $\log n - \lfloor \log n \rfloor$ appartiene a $[0, \frac12)$.

1. Dimostra che $c(N)/N \to \frac{1}{1 + \sqrt e} = 0.37754$ lungo $N = \lfloor e^M \rfloor$, $M = 1, 2, \dots$
2. Dimostra che $c(N)/N \to \frac{\sqrt e}{1 + \sqrt e} = 0.62246$ lungo $N = \lfloor e^{M + 1/2} \rfloor$. Concludi che $\log n$ non è uniformemente distribuita modulo $1$.
:::

::: exercise exr:fwrk-energy {level=2}
Sia $f \in L^2(\mathbb{T})$ e $u(\cdot, t) = H_t * f$.

1. Dimostra con l'identità di Parseval che $\lVert u(\cdot, t) - \hat f(0) \rVert_2 \le e^{-t} \lVert f - \hat f(0) \rVert_2$.
2. Per $t > 0$ dimostra che $\frac{d}{dt} \lVert u(\cdot, t) \rVert_2^2 = -2 \lVert u_\theta(\cdot, t) \rVert_2^2$ e usa il @thm:fwrk-wirtinger per dare una seconda dimostrazione della parte 1.
:::

::: exercise exr:fwrk-block {level=2}
Sia $g(\theta) = \sum_{k \ge 0} a^k \cos(b^k \theta)$ con $0 < a < 1$ e un intero $b \ge 2$. Dimostra che $(T_{b^n - 1} - T_{b^{n-1} - 1}) * g = a^n \cos(b^n \theta)$ per $n \ge 1$. Dimostra che $T_N * g$ è una somma parziale della serie di $g$ esattamente quando l'intervallo $(N + 1, 2N + 2)$ non contiene nessuna potenza di $b$.
:::

::: exercise exr:fwrk-discrete-wirtinger {level=3}
Sia $n \ge 3$ e siano $x_0, \dots, x_{n-1}$ reali con $\sum_k x_k = 0$. Poni $x_n = x_0$.

1. Dimostra che $\sum_{k=0}^{n-1} (x_{k+1} - x_k)^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_{k=0}^{n-1} x_k^2$ usando la trasformata discreta di Fourier. Trova i casi di uguaglianza.
2. Poni $x_k = f(2\pi k/n)$ per una funzione $f$ di classe $C^1$ di periodo $2\pi$ e media $0$. Fai tendere $n$ all'infinito e ritrova il @thm:fwrk-wirtinger, supponendo che le somme convergano agli integrali.
:::

::: exercise exr:fwrk-stability {level=3}
Siano $C$, $L$, $A$ e $z$ come nella dimostrazione del @thm:fwrk-isoperimetric.

1. Dimostra che $n^2 - n \ge 2$ per ogni intero $n \ne 0, 1$ e deduci $\sum_{n \ne 0, 1} |c_n|^2 \le (L^2 - 4\pi A)/(8\pi^2)$.
2. Dimostra che $\sum_{n \ne 0, 1} \frac{1}{n^2 - n} = 2$.
3. Dimostra che $|z(\theta) - c_0 - c_1 e^{i\theta}| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$ per ogni $\theta$. Quindi una curva con difetto piccolo è uniformemente vicina a una circonferenza.
:::

::: exercise exr:fwrk-two-dimensions {level=3}
Una successione di punti $(x_n, y_n)$ del piano è uniformemente distribuita modulo $1$ se per ogni rettangolo $[a, b) \times [c, d) \subset [0, 1)^2$ la proporzione di $n \le N$ con le parti frazionarie nel rettangolo tende a $(b - a)(d - c)$.

1. Dimostra l'analogo del @thm:fwrk-weyl-criterion con le medie di $e^{2\pi i (k x_n + l y_n)}$, $(k, l) \ne (0, 0)$. Per la densità dei polinomi trigonometrici in due variabili, usa i prodotti $F_N(2\pi x) F_N(2\pi y)$ come buoni nuclei.
2. Siano $1$, $\alpha$ e $\beta$ linearmente indipendenti su $\mathbb{Q}$. Dimostra che $(n\alpha, n\beta)$ è uniformemente distribuita modulo $1$.
3. Dimostra che $(n\sqrt2, n(\sqrt2 + 1))$ non lo è.
:::

::: exercise exr:fwrk-backward {level=3}
L'equazione del calore inversa $u_t = -u_{\theta\theta}$ richiede le temperature passate.

1. Dimostra che una soluzione della forma @eq:fwrk-heat-series richiederebbe i coefficienti $e^{n^2 t} \hat f(n)$.
2. Sia $f_N(\theta) = \frac1N \cos N\theta$. Dimostra che $f_N \to 0$ uniformemente, mentre le soluzioni inverse a $t = 1$ hanno valori massimi $\frac1N e^{N^2}$.
3. Supponi che esista una soluzione con $u(\cdot, T) \in L^2(\mathbb{T})$ per un certo $T > 0$. Dimostra che $\hat f(n) = O(e^{-n^2 T})$, quindi $f$ ha derivate di ogni ordine. Concludi che per $f(\theta) = |\theta|$ su $[-\pi, \pi]$ non esiste una soluzione inversa.
:::

::: exercise exr:fwrk-weyl-differencing {level=4 source=weyl1916}
L'articolo di Weyl del 1916 maggiora una somma di numeri di valore assoluto $1$ con le somme dei prodotti di ogni numero con quelli che lo seguono a distanza fissa.

1. Sia $|u_n| \le 1$. Dimostra che $\big| \sum_{n=1}^{N} u_n \big|^2 \le N + 2 \sum_{h=1}^{N-1} \big| \sum_{n=1}^{N - h} u_{n+h} \overline{u_n} \big|$.
2. Sia $\alpha$ irrazionale, $k \ne 0$ e $u_n = e^{2\pi i k n^2 \alpha}$. Dimostra che le somme interne sono geometriche, con valore assoluto al più $\min\big( N, 1/|\sin 2\pi k h \alpha| \big)$.
3. Dato $\delta > 0$, usa il @thm:fwrk-equidistribution per dimostrare che la proporzione di $h \le N$ con $|\sin 2\pi k h \alpha| < \delta$ tende a un limite, e che questo limite tende a $0$ per $\delta \to 0$. Deduci che $n^2 \alpha$ è uniformemente distribuita modulo $1$, senza il teorema di van der Corput.
:::

::: exercise exr:fwrk-hurwitz {level=4 source=hurwitz1902}
Hurwitz scrisse la sua dimostrazione con serie reali. Sia una curva chiusa semplice di lunghezza $L$, che racchiude l'area $A$, percorsa in senso antiorario a velocità costante nel tempo $2\pi$, con $x = \frac{a_0}{2} + \sum_{n \ge 1} (a_n \cos n\theta + b_n \sin n\theta)$ e $y = \frac{c_0}{2} + \sum_{n \ge 1} (c_n \cos n\theta + d_n \sin n\theta)$.

1. Dimostra che $L^2 = 2\pi^2 \sum_{n \ge 1} n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2)$ e $A = \pi \sum_{n \ge 1} n (a_n d_n - b_n c_n)$.
2. Deduci l'identità di Hurwitz $L^2 - 4\pi A = 2\pi^2 \sum_{n \ge 1} \big( (n a_n - d_n)^2 + (n b_n + c_n)^2 + (n^2 - 1)(c_n^2 + d_n^2) \big)$.
3. Trova il caso di uguaglianza dall'identità e confronta con l'@eq:fwrk-deficit.
:::

::: exercise exr:fwrk-counts-compute {level=2 compute=true}
Usa il programma dell'@alg:fwrk-equidistribution con $\alpha = \sqrt2$.

1. Conta le parti frazionarie di $n\sqrt2$, $n \le N$, in $[0, \frac12)$ per $N = 1000$ e $N = 10^6$. Controlla i conteggi $501$ e $500002$ con gli interi: la parte frazionaria di $n\sqrt2$ appartiene a $[0, \frac12)$ esattamente quando $\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$ è pari.
2. Ordina le parti frazionarie $x_{(1)} \le \dots \le x_{(N)}$ e calcola $D_N = \max_i \max\big( \frac iN - x_{(i)}, x_{(i)} - \frac{i - 1}{N} \big)$ per $N = 10^2, 10^3, \dots, 10^6$. Questo è l'errore massimo dei conteggi sugli intervalli $[0, t)$. Fai una tabella di $N D_N / \log N$.
:::

::: exercise exr:fwrk-lean {level=2 lean=true}
In Lean con Mathlib, `fourierCoeffOn hab f n` è il coefficiente di $f$ su un intervallo $[a, b]$, e `fourierCoeffOn_of_hasDerivAt` mette in relazione i coefficienti di $f$ e di $f'$. Sia $f$ derivabile con derivata $f'$ in ogni punto di $[a, b]$, sia $f'$ integrabile e sia $f(b) = f(a)$. Per $n \ne 0$, dimostra che `fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n`. Per $b - a = 2\pi$ questa è la regola $\widehat{f'}(n) = in \hat f(n)$ della @prop:fser-derivative, usata nelle Sezioni 4.2 e 4.3.
:::

## Approfondimenti

- La dimostrazione di Hurwitz si fonda su $n^2 \ge n$. Spiega a un compagno di classe perché su questa semplice disuguaglianza si regge tutto il teorema isoperimetrico.
- Il criterio di Weyl sostituisce gli intervalli con le onde. Spiega perché le onde sono più facili da trattare degli intervalli.
- L'equazione del calore rende subito liscia la temperatura e non si può risolvere all'indietro nel tempo. Spiega entrambi i fatti con i fattori $e^{-n^2 t}$.
- Progetto: disegna la funzione di Weierstrass con $a = \frac12$ e $b = 2$, $3$ e $5$, e ingrandisci in un punto a tua scelta. Misura come l'altezza del grafico sopra un intervallo di ampiezza $h$ dipende da $h$ e metti in relazione l'esponente con $\log a/\log b$.
