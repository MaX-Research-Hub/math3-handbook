---
title: Onde
source: content/N8-fourier-analysis/01-fourier-series/01-fser-examples.md
source_hash: "335ecce7"
translator: agent
reviewed_by: ""
---

Nel 1807 Joseph Fourier presentò una memoria sul flusso di calore all'Accademia di Parigi. La sua affermazione principale era che una funzione arbitraria su un intervallo è una somma di seni e coseni. Il suo libro del 1822 sviluppa questa idea [@fourier1822].

## Calore in un anello

Prendi un sottile anello di metallo e sia $u(\theta, t)$ la temperatura all'angolo $\theta$ al tempo $t$. Con unità opportune, il flusso di calore lungo l'anello dà l'equazione
$$ \frac{\partial u}{\partial t} = \frac{\partial^2 u}{\partial \theta^2} , $$ {#eq:fser-heat}
e $u$ ha periodo $2\pi$ in $\theta$. Per ogni intero $n$, la funzione $e^{-n^2 t} e^{i n \theta}$ è una soluzione, e lo è anche ogni somma finita
$$ u(\theta, t) = \sum_{|n| \le N} c_n e^{-n^2 t} e^{i n \theta} . $$
Al tempo $0$ questa somma è il [[trigonometric-polynomial|polinomio trigonometrico]] $\sum c_n e^{i n \theta}$. Se la temperatura iniziale è una somma di questo tipo, ogni onda decade con il proprio fattore $e^{-n^2 t}$.

La domanda di Fourier è quali temperature iniziali siano somme di questo tipo, con infiniti termini. La stessa domanda era nata nel XVIII secolo per la corda vibrante, i cui moti sono somme delle onde $\sin(n x) \cos(n t)$.

## I coefficienti di un polinomio trigonometrico

Poni $e_n(\theta) = e^{i n \theta}$ per $n \in \mathbb{Z}$. Per interi $m$ e $n$,
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m \theta} e^{-i n \theta} \, d\theta = \begin{cases} 1 & m = n, \\ 0 & m \ne n, \end{cases} $$ {#eq:fser-orthogonality}
dato che per $m \ne n$ la funzione $e^{i (m - n) \theta}$ ha primitiva $e^{i (m - n) \theta} / (i (m - n))$ con periodo $2\pi$. Quindi se $P = \sum_{|m| \le N} c_m e_m$, moltiplichiamo per $e^{-i n \theta}$ e integriamo:
$$ c_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} P(\theta) e^{-i n \theta} \, d\theta . $$
L'integrale a destra ha senso per ogni funzione integrabile $f$, non solo per un polinomio trigonometrico. Definisce i coefficienti di $f$, e l'affermazione di Fourier diventa: $f$ è la somma della serie $\sum c_n e^{i n \theta}$ con questi coefficienti.

## Tre onde

L'[onda quadra]{.idx}, l'[onda triangolare]{.idx} e l'[onda a dente di sega]{.idx} sono le funzioni di periodo $2\pi$ che coincidono con $\operatorname{sign} \theta$, $|\theta|$ e $\theta$ su $(-\pi, \pi)$. La Sezione 1.3 calcola i loro coefficienti, e le serie risultano
$$ \operatorname{sign} \theta \sim \frac{4}{\pi} \sum_{k \text{ dispari}} \frac{\sin k \theta}{k} , \qquad |\theta| \sim \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ dispari}} \frac{\cos k \theta}{k^2} , \qquad \theta \sim 2 \sum_{n = 1}^{\infty} \frac{(-1)^{n+1} \sin n \theta}{n} . $$ {#eq:fser-three-waves}
Il simbolo $\sim$ significa soltanto che il secondo membro è la serie della funzione. Le somme su $k$ sono estese agli interi positivi dispari.

La @fig:fser-opening mostra le somme parziali della prima e della terza serie, e la @fig:fser-triangle nella Sezione 1.7 quelle della seconda.

::: check chk:fser-examples
1. Trova i coefficienti $c_n$ di $P(\theta) = 3 + 2 \cos \theta - \sin 2\theta$.
2. Qual è la somma della serie del dente di sega in $\theta = \pi$? Perché non è $\pi$?
3. Dimostra che la media $\frac{1}{2\pi} \int_{-\pi}^{\pi} u(\theta, t) \, d\theta$ di una somma finita soluzione dell'@eq:fser-heat non dipende da $t$.
:::
