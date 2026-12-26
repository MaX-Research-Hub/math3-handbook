---
title: Serie di Fourier assolutamente convergenti
source: content/N8-fourier-analysis/03-l2-theory/05-ltwo-absolute.md
source_hash: "87b1acbf"
translator: agent
reviewed_by: ""
---

Quando $\sum_n |\hat f(n)| < \infty$, la serie di Fourier converge uniformemente a una funzione continua uguale a $f$ quasi ovunque (@thm:fser-absolute-convergence). Queste $f$ formano un'algebra. Se $\sum |\hat f(n)|$ e $\sum |\hat g(n)|$ sono finite, allora $fg$ ha coefficienti
$$ \widehat{fg}(n) = \sum_{m \in \mathbb{Z}} \hat f(m) \, \hat g(n - m) , \qquad \sum_n |\widehat{fg}(n)| \le \sum_m |\hat f(m)| \sum_k |\hat g(k)| , $$
per la parte 2 dell'@exr:ltwo-polarized, poiché $f$ e $g$ appartengono a $L^2(\mathbb{T})$ (@exr:ltwo-algebra). Con la norma $\sum_n |\hat f(n)|$ questa è l'algebra di Wiener, che N7, *Analisi funzionale* studia come algebra di Banach.

Il @thm:ltwo-sobolev-embedding mette $H^s(\mathbb{T})$ dentro l'algebra di Wiener per $s > \frac12$. La continuità non basta: esistono funzioni continue la cui serie di Fourier diverge in un punto (@thm:fejr-divergent), e queste non possono avere $\sum |\hat f(n)| < \infty$. Una condizione di regolarità enunciata senza derivate è la continuità di Hölder (@def:mcont-holder). Una funzione $f$ sulla circonferenza è di Hölder d'ordine $\alpha$ se $|f(x) - f(y)| \le C |x - y|^{\alpha}$ per ogni $x$ e $y$ reali, con $f$ intesa come funzione $2\pi$-periodica.

::: theorem thm:ltwo-bernstein (Teorema di Bernstein sulla convergenza assoluta) {lean="none: Mathlib has no Bernstein theorem on absolute convergence for Hölder functions"}
Sia $\frac12 < \alpha \le 1$ e sia $f$ di Hölder d'ordine $\alpha$ sulla circonferenza con costante $C$. Allora $\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$ e la serie di Fourier di $f$ converge assolutamente e uniformemente a $f$.
:::

Questo è il **teorema di Bernstein sulla convergenza assoluta** [@bernstein1914]. La dimostrazione maggiora l'energia dei coefficienti sui blocchi diadici $2^j \le |n| < 2^{j+1}$ con l'identità di Parseval, poi trasforma l'energia in una somma di valori assoluti con la disuguaglianza di Cauchy-Schwarz.

::: proof
Per $h > 0$ sia $g_h(\theta) = f(\theta + h) - f(\theta - h)$. Allora $|g_h| \le C (2h)^{\alpha}$ ovunque, e $\hat g_h(n) = (e^{inh} - e^{-inh}) \hat f(n) = 2 i \sin(nh) \hat f(n)$. L'identità di Parseval dà
$$ \sum_{n \in \mathbb{Z}} 4 \sin^2(nh) \, |\hat f(n)|^2 = \lVert g_h \rVert_2^2 \le C^2 (2h)^{2\alpha} . $$

Fissa $j \ge 0$ e sia $B_j$ l'insieme degli $n$ con $2^j \le |n| < 2^{j+1}$. Prendi $h = \pi / 2^{j+2}$. Per $n \in B_j$, $|n| h$ appartiene a $[\frac{\pi}{4}, \frac{\pi}{2})$, quindi $\sin^2(nh) \ge \frac12$. Se tieni solo questi $n$,
$$ \sum_{n \in B_j} |\hat f(n)|^2 \le \frac{C^2}{2} \Big( \frac{\pi}{2^{j+1}} \Big)^{2\alpha} . $$

Il blocco $B_j$ ha $2^{j+1}$ elementi, quindi la disuguaglianza di Cauchy-Schwarz dà
$$ \sum_{n \in B_j} |\hat f(n)| \le 2^{(j+1)/2} \Big( \sum_{n \in B_j} |\hat f(n)|^2 \Big)^{1/2} \le \frac{C \pi^{\alpha}}{\sqrt 2} \, 2^{(j+1)(1/2 - \alpha)} . $$
Poiché $\alpha > \frac12$, il secondo membro è una serie geometrica in $j$ con ragione $2^{1/2 - \alpha} < 1$. Somma su $j \ge 0$, aggiungi $|\hat f(0)|$ e ottieni $\sum_n |\hat f(n)| < \infty$. La serie converge a $f$ ovunque per il @thm:fser-absolute-convergence, poiché $f$ è continua.
:::

L'esponente $\frac12$ non si può abbassare [@katznelson2004, Capitolo I]. Il polinomio di Rudin-Shapiro $P_k$ ha $2^k$ coefficienti uguali a $\pm 1$, negli indici $0, \dots, 2^k - 1$, ed estremo superiore al più $2^{(k+1)/2}$. Quindi $e^{i 2^k \theta} P_k(\theta)$ ha i suoi $2^k$ coefficienti negli indici positivi del blocco $B_k$. Sia $f = \sum_{k \ge 0} 2^{-k} e^{i 2^k \theta} P_k$. La disuguaglianza di Bernstein $\lVert p' \rVert_\infty \le m \lVert p \rVert_\infty$, per i polinomi trigonometrici $p$ di grado $m$, maggiora le derivate dei termini. Grazie a questa, $f$ è di Hölder d'ordine $\frac12$, mentre $\sum |\hat f(n)| = \sum_k 1 = \infty$.

La funzione $f(\theta) = |\theta|^{0.6}$ su $[-\pi, \pi]$ è di Hölder d'ordine $0.6$, poiché $|x^{0.6} - y^{0.6}| \le |x - y|^{0.6}$ (@ex:mcont-powers). Non ha derivata in $0$. I suoi coefficienti sono dell'ordine di $|n|^{-1.6}$, quindi appartiene a $H^s(\mathbb{T})$ esattamente per $s < 1.1$, e il @thm:ltwo-sobolev-embedding si applica anche in questo caso. Per $n \ne 0$, integrando per parti ottieni
$$ \hat f(n) = -\frac{0.6}{\pi n} \int_0^{\pi} \theta^{-0.4} \sin(n\theta) \, d\theta < 0 , $$
poiché $\theta^{-0.4}$ decresce e l'integrale è una somma di archi di segno alterno e area decrescente. In $\theta = 0$ la serie dà $\sum_n \hat f(n) = f(0) = 0$, quindi
$$ \sum_{n \in \mathbb{Z}} |\hat f(n)| = 2 \hat f(0) = \frac{2}{2\pi} \int_{-\pi}^{\pi} |\theta|^{0.6} \, d\theta = \frac{\pi^{0.6}}{0.8} \approx 2.4843 . $$
La @fig:ltwo-holder confronta queste somme parziali con quelle dell'onda quadra, che crescono come $\frac{2}{\pi} \log N$.

::: figure fig:ltwo-holder {fig=n8-ltwo-holder width=0.95}
(a) La funzione $|\theta|^{0.6}$ su $[-\pi, \pi]$, di Hölder d'ordine $0.6$. (b) Le somme parziali $\sum_{|n| \le N} |\hat f(n)|$ per $N$ fino a $1000$, con asse $N$ logaritmico. Per $|\theta|^{0.6}$ crescono fino a $\pi^{0.6}/0.8 \approx 2.4843$ (linea tratteggiata). Per l'onda quadra crescono senza limite, come $\frac{2}{\pi} \log N$.
:::

L'algebra di Wiener ha una proprietà di invertibilità che Wiener dimostrò nei suoi lavori sui teoremi tauberiani [@wiener1932]. Se $\sum |\hat f(n)| < \infty$ e $f(\theta) \ne 0$ per ogni $\theta$, allora anche $1/f$ ha una serie di Fourier assolutamente convergente. Questo è il lemma di Wiener. I coefficienti di $1/f$ non hanno una formula finita in termini degli $\hat f(n)$, quindi una stima diretta non è possibile. La dimostrazione di Gelfand [@gelfand1941] individua gli ideali massimali dell'algebra di Wiener, che sono le valutazioni in un punto, e si trova in N7, *Analisi funzionale*. L'@exr:ltwo-wiener-inverse controlla il lemma per $2 + \cos \theta$.

::: check chk:ltwo-absolute
1. Calcola i coefficienti di $e_1 \cdot (1 + e_{-1})$ con la formula di convoluzione e controllali sviluppando il prodotto.
2. L'onda triangolare è di Hölder d'ordine $1$. Che cosa dà in questo caso il @thm:ltwo-bernstein, e che cosa dà la formula $|\hat f(n)| = \frac{2}{\pi n^2}$?
3. Quale ipotesi del @thm:ltwo-bernstein non è soddisfatta per l'onda quadra?
:::
