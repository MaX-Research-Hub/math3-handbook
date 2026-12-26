---
title: Una seconda dimostrazione della completezza
source: content/N8-fourier-analysis/03-l2-theory/02-ltwo-completeness.md
source_hash: "854be698"
translator: agent
reviewed_by: ""
---

Sia $\mathcal{T}_N$ lo spazio dei polinomi trigonometrici di grado al più $N$, generato dai vettori ortonormali $e_{-N}, \dots, e_N$. Per $f \in L^2(\mathbb{T})$, la somma parziale $S_N f = \sum_{|n| \le N} \langle e_n, f \rangle e_n$ è la proiezione ortogonale di $f$ su $\mathcal{T}_N$. Quindi $f - S_N f$ è ortogonale a $\mathcal{T}_N$ e per ogni $P \in \mathcal{T}_N$ il teorema di Pitagora dà
$$ \lVert f - P \rVert_2^2 = \lVert f - S_N f \rVert_2^2 + \lVert S_N f - P \rVert_2^2 , \qquad \lVert f \rVert_2^2 = \sum_{|n| \le N} |\hat f(n)|^2 + \lVert f - S_N f \rVert_2^2 . $$ {#eq:ltwo-projection}
La prima identità dice che $S_N f$ è la migliore approssimazione di $f$ in $\mathcal{T}_N$. La seconda dà la disuguaglianza di Bessel $\sum_n |\hat f(n)|^2 \le \lVert f \rVert_2^2$ (@prop:hilb-bessel, e @prop:cip-bessel in A2). L'uguaglianza vale esattamente per $\lVert f - S_N f \rVert_2 \to 0$.

N7 ha ottenuto questo limite dalla densità dei polinomi trigonometrici, che viene dal teorema di Stone-Weierstrass. Il Capitolo 2 dà direttamente un polinomio trigonometrico vicino a $f$: la media di Fejér $\sigma_N f$ della @def:fejr-cesaro-mean appartiene a $\mathcal{T}_N$, per l'@eq:fejr-fejer-mean.

::: theorem thm:ltwo-parseval-fejer (Identità di Parseval dalle medie di Fejér)
Sia $f \in L^2(\mathbb{T})$.

1. $\lVert f - S_N f \rVert_2 \le \lVert f - \sigma_N f \rVert_2$, ed entrambi tendono a $0$.
2. $\lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2$.
3. Se $\hat f(n) = 0$ per ogni $n$, allora $f = 0$ quasi ovunque. Quindi il sistema $(e_n)_{n \in \mathbb{Z}}$ è completo in $L^2(\mathbb{T})$.
:::

::: proof
Parte 1: la disuguaglianza è la prima identità dell'@eq:ltwo-projection con $P = \sigma_N f$. La parte 2 del teorema di Fejér (@thm:fejr-fejer), con $p = 2$, dà $\lVert f - \sigma_N f \rVert_2 \to 0$. La parte 2 segue dalla parte 1 e dalla seconda identità dell'@eq:ltwo-projection. La parte 3 segue dalla parte 2.
:::

::: lean thm:ltwo-parseval-fejer
:::

La dimostrazione richiede solo che i nuclei di Fejér siano buoni nuclei (@def:fejr-good-kernel), come mostra la @prop:fejr-fejer-formula. A2, *Algebra lineare avanzata*, ha calcolato le somme di $|c_k|^2$ per l'onda a dente di sega, che restano sotto $\frac{\pi^2}{12}$ (@fig:cip-bessel-bars), e ha lasciato all'analisi la dimostrazione che lo raggiungono. La parte 2 è quella dimostrazione.

La @fig:ltwo-fejer confronta i due errori per l'onda quadra $f$. Il quadrato dell'errore di $S_N f$ è l'energia dei coefficienti con $|n| > N$. I coefficienti di $f - \sigma_N f$ sono $\frac{|n|}{N + 1} \hat f(n)$ per $|n| \le N$ e $\hat f(n)$ per $|n| > N$, quindi il suo errore è maggiore.

::: figure fig:ltwo-fejer {fig=n8-ltwo-fejer width=0.95}
(a) Gli errori $\lVert f - S_N f \rVert_2$ (punti) e $\lVert f - \sigma_N f \rVert_2$ (cerchi) per l'onda quadra $f$ e $N = 1, \dots, 40$. Per $N = 1$ valgono $0.4352$ e $0.6262$. (b) Gli stessi errori moltiplicati per $\sqrt N$, fino a $N = 400$, che tendono a $\frac{2}{\pi} \approx 0.6366$ e $\frac{2\sqrt2}{\pi} \approx 0.9003$.
:::

Quindi per l'onda quadra entrambi gli errori decrescono come $N^{-1/2}$, e la media di Fejér perde un fattore vicino a $\sqrt2$. In cambio converge uniformemente per $f$ continua, cosa che $S_N f$ non fa (@thm:fejr-divergent).

Anche il prodotto scalare ha una serie. L'identità di Parseval per $f$ è il caso $g = f$.

::: proposition prop:ltwo-polarized (Identità di Parseval per i prodotti scalari)
Siano $f, g \in L^2(\mathbb{T})$. Allora $\sum_n |\hat f(n)| \, |\hat g(n)| \le \lVert f \rVert_2 \lVert g \rVert_2$, e
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta = \sum_{n \in \mathbb{Z}} \overline{\hat f(n)} \, \hat g(n) . $$ {#eq:ltwo-polarized}
:::

::: proof
La maggiorazione è la disuguaglianza di Cauchy-Schwarz per successioni, insieme alla disuguaglianza di Bessel. Per l'ortonormalità, $\langle S_N f, S_N g \rangle = \sum_{|n| \le N} \overline{\hat f(n)} \hat g(n)$. Per la parte 1 del @thm:ltwo-parseval-fejer, $S_N f \to f$ e $S_N g \to g$ in $L^2(\mathbb{T})$. Il prodotto scalare è continuo, per la disuguaglianza di Cauchy-Schwarz, quindi il primo membro tende a $\langle f, g \rangle$.
:::

::: lean prop:ltwo-polarized
:::

L'@exr:ltwo-polarized ricava l'@eq:ltwo-polarized dall'@eq:ltwo-parseval per polarizzazione, come fa la parte 4 del @thm:hilb-parseval.

::: check chk:ltwo-completeness
1. Perché $\lVert f - S_N f \rVert_2$ è una funzione decrescente di $N$?
2. Usa l'@eq:ltwo-polarized per calcolare $\frac{1}{2\pi} \int_{-\pi}^{\pi} |\theta| \operatorname{sign} \theta \, d\theta$ dai coefficienti. Perché la risposta è chiara anche senza i coefficienti?
3. Quale proprietà del nucleo di Fejér usa la dimostrazione del @thm:ltwo-parseval-fejer che manca al nucleo di Dirichlet?
:::
