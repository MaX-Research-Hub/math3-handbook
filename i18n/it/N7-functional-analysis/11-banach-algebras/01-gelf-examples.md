---
title: "Lemma di Wiener"
source: content/N7-functional-analysis/11-banach-algebras/01-gelf-examples.md
source_hash: "0d7fb77b"
translator: agent
reviewed_by: ""
---

Questa sezione prepara la domanda di apertura. Definisce l'algebra delle serie di Fourier assolutamente convergenti, calcola a mano un inverso e indica come il resto del capitolo risponde alla domanda in generale.

## L'algebra di Wiener

Sia $c = (c_n)_{n \in \mathbb{Z}}$ una successione con $\sum_n |c_n| < \infty$. La serie $f(t) = \sum_n c_n e^{i n t}$ converge uniformemente su $\mathbb{R}$, poiché $|c_n e^{i n t}| = |c_n|$. Dunque $f$ è continua e ha periodo $2 \pi$. Integra termine a termine:
$$ \frac{1}{2 \pi} \int_0^{2 \pi} f(t) \, e^{-i k t} \, dt = c_k \qquad (k \in \mathbb{Z}) . $$
Dunque $f$ determina i suoi coefficienti, che sono i suoi [[fourier-coefficient|coefficienti di Fourier]]. L'**algebra di Wiener** $W$ è l'insieme di queste funzioni $f$, con la norma $\lVert f \rVert_W = \sum_n |c_n|$. Poiché $|f(t)| \le \sum_n |c_n|$, la norma del sup soddisfa $\lVert f \rVert_\infty \le \lVert f \rVert_W$.

Ogni [[trigonometric-polynomial|polinomio trigonometrico]] appartiene a $W$. Lo stesso vale per ogni funzione continua di periodo $2 \pi$ che ha derivata continua, ma qui non ci serve. La funzione $f(t) = \sum_{n \ge 1} n^{-2} \cos (n t)$ appartiene a $W$, con $\lVert f \rVert_W = 2 \sum_{n \ge 1} \frac{1}{2 n^2} = \frac{\pi^2}{6}$.

## Prodotti

Siano $f = \sum_k a_k e^{i k t}$ e $g = \sum_m b_m e^{i m t}$ elementi di $W$. La serie doppia $\sum_{k, m} a_k b_m e^{i (k + m) t}$ converge assolutamente, quindi possiamo raggrupparne i termini per $n = k + m$:
$$ f(t) g(t) = \sum_n d_n e^{i n t} , \qquad d_n = \sum_k a_k b_{n - k} . $$ {#eq:gelf-product}
Qui $\sum_n |d_n| \le \sum_n \sum_k |a_k| |b_{n - k}| = \sum_k |a_k| \sum_m |b_m|$. Dunque $f g \in W$ e
$$ \lVert f g \rVert_W \le \lVert f \rVert_W \, \lVert g \rVert_W . $$
La successione $d$ è la convoluzione delle successioni $a$ e $b$. Dunque $W$ è chiusa rispetto ai prodotti, con una norma che li rispetta. Questa è la struttura che la Sezione 11.2 chiama algebra di Banach.

## Il lemma

Se $f \in W$ ha uno zero, allora $1/f$ non è nemmeno definita. Se $f$ non ha zeri, allora $1/f$ è continua e ha periodo $2 \pi$. Che in questo caso $1/f$ appartenga a $W$ è il **lemma di Wiener**. Non è ovvio: una funzione continua di periodo $2 \pi$ può non appartenere a $W$, e la formula per i coefficienti di $1/f$ non dà nessuna maggiorazione della loro somma.

Wiener dimostrò il lemma nel 1932 [@wiener1932]. Prima mostrò che $1/f$ coincide vicino a ogni punto con una funzione di $W$. Poi incollò questi pezzi locali con una partizione dell'unità, e dovette controllare la norma $\lVert \cdot \rVert_W$ di ogni pezzo. La Sezione 11.4 dimostra il lemma in poche righe: è il @thm:gelf-wiener.

## Un esempio

Sia $f(t) = 2 + \cos t$, quindi $f$ ha coefficienti $c_0 = 2$ e $c_{\pm 1} = \frac12$, e $1 \le f \le 3$. Poni $z = e^{i t}$ e $r = 2 - \sqrt3 \approx 0.267949$. Poiché $r + 1/r = 4$,
$$ 2 + \cos t = \frac{z^2 + 4 z + 1}{2 z} = \frac{(z + r)(z + 1/r)}{2 z} . $$
La decomposizione in fratti semplici, con $1/r - r = 2 \sqrt3$, dà
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \Big( \frac{1}{1 + r z} - \frac{r}{z + r} \Big) . $$
Sulla circonferenza $|z| = 1$ si ha $|r z| < 1$ e $|r / z| < 1$, quindi i due termini sono serie geometriche:
$$ \frac{1}{1 + r z} = \sum_{n \ge 0} (-r)^n z^n , \qquad - \frac{r}{z + r} = - \frac{r / z}{1 + r / z} = \sum_{n \ge 1} (-r)^n z^{-n} . $$
Dunque
$$ \frac{1}{2 + \cos t} = \frac{1}{\sqrt3} \sum_{n \in \mathbb{Z}} (-r)^{|n|} e^{i n t} . $$ {#eq:gelf-two-plus-cos}
I coefficienti sono $\frac{1}{\sqrt3} \approx 0.577350$, $-\frac{r}{\sqrt3} \approx -0.154701$, $\frac{r^2}{\sqrt3} \approx 0.041452$, e così via, con rapporto $-r$. Questa è la retta della @fig:gelf-opening. La somma dei loro moduli è
$$ \Big\lVert \frac{1}{f} \Big\rVert_W = \frac{1}{\sqrt3} \Big( 1 + \frac{2 r}{1 - r} \Big) = \frac{1}{\sqrt3} \cdot \frac{1 + r}{1 - r} = 1 , $$
poiché $(1 + r)/(1 - r) = (3 - \sqrt3)/(\sqrt3 - 1) = \sqrt3$. I segni si alternano, quindi questa somma è il valore di $1/f$ in $t = \pi$, il suo massimo.

Il decadimento geometrico viene dagli zeri $-r$ e $-1/r$ di $z^2 + 4 z + 1$. Non stanno sulla circonferenza unitaria: il primo è all'interno, a distanza $1 - r$, e il secondo all'esterno, a distanza $1/r - 1$. Una funzione con zeri più vicini alla circonferenza darebbe un decadimento più lento.

## Il piano del capitolo

Il calcolo ha usato la forma speciale di $f$. Per un $f \in W$ generico non ci sono fratti semplici e i coefficienti di $1/f$ non hanno una formula. La dimostrazione di Gelfand usa solo l'algebra $W$ e la sua norma. La Sezione 11.2 definisce le algebre di Banach ed estende a queste lo spettro del Capitolo 8. La Sezione 11.3 studia i caratteri, cioè le applicazioni lineari non nulle $\varphi$ tali che $\varphi(a b) = \varphi(a) \varphi(b)$. La Sezione 11.4 trasforma ogni elemento in una funzione sullo spazio dei caratteri e dimostra il lemma di Wiener. Le Sezioni 11.5 e 11.6 aggiungono un'involuzione e applicano la teoria agli operatori normali su uno spazio di Hilbert.

::: check chk:gelf-examples
1. Trova i coefficienti di $\cos^2 t$ e la sua norma in $W$.
2. Trova un $f \in W$ con $\lVert f \rVert_\infty < \lVert f \rVert_W$.
3. Usa l'@eq:gelf-two-plus-cos per trovare $\frac{1}{2 \pi} \int_0^{2 \pi} \frac{dt}{2 + \cos t}$.
:::
