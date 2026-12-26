---
title: Due onde e un avvertimento
source: content/N8-fourier-analysis/02-convergence-summability/01-fejr-examples.md
source_hash: "932636b2"
translator: agent
reviewed_by: ""
---

Ricorda dal Capitolo 1 che una funzione $f$ integrabile sulla circonferenza ha coefficienti di Fourier e somme parziali
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta , \qquad S_N f(\theta) = \sum_{n=-N}^{N} \hat f(n) e^{in\theta} . $$
In questo capitolo ci si chiede quando $S_N f(\theta)$ ha un limite per $N \to \infty$ e quando questo limite è $f(\theta)$. Due onde con salti mostrano che cosa aspettarsi.

L'onda quadra $w$ è $\operatorname{sign}\theta$ su $(-\pi, \pi)$, quindi $w = 1$ su $(0, \pi)$ e $w = -1$ su $(-\pi, 0)$. Il suo valore in $0$ e $\pi$ non cambia i coefficienti. Per $n \ne 0$,
$$ \hat w(n) = \frac{1}{2\pi} \Big( \int_0^\pi e^{-in\theta} \, d\theta - \int_{-\pi}^0 e^{-in\theta} \, d\theta \Big) = \frac{1 - (-1)^n}{\pi i n} , $$
cioè $\frac{2}{\pi i n}$ per $n$ dispari e $0$ per $n$ pari, e $\hat w(0) = 0$. I termini per $n$ e $-n$ si combinano in un seno, poiché $e^{in\theta} - e^{-in\theta} = 2i \sin n\theta$. Quindi
$$ S_N w(\theta) = \frac{4}{\pi} \sum_{\substack{k \le N \\ k \text{ dispari}}} \frac{\sin k\theta}{k} . $$ {#eq:fejr-square-sum}
In $\theta = 0$ e $\theta = \pi$ tutti i termini si annullano, quindi $S_N w = 0$ in quei punti. Il valore $0$ è la media dei limiti $1$ e $-1$ di $w$ dai due lati.

L'onda a dente di sega $v$ è $v(\theta) = \theta$ su $(-\pi, \pi)$, prolungata con periodo $2\pi$. Salta da $\pi$ a $-\pi$ in $\theta = \pi$. Integrando per parti ottieni $\hat v(0) = 0$ e $\hat v(n) = (-1)^n i / n$ per $n \ne 0$, quindi
$$ S_N v(\theta) = 2 \sum_{k=1}^{N} (-1)^{k+1} \frac{\sin k\theta}{k} = 2 \Big( \sin\theta - \frac{\sin 2\theta}{2} + \frac{\sin 3\theta}{3} - \cdots \Big) . $$ {#eq:fejr-sawtooth-sum}
Nel punto di salto $\theta = \pi$ la somma è di nuovo $0$, la media di $\pi$ e $-\pi$.

Entrambe le onde suggeriscono una regola: la serie converge a $f(\theta)$ dove $f$ è continua, e alla media dei due lati nei punti di salto. La Sezione 2.3 dimostra questa regola per tutte le funzioni a variazione limitata.

## La continuità non basta

Per decenni è rimasto aperto il problema di sapere se ogni funzione continua abbia una serie di Fourier convergente. N3 ha mostrato che non è così. Per il @cor:baire-fourier-divergence, le funzioni continue le cui somme parziali in $0$ sono non limitate formano un insieme residuale di $C(\mathbb{T})$. La dimostrazione con il teorema di Baire mostra che funzioni di questo tipo esistono, e persino che sono tipiche, ma non ne indica nessuna. Du Bois-Reymond trovò il primo esempio nel 1876 [@duboisreymond1876]. La Sezione 2.8 ne costruisce una a mano, seguendo una costruzione più semplice di Fejér.

Quindi per la convergenza serve qualcosa in più della continuità. Qui studiamo due vie d'uscita.

1. Richiedere di più a $f$ vicino al punto: una condizione di Hölder (il criterio di Dini della Sezione 2.3), oppure la variazione limitata (il criterio di Dirichlet-Jordan).
2. Richiedere meno alla serie: sostituire $S_N f$ con una media di $S_0 f, \dots, S_N f$ (Sezione 2.5), oppure con la somma $\sum_n r^{|n|} \hat f(n) e^{in\theta}$ con $r \to 1$ (Sezione 2.6). Queste medie convergono per ogni $f$ continua.

::: check chk:fejr-examples
1. Poni $\theta = \frac{\pi}{2}$ nell'@eq:fejr-square-sum. Quale serie ottieni e quale dovrebbe essere la sua somma se vale la regola qui sopra?
2. Poni $\theta = \frac{\pi}{2}$ nell'@eq:fejr-sawtooth-sum. Quale serie ottieni?
3. Sia $f = w + v$. A quale valore dovrebbe tendere $S_N f(\pi)$, secondo la regola?
:::
