---
title: Applicazioni
source: content/N6-measure/07-fubini-tonelli/06-fub-uses.md
source_hash: "430d3c16"
translator: agent
reviewed_by: ""
---

Molti calcoli diventano facili se scriviamo un numero come integrale e poi cambiamo l'ordine. Questa sezione ne presenta tre.

## La formula a strati

La @fig:fub-layer-cake mostra la regione sotto $f(x) = |\sin \pi x|$ su $[0, 2]$. Se la tagli con rette verticali, la sezione in $x$ ha lunghezza $f(x)$. Se la tagli con rette orizzontali, la sezione all'altezza $t$ è l'insieme $\{f > t\}$, due intervalli di lunghezza totale $\lambda(t) = 2 - \frac{4}{\pi} \arcsin t$ per $0 \le t \le 1$. I due modi danno entrambi l'area $\frac{4}{\pi}$: $\int_0^2 |\sin \pi x| \, dx = \frac{4}{\pi}$, e $\int_0^1 \lambda(t) \, dt = 2 - \frac{4}{\pi}\big(\frac{\pi}{2} - 1\big) = \frac{4}{\pi}$.

::: figure fig:fub-layer-cake {fig=n6-fub-layer-cake width=0.95}
A sinistra: la regione sotto $f(x) = |\sin \pi x|$ su $[0, 2]$, con la sezione verticale in $x = 0.3$ di lunghezza $f(0.3)$, e la sezione orizzontale in $t = 0.6$, l'insieme $\{f > 0.6\}$ formato da due intervalli sull'asse $x$. A destra: la funzione $\lambda(t) = m\{f > t\} = 2 - \frac{4}{\pi} \arcsin t$. L'area sotto il suo grafico è di nuovo $\frac{4}{\pi}$.
:::

::: proposition prop:fub-layer-cake (Formula a strati)
Sia $\mu$ σ-finita e sia $f : X \to [0, \infty]$ misurabile. Allora
$$ \int_X f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt . $$ {#eq:fub-layer-cake}
:::

::: proof
Per ogni $x$, $f(x) = \int_0^\infty \mathbf{1}_{\{t < f(x)\}} \, dt$. L'insieme $\{(x, t) : f(x) > t\}$ appartiene ad $\mathcal{A} \otimes \mathcal{B}([0, \infty))$, poiché $(x, t) \mapsto f(x) - t$ è misurabile dove $f < \infty$, e $\{f = \infty\} \times [0, \infty)$ è un rettangolo. Il teorema di Tonelli per $\mu \otimes m$ permette di scambiare l'ordine:
$$ \int_X f \, d\mu = \int_X \int_0^\infty \mathbf{1}_{\{f(x) > t\}} \, dt \, d\mu(x) = \int_0^\infty \mu\{f > t\} \, dt . $$
:::

Chiamiamo l'@eq:fub-layer-cake la **formula a strati**: la regione sotto $f$ è una pila di strati, e lo strato all'altezza $t$ ha area $\mu\{f > t\} \, dt$.

Con $|f|$ al posto di $f$, il secondo membro è $\int_0^\infty \lambda_f(t) \, dt$, con la funzione $\lambda_f$ della @prop:mfn-distribution-function. Quindi l'integrale di $|f|$ dipende solo da quanta parte dello spazio sta sopra ciascun livello.

## La convoluzione

::: definition def:fub-convolution (Convoluzione)
Siano $f$ e $g$ integrabili su $\mathbb{R}^n$. La **convoluzione di funzioni integrabili** $f$ e $g$ è
$$ (f * g)(x) = \int_{\mathbb{R}^n} f(x - y) \, g(y) \, dy $$
in ogni $x$ in cui l'integrale converge assolutamente.
:::

Per esempio, sia $f = g = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Allora $(f * g)(x) = m([0, 1] \cap [x - 1, x])$, la funzione a tenda che sale da $0$ in $x = 0$ a $1$ in $x = 1$ e scende a $0$ in $x = 2$. Il suo integrale è $1 = \int f \int g$. In P1 la stessa formula dà la densità di una somma di due variabili indipendenti (@thm:convolution-density).

::: proposition prop:fub-convolution-l1
Siano $f$ e $g$ integrabili su $\mathbb{R}^n$. Allora $(f * g)(x)$ converge assolutamente per quasi ogni $x$, $f * g$ è integrabile, e
$$ \int |f * g| \le \int |f| \int |g|, \qquad \int f * g = \int f \int g . $$ {#eq:fub-convolution}
:::

::: proof
Poniamo $f = 0$ dove $|f| = \infty$, e lo stesso per $g$. Modifichiamo poi $f$ e $g$ su insiemi di misura nulla in modo che siano misurabili secondo Borel; la dimostrazione della @prop:mfn-borel-version funziona su $\mathbb{R}^n$ come su $\mathbb{R}$. Questo non cambia $f * g$ in alcun punto. L'applicazione $(x, y) \mapsto x - y$ è continua, quindi $(x, y) \mapsto f(x - y) g(y)$ è misurabile secondo Borel su $\mathbb{R}^{2n}$, e quindi misurabile rispetto al prodotto per la @prop:fub-borel-plane. Per il teorema di Tonelli e l'invarianza per traslazioni (@prop:lint-translation),
$$ \int \int |f(x - y)| \, |g(y)| \, dx \, dy = \int |g(y)| \Big( \int |f(x - y)| \, dx \Big) dy = \int |f| \int |g| < \infty . $$
Quindi la funzione è integrabile su $\mathbb{R}^{2n}$. Il teorema di Fubini completa la dimostrazione: l'integrale interno in $y$ converge assolutamente per quasi ogni $x$, e integrando nell'altro ordine si ottiene $\int f * g = \int f \int g$. La disuguaglianza segue da $|f * g(x)| \le \int |f(x - y)| \, |g(y)| \, dy$.
:::

## L'integrale di $e^{-x^2}$

::: example ex:fub-gaussian
Sia $I = \int_0^\infty e^{-x^2} \, dx$. Allora
$$ I^2 = \int_0^\infty \int_0^\infty e^{-x^2 - y^2} \, dy \, dx . $$
Per $x > 0$ fissato, poniamo $y = xs$ nell'integrale interno, con $dy = x \, ds$:
$$ I^2 = \int_0^\infty \int_0^\infty x e^{-x^2 (1 + s^2)} \, ds \, dx . $$
La funzione integranda è positiva, quindi per il teorema di Tonelli si può scambiare l'ordine. L'integrale interno in $x$ è ora elementare:
$$ I^2 = \int_0^\infty \Big[ -\frac{e^{-x^2 (1 + s^2)}}{2(1 + s^2)} \Big]_{x=0}^{\infty} ds = \int_0^\infty \frac{ds}{2(1 + s^2)} = \frac{\pi}{4} . $$
Quindi $I = \frac{\sqrt{\pi}}{2}$ e $\int_{-\infty}^\infty e^{-x^2} \, dx = \sqrt{\pi}$. Sono state usate solo sostituzioni sulla retta. Il Capitolo 11 dà la dimostrazione abituale con le coordinate polari.
:::

::: check chk:fub-uses
1. Usa l'@eq:fub-layer-cake per calcolare $\int_0^1 x^2 \, dx$ a partire da $m\{x \in [0, 1] : x^2 > t\}$.
2. Calcola $\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]}$ e verifica l'@eq:fub-convolution.
3. Nell'@ex:fub-gaussian, dove si usa che la funzione integranda è positiva?
:::
