---
title: Esercizi
source: content/N8-fourier-analysis/07-poisson-summation/exercises.md
source_hash: "966cfee9"
translator: agent
reviewed_by: ""
---

::: exercise exr:psum-exp {level=1}
Sia $f(x) = e^{-|x|}$. Dimostra che $f_{\mathrm{per}}(x) = \frac{\cosh(x - 1/2)}{\sinh(1/2)}$ per $0 \le x \le 1$, sommando due serie geometriche. Calcola $c_k(f_{\mathrm{per}})$ da questa formula e confronta con la @prop:psum-periodization-coefficients.
:::

::: exercise exr:psum-dual-lattice {level=1}
Sia $L$ il reticolo in $\mathbb{R}^2$ generato da $(1, 0)$ e $(\frac12, 1)$.

1. Trova $\operatorname{vol}(L)$ e una base di $L^*$. Controlla i quattro prodotti scalari dei vettori di base.
2. Dimostra che $L^*$ è $L$ ruotato di $90^\circ$. Che cosa dice il @thm:psum-lattice per $f(x) = e^{-\pi t|x|^2}$?
:::

::: exercise exr:psum-nyquist {level=1}
Trova la frequenza di Nyquist di $\cos(200\pi t) + \sin(300\pi t)$, con $t$ in secondi. Il segnale viene campionato $250$ volte al secondo. Trova una somma di onde, con frequenze di modulo al più $125$, che abbia gli stessi campioni.
:::

::: exercise exr:psum-coth-a {level=2}
Sia $a > 0$.

1. Dimostra che $\sum_{n \in \mathbb{Z}} \frac{1}{a^2 + n^2} = \frac{\pi}{a} \coth \pi a$.
2. Sottrai il termine $n = 0$, fai tendere $a \to 0$ e deduci che $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$.
:::

::: exercise exr:psum-zeta-four {level=2}
Sia $g = \Lambda * \Lambda$ con il triangolo $\Lambda$, così $\hat g(\xi) = \operatorname{sinc}(\xi)^4$. Applica la formula di somma di Poisson a $f(x) = 2g(2x)$, usa $g(0) = \frac23$ e trova $\sum_{k \ge 1} \frac{1}{k^4}$.
:::

::: exercise exr:psum-fejer {level=2}
Sia $N \ge 1$ un intero e $f(x) = N \operatorname{sinc}(Nx)^2$. Dimostra che $f_{\mathrm{per}}(x)$ è il nucleo di Fejér $\sum_{|k| < N} \big( 1 - \frac{|k|}{N} \big) e^{2\pi i k x}$. Dal caso $N = 1$ deduci che $\sum_{n \in \mathbb{Z}} \frac{1}{(x + n)^2} = \frac{\pi^2}{\sin^2 \pi x}$ per $x \notin \mathbb{Z}$, e trova $\sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2}$.
:::

::: exercise exr:psum-heat-small {level=2}
1. Dimostra che $H_t(\pi) = 2\sqrt{\pi/t} \, \sum_{k \ge 0} e^{-(2k+1)^2 \pi^2/(4t)}$ e calcola $H_{0.1}(\pi)$ con tre cifre.
2. Dimostra che $0 < H_t(\theta) - \sqrt{\pi/t} \; e^{-\theta^2/(4t)} \le H_t(\pi)$ per $|\theta| \le \pi$.
3. Un computer con sedici cifre somma la serie di Fourier di $H_{0.1}(\pi)$. Quante cifre esatte può raggiungere?
:::

::: exercise exr:psum-gauss-small {level=2}
Calcola $G(3)$ a mano. Per $p = 7$ sia $\eta = \zeta + \zeta^2 + \zeta^4$ con $\zeta = e^{2\pi i/7}$. Trova $\eta + \overline\eta$ e $\eta\overline\eta$, stabilisci il segno di $\operatorname{Im} \eta$ e trova $G(7)$. Confronta entrambi con la @prop:psum-gauss-sum.
:::

::: exercise exr:psum-sine-own {level=2}
Sia $f(x) = A \sin(2\pi\nu x + \varphi)$ con $\nu > 0$, campionato nei punti $\frac nW$.

1. Trova i campioni per $W = \nu$, la frequenza dell'onda stessa. Che cosa mostrano?
2. Trova i campioni per $W = 2\nu$ e trova due onde diverse di frequenza $\nu$ con gli stessi campioni.
3. Sia $W > 2\nu$. Dimostra che $f(0)$ e $f(\frac1W)$ determinano $A \sin\varphi$ e $A \cos\varphi$, e quindi l'onda.
:::

::: exercise exr:psum-poisson-variation {level=3}
Sia $f$ di classe $C^1$ su $\mathbb{R}$ con $f, f' \in L^1(\mathbb{R})$. Non c'è alcuna ipotesi su $\hat f$.

1. Dimostra che $|f(x)| \le \int_n^{n+1} (|f| + |f'|)$ per $n \le x \le n + 1$. Deduci che $\sum_n f(x + n)$ converge assolutamente e uniformemente su $[0, 1]$.
2. Dimostra che $|f_{\mathrm{per}}(b) - f_{\mathrm{per}}(a)| \le \int_a^b \sum_n |f'(x + n)| \, dx$, e quindi che $f_{\mathrm{per}}$ ha variazione limitata su $[0, 1]$.
3. Concludi che $\sum_n f(n) = \lim_{K \to \infty} \sum_{|k| \le K} \hat f(k)$.
:::

::: exercise exr:psum-theta-hermite {level=3}
1. Sia $f \in \mathcal{S}(\mathbb{R})$ con $\hat f = \lambda f$ e $\lambda \ne 1$. Dimostra che $\sum_n f(n) = 0$.
2. Per l'@exr:ftr-derivative-gaussian, $h(x) = (x^2 - \frac{1}{4\pi}) e^{-\pi x^2}$ ha $\hat h = -h$. Deduci che $\vartheta'(1) = -\frac14 \vartheta(1)$.
3. Dimostra che $\varphi(u) = e^{u/2} \vartheta(e^{2u})$ è una funzione pari di $u \in \mathbb{R}$, e ritrova la parte 2 da $\varphi'(0) = 0$.
:::

::: exercise exr:psum-lattice-theta {level=3}
Per un reticolo $L$ in $\mathbb{R}^n$ e $\operatorname{Re} z > 0$ sia $\vartheta_L(z) = \sum_{v \in L} e^{-\pi z|v|^2}$.

1. Dimostra che $\vartheta_{L^*}(\frac1t) = \operatorname{vol}(L) \, t^{n/2} \, \vartheta_L(t)$ per $t > 0$. Deduci che $t^{n/2} \vartheta_L(t) \to \frac{1}{\operatorname{vol}(L)}$ per $t \to 0$.
2. Sia $L^* = L$ e sia $|v|^2$ un intero pari per ogni $v \in L$. Dimostra che $\vartheta_L(\frac{1}{z + i}) = (\sqrt{z + i})^n \, \vartheta_L(z)$.
3. L'applicazione $z \mapsto \frac{1}{z + i}$ dà l'identità quando viene applicata tre volte, e fissa $e^{-\pi i/6}$. Deduci dalla parte 2 che $n$ è un multiplo di $8$.
:::

::: exercise exr:psum-oversampling {level=3}
Sia $f$ continua e a banda limitata su $[-\frac12, \frac12]$, e sia $W > 1$. Sia $\hat\kappa$ uguale a $1$ su $[-\frac12, \frac12]$, $0$ per $|\xi| \ge W - \frac12$, e lineare negli intervalli intermedi.

1. Dimostra che $\kappa(x) = W \operatorname{sinc}(Wx) \operatorname{sinc}((W - 1)x)$, scrivendo $\hat\kappa$ come convoluzione di due rettangoli.
2. Dimostra che $f(x) = \frac1W \sum_n f(\frac nW) \, \kappa(x - \frac nW)$, con convergenza assoluta.
3. Per un $x$ fissato, confronta l'errore della somma su $|n| \le N$ con quello dell'@eq:psum-sampling. Dimostra che è $O(N^{-3/2})$, mentre il ragionamento per l'@eq:psum-sampling dà $O(N^{-1/2})$.
:::

::: exercise exr:psum-zeta-general {level=3}
Sia $f \in \mathcal{S}(\mathbb{R})$ pari, e sia $M_f(s) = \int_0^\infty f(t) t^{s-1} \, dt$ per $\operatorname{Re} s > 0$.

1. Per $\operatorname{Re} s > 1$ dimostra che $\zeta(s) M_f(s) = \int_0^\infty \sum_{n \ge 1} f(nt) \, t^{s-1} \, dt$.
2. Usa $\sum_n f(nt) = \frac1t \sum_k \hat f(\frac kt)$ su $(0, 1)$ per dimostrare che
$$ \zeta(s) M_f(s) = \int_1^\infty \sum_{n \ge 1} \big( f(nt) t^{s-1} + \hat f(nt) t^{-s} \big) \, dt + \frac{\hat f(0)}{2(s - 1)} - \frac{f(0)}{2s} . $$
3. Deduci che $\zeta(s) M_f(s) = \zeta(1 - s) M_{\hat f}(1 - s)$ per $0 < \operatorname{Re} s < 1$. Che cosa ottieni per $f(x) = e^{-\pi x^2}$?
:::

::: exercise exr:psum-shannon {level=4 source=shannon1949b}
Il Teorema 1 di Shannon dice che una funzione del tempo senza frequenze superiori a $F$ cicli al secondo è determinata dalle sue ordinate nei punti distanti $\frac{1}{2F}$ secondi.

1. Deduci questo dal @thm:psum-sampling. Indica quali funzioni copre il ragionamento di Shannon e dove usa che $\hat f$ si annulla fuori dalla banda.
2. Supponi che solo i campioni in $\frac{n}{2F}$ con $1 \le n \le 2FT$ siano diversi da $0$, dove $2FT$ è un intero. Dimostra che queste funzioni formano uno spazio di dimensione $2FT$, e che $\int |f|^2$ è $\frac{1}{2F}$ volte il quadrato della distanza del vettore dei campioni da $0$.
3. Shannon aggiunge, senza dimostrazione, che i valori di $f$ e $f'$ in ogni altro punto di campionamento sono sufficienti. Dimostralo.
:::

::: exercise exr:psum-jacobi {level=4 source=jacobi1829}
La teoria di Jacobi usa tre serie theta. Per $t > 0$ sia $\vartheta_3 = \vartheta$, $\vartheta_2(t) = \sum_n e^{-\pi (n + 1/2)^2 t}$ e $\vartheta_4(t) = \sum_n (-1)^n e^{-\pi n^2 t}$.

1. Dimostra che $\vartheta_4(\frac1t) = \sqrt t \, \vartheta_2(t)$.
2. Ordina le coppie $(m, n)$ in $\vartheta_3(t)^2$ e $\vartheta_4(t)^2$ per la parità di $m + n$. Dimostra che $\vartheta_3(t)^2 + \vartheta_4(t)^2 = 2\vartheta_3(2t)^2$ e $\vartheta_3(t)^2 - \vartheta_4(t)^2 = 2\vartheta_2(2t)^2$. Dimostra nello stesso modo che $\vartheta_2(t)^2 = 2\vartheta_2(2t) \vartheta_3(2t)$.
3. Deduci l'identità di Jacobi $\vartheta_3^4 = \vartheta_2^4 + \vartheta_4^4$.
:::

::: exercise exr:psum-theta-compute {level=2 compute=true}
Scrivi un programma che calcoli $\vartheta(t)$ dai termini $|n| \le N$ della sua serie, e anche come $t^{-1/2} \vartheta(\frac1t)$ dai termini $|n| \le N'$. Per $t = 0.01$, $0.1$ e $1$, trova il più piccolo $N$ e $N'$ per cui l'errore è inferiore a $5 \cdot 10^{-10}$. Stampa $\vartheta(t)$ e $\sqrt t \, \vartheta(t)$ per $t = 0.01$ da entrambe le somme.
:::

::: exercise exr:psum-lean {level=2 lean=true}
Mathlib ha la legge della funzione theta come `Real.tsum_exp_neg_mul_int_sq`: per `0 < a` scrive la somma di `Real.exp (-π * a * n ^ 2)` sugli interi come `1 / a ^ (1 / 2 : ℝ)` moltiplicato per la somma di `Real.exp (-π / a * n ^ 2)`. Enuncia e dimostra in Lean la forma $\sqrt a \, \sum_n e^{-\pi a n^2} = \sum_n e^{-\pi n^2/a}$ con `√a`.
:::

## Approfondimenti

- I punti di $\mathbb{Z}$ non possono distinguere un'onda di frequenza $k$ da una costante. Spiega a un compagno come questa sola osservazione sia alla base della formula di somma di Poisson, della formula dei trapezi e dell'aliasing delle frequenze.
- In un film le ruote di un'automobile possono sembrare girare all'indietro. Spiega questo fenomeno con il @cor:psum-aliasing.
- Progetto: registra o calcola un segnale con una frequenza massima nota. Campionalo sopra e sotto la sua frequenza di Nyquist, ricostruiscilo con l'@alg:psum-sampling e presenta i risultati.
