---
title: Quattro trasformate, un solo schema
source: content/N8-fourier-analysis/10-pontryagin-duality/01-pont-examples.md
source_hash: "01882add"
translator: agent
reviewed_by: ""
---

Un'onda sulla retta è una funzione $e^{2\pi i x \xi}$, e un'onda sulla circonferenza è $e_n(\theta) = e^{in\theta}$. Per un $\theta$ fissato la funzione $n \mapsto e^{in\theta}$ è un'onda su $\mathbb{Z}$. Su $\mathbb{Z}/N\mathbb{Z}$ le onde sono $\chi_k(j) = e^{2\pi i jk/N}$. Tutte soddisfano una sola equazione,
$$ \chi(x + y) = \chi(x) \, \chi(y) , \qquad |\chi(x)| = 1 . $$ {#eq:pont-wave}
Ogni trasformata integra $f$ per il complesso coniugato di un'onda:

| gruppo | elemento | onda | trasformata di $f$ |
| --- | --- | --- | --- |
| la circonferenza | $\theta$ | $e^{in\theta}$, $n \in \mathbb{Z}$ | $\frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta$ |
| $\mathbb{R}$ | $x$ | $e^{2\pi i x\xi}$, $\xi \in \mathbb{R}$ | $\int_{\mathbb{R}} f(x) e^{-2\pi i x \xi} \, dx$ |
| $\mathbb{Z}$ | $n$ | $e^{in\theta}$, $\theta$ sulla circonferenza | $\sum_{n} f(n) e^{-in\theta}$ |
| $\mathbb{Z}/N\mathbb{Z}$ | $j$ | $e^{2\pi i jk/N}$, $k \in \mathbb{Z}/N\mathbb{Z}$ | $\sum_{j} f(j) e^{-2\pi i jk/N}$ |

Su ogni gruppo l'integrale o la somma di $f$ non cambia quando si sostituisce $f$ con una sua traslata $f(\cdot - h)$. Il fattore davanti è una scelta. Con $\frac{1}{2\pi}$ l'intera circonferenza ha misura $1$. Nell'ultima riga contiamo i punti, mentre il Capitolo 9 prende la media.

::: example ex:pont-decay (Una funzione su quattro gruppi)
Prendi una funzione con un picco in $0$.

1. Su $\mathbb{R}$ sia $f(x) = e^{-|x|}$. Allora $\hat f(\xi) = \frac{1}{1 + 2\pi i \xi} + \frac{1}{1 - 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2}$.
2. Su $\mathbb{Z}$ sia $f(n) = 2^{-|n|}$. Due serie geometriche danno
$$ \sum_{n \in \mathbb{Z}} 2^{-|n|} e^{-in\theta} = \frac{1}{1 - \frac12 e^{-i\theta}} + \frac{1}{1 - \frac12 e^{i\theta}} - 1 = \frac{3}{5 - 4\cos\theta} . $$ {#eq:pont-geometric}
3. Sulla circonferenza sia $f(\theta) = \frac{3}{5 - 4\cos\theta}$. Per l'@eq:pont-geometric i suoi coefficienti sono $\hat f(n) = 2^{-|n|}$, poiché la serie converge uniformemente.
4. Su $\mathbb{Z}/8\mathbb{Z}$ sia $f(j) = 2^{-|j|}$, dove $|j|$ è la distanza da $j$ a $0$, quindi $f$ ha i valori $1, \frac12, \frac14, \frac18, \frac1{16}, \frac18, \frac14, \frac12$. La trasformata vale $\frac{45}{16}$ in $k = 0$ e $\frac{5}{16}$ in $k = 4$.
:::

Le parti 2 e 3 sono la stessa coppia letta nei due versi. In tutti e quattro i casi la trasformata è positiva, e la Sezione 10.5 spiega che cosa dice questo su $f$.

Le quattro righe pongono le stesse domande, e noi rispondiamo per tutti i gruppi insieme.

- Quali gruppi hanno un integrale invariante? (Sezione 10.2)
- Le onde di $G$ formano un gruppo con una topologia su cui è definita $\hat f$? (Sezioni 10.3 e 10.4)
- Quali funzioni sono trasformate di misure positive? (Sezione 10.5)
- Quale fattore compare nella formula di inversione? (Sezione 10.6)
- Quali sono le onde del gruppo delle onde? (Sezione 10.7)

Costruiamo il gruppo duale e dimostriamo il lemma di Riemann-Lebesgue per ogni gruppo. Dimostriamo il teorema di Bochner su $\mathbb{R}^n$, l'inversione e il teorema di Plancherel nei quattro casi della tabella, e la dualità per prodotti di questi gruppi. Le forme generali sono enunciate con i riferimenti bibliografici.

::: check chk:pont-examples
1. Dimostra che una funzione $\chi$ su $\mathbb{Z}$ che soddisfa l'@eq:pont-wave è determinata da $\chi(1)$.
2. Calcola l'@eq:pont-geometric in $\theta = 0$ e in $\theta = \pi$.
3. Per un $\xi \ne 0$ fissato, $\cos 2\pi x \xi$ è una soluzione dell'@eq:pont-wave su $\mathbb{R}$?
:::
