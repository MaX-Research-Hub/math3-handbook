---
title: Il teorema di de Moivre e Laplace
source: content/P1-probability/11-central-limit-theorem/03-clt-de-moivre.md
source_hash: "af9609c7"
translator: agent
reviewed_by: ""
---

Il primo caso del teorema del limite centrale fu la legge binomiale. Nel 1733 Abraham de Moivre trovò la curva normale come limite delle probabilità binomiali per $p = \frac12$, e pubblicò il risultato nella seconda edizione del suo libro [@demoivre1738]. Laplace lo estese a ogni $p$ nel 1812 [@laplace1812]. La dimostrazione non richiede nuovi strumenti: è la formula di Stirling (@thm:stirling) e uno sviluppo di Taylor del logaritmo. Dà anche più del teorema generale, perché descrive ogni singola probabilità $\mathbb{P}(S_n = k)$.

Fissa $0 < p < 1$ e poni $q = 1 - p$. Sia $S_n$ binomiale con parametri $n$ e $p$ (@def:binomial), con media $np$ e varianza $npq$. Scrivi $\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$ per la densità normale standard, e
$$ x_k = \frac{k - np}{\sqrt{npq}} $$
per il valore standardizzato di $k$. Due valori vicini $x_k$ e $x_{k+1}$ distano $h = \frac{1}{\sqrt{npq}}$.

::: theorem thm:de-moivre-laplace (de Moivre e Laplace)
Sia $S_n$ binomiale con parametri $n$ e $p \in (0, 1)$, sia $q = 1 - p$ e sia $Z_n = \frac{S_n - np}{\sqrt{npq}}$.

1. Forma locale. Per ogni $A > 0$,
$$ \max_{k \,:\, |x_k| \le A} \Big| \frac{\sqrt{npq} \; \mathbb{P}(S_n = k)}{\varphi(x_k)} - 1 \Big| \to 0 \quad \text{per } n \to \infty . $$ {#eq:clt-local}
2. Forma integrale. Per ogni $a < b$, $\mathbb{P}(a \le Z_n \le b) \to \Phi(b) - \Phi(a)$. Per ogni reale $x$, $\mathbb{P}(Z_n \le x) \to \Phi(x)$.
:::

::: lean thm:de-moivre-laplace
:::

La forma locale dice che $\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$: la barra in $k$ ha quasi l'altezza della densità normale con media $np$ e varianza $npq$. Il rapporto tra i due tende a 1, uniformemente per $k$ entro $A$ deviazioni standard dalla media.

::: proof
Forma locale. In questa dimostrazione, $o(1)$ è una quantità che tende a 0 al crescere di $n$, uniformemente rispetto ai $k$ con $|x_k| \le A$. Sia $x = x_k$, quindi $k = np + x\sqrt{npq}$ e $n - k = nq - x\sqrt{npq}.$ Allora $\frac kn \to p$ e $\frac{n - k}{n} \to q$ uniformemente, perché $|x| \le A$. In particolare, $k$ e $n - k$ tendono all'infinito.

La formula di Stirling dà $m! = \sqrt{2\pi m} \, (m/e)^m (1 + o(1))$ per $m \to \infty$. Applicala a $n!$, $k!$ e $(n - k)!$ in $\mathbb{P}(S_n = k) = \frac{n!}{k! \, (n-k)!} p^k q^{n-k}$. Le potenze di $e$ si cancellano, poiché $k + (n - k) = n$, e
$$ \mathbb{P}(S_n = k) = \sqrt{\frac{n}{2\pi k (n - k)}} \; \Big(\frac{np}{k}\Big)^k \Big(\frac{nq}{n - k}\Big)^{n-k} (1 + o(1)) . $$
La radice quadrata è $\frac{1}{\sqrt{2\pi npq}} (1 + o(1))$, perché $\frac{k(n - k)}{n^2} \to pq$ uniformemente.

Per le due potenze, poni $k = np(1 + u)$ e $n - k = nq(1 + v)$, con
$$ u = x \sqrt{\frac{q}{np}} , \qquad v = -x \sqrt{\frac{p}{nq}} . $$
Tutti e due i numeri $|u|$ e $|v|$ sono al più $\frac{c}{\sqrt n}$ con una costante $c$ che dipende da $A$, $p$ e $q$. Il logaritmo delle potenze è
$$ L = -np(1 + u) \ln(1 + u) - nq(1 + v) \ln(1 + v) . $$
La funzione $g(u) = (1 + u)\ln(1 + u)$ ha $g(0) = 0$, $g'(0) = 1$, $g''(0) = 1$ e una derivata terza limitata su $[-\frac12, \frac12]$. Per il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), $g(u) = u + \frac{u^2}{2} + r(u)$ con $|r(u)| \le C|u|^3$ per $|u| \le \frac12$. Ora raccogli i termini:

1. I termini lineari si cancellano: $np \, u + nq \, v = x\sqrt{npq} - x\sqrt{npq} = 0$.
2. I termini quadratici danno $\frac12 (np \, u^2 + nq \, v^2) = \frac12 (x^2 q + x^2 p) = \frac{x^2}{2}$.
3. I resti sono al più $C(np|u|^3 + nq|v|^3) \le \frac{2Cc^3}{\sqrt n}$.

Quindi $L = -\frac{x^2}{2} + o(1)$, e $e^L = e^{-x^2/2}(1 + o(1))$. Insieme alla radice quadrata, $\mathbb{P}(S_n = k) = \frac{1}{\sqrt{npq}} \varphi(x_k) (1 + o(1))$, che è @eq:clt-local.

Forma integrale. L'evento $a \le Z_n \le b$ è l'evento che $S_n = k$ per un $k$ con $a \le x_k \le b$. Poni $A = \max(|a|, |b|)$. Per la forma locale,
$$ \mathbb{P}(a \le Z_n \le b) = \sum_{a \le x_k \le b} h \, \varphi(x_k) \, (1 + o(1)) . $$
I punti $x_k$ in $[a, b]$ formano una griglia con passo $h \to 0$. Quindi $\sum h\varphi(x_k)$ è una somma di Riemann per $\int_a^b \varphi$, e tende a $\Phi(b) - \Phi(a)$. Il fattore $1 + o(1)$ modifica la somma al più di $o(1)$ volte una quantità limitata.

Per $\mathbb{P}(Z_n \le x)$, sia $A > |x|$. La disuguaglianza di Chebyshev (@thm:chebyshev-inequality) dà $\mathbb{P}(Z_n < -A) \le \frac{1}{A^2}$, e $\Phi(-A) \le \frac{1}{A^2}$ per lo stesso motivo. Quindi
$$ |\mathbb{P}(Z_n \le x) - \Phi(x)| \le |\mathbb{P}(-A \le Z_n \le x) - (\Phi(x) - \Phi(-A))| + \frac{2}{A^2} . $$
Il primo termine tende a 0, quindi il limite superiore del primo membro è al più $\frac{2}{A^2}$. Poiché $A$ è arbitrario, il primo membro tende a 0.
:::

La dimostrazione mostra anche la grandezza dell'errore. Il resto nel passo 3 è dell'ordine di $\frac{|x|^3}{\sqrt n}$. Il suo segno segue quello di $x^3(q - p)$ e il resto è 0 a questo ordine quando $p = \frac12$. Quindi l'approssimazione è migliore per le monete simmetriche, e migliore vicino alla media che nelle code. La @fig:clt-de-moivre confronta le due per $p = 0.3$.

::: figure fig:clt-de-moivre {fig=p1-de-moivre width=1}
Le probabilità binomiali $\mathbb{P}(S = k)$ per $p = 0.3$ come barre, con la densità normale di media $np$ e varianza $np(1 - p)$. A sinistra: $n = 10$; la massima differenza tra una barra e la curva è $0.0168$, e il rapporto barra/curva alla media è $0.969$. A destra: $n = 100$; la differenza è $0.0018$ e il rapporto è $0.997$. Le barre per $n = 10$ sono asimmetriche a destra; per $n = 100$ l'asimmetria è piccola.
:::

::: example ex:clt-tosses (Diecimila lanci)
Lancia una moneta equilibrata 10000 volte. Il numero $S$ di teste ha media 5000 e deviazione standard $\sqrt{10000 \cdot \frac14} = 50$. La forma integrale dà
$$ \mathbb{P}(4950 \le S \le 5050) = \mathbb{P}(-1 \le Z \le 1) \approx \Phi(1) - \Phi(-1) \approx 0.6827 . $$
Il valore esatto è $0.6875$. La differenza deriva dai due valori estremi 4950 e 5050: ognuno ha probabilità $\frac{1}{50}\varphi(1) \approx 0.0048$, e l'integrale conta solo metà di ognuno. La @sec:clt-uses corregge questo con la correzione di continuità. Nell'@ex:lln-poll la legge debole richiedeva migliaia di lanci per una maggiorazione grossolana. Qui un valore di $\Phi$ dà tre cifre esatte.
:::

## La tavola di Galton

Nel 1889 Francis Galton descrisse una macchina che mostra il teorema [@galton1889]. Le palline cadono attraverso un triangolo di perni. A ogni perno una pallina va a sinistra o a destra con probabilità $\frac12$, e dopo $n$ file cade in uno degli $n + 1$ contenitori. Una pallina cade nel contenitore $k$ quando va a destra $k$ volte, quindi il suo contenitore è binomiale con parametri $n$ e $\frac12$. Le altezze delle pile nei contenitori seguono la curva della forma locale. Una **tavola di Galton** è una macchina di questo tipo, oppure la sua simulazione.

::: algorithm alg:galton-board (Tavola di Galton)
Input: il numero $n$ di file e il numero $m$ di palline. Output: i conteggi $c_0, \ldots, c_n$ dei contenitori.
1. poni $c_k = 0$ per $k = 0, \ldots, n$
2. per $b = 1, \ldots, m$:
3. | poni $k = 0$
4. | per $r = 1, \ldots, n$: con probabilità $\frac12$, poni $k = k + 1$
5. | poni $c_k = c_k + 1$
6. restituisci $c_0, \ldots, c_n$
:::

::: lean alg:galton-board
:::

La funzione Go `Board` in `examples/P1/galton` è l'algoritmo. Una chiamata `rng.IntN(2)` è una moneta equilibrata.

```go file=examples/P1/galton/galton.go region=board
counts := make([]int, rows+1)
for b := 0; b < balls; b++ {
    k := 0 // the number of steps to the right
    for r := 0; r < rows; r++ {
        if rng.IntN(2) == 1 {
            k++
        }
    }
    counts[k]++
}
return counts
```

Ogni conteggio $c_k$ è binomiale con parametri $m$ e $\binom{n}{k}2^{-n}$, quindi la sua media è $m\binom nk 2^{-n}$. La @fig:clt-galton-board mostra una tavola con 12 file e 1000 palline. Il test del pacchetto fa cadere 10000 palline attraverso 12 file e confronta i conteggi con le loro medie con la statistica chi-quadrato $\sum_k \frac{(c_k - e_k)^2}{e_k}$. Il valore è $14.68$, ben sotto $32.9$, la soglia che una tavola corretta supera con probabilità $0.001$.

::: figure fig:clt-galton-board {fig=p1-galton-board width=1}
(a) Una tavola di Galton con 12 file di perni. Il percorso disegnato va a destra 5 volte e finisce nel contenitore 5. (b) I conteggi di 1000 palline simulate come istogramma, i conteggi attesi $1000 \binom{12}{k} 2^{-12}$ come punti e 1000 volte la densità normale con media 6 e varianza 3. Il contenitore 6 ha 231 palline contro il valore atteso $225.6$, e il contenitore 5 ne ha 203 contro $193.4$.
:::

::: pitfall pit:clt-small-p (Un p piccolo richiede un n grande)
L'approssimazione è scarsa quando $np$ o $nq$ è piccolo, anche per un $n$ grande. Sia $n = 1000$ e $p = 0.002$, quindi la media è 2 e la deviazione standard è $1.413$. La curva normale mette parecchia massa sotto 0, dove la legge binomiale non ne ha nessuna. L'approssimazione normale dà $\mathbb{P}(S \ge 8) \approx 4.95 \cdot 10^{-5}$, ma il valore esatto è $0.00108$, maggiore di un fattore 22. La legge di Poisson con media 2 (@thm:poisson-limit) dà $0.00110$. Una regola pratica diffusa richiede $npq \ge 10$ prima di usare la curva normale per la legge binomiale.
:::

::: check chk:clt-de-moivre
1. Usa la forma locale per approssimare la probabilità di esattamente 50 teste in 100 lanci di una moneta equilibrata.
2. Per quale $p$ il resto nel punto 3 della dimostrazione si annulla all'ordine $\frac{1}{\sqrt n}$, e perché?
3. Una tavola di Galton ha 20 file. Tra quali due contenitori cade circa il 95% delle palline?
:::
