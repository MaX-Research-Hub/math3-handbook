---
title: La formula di Schwarz-Christoffel
source: content/N5-complex-analysis/09-conformal/08-conf-schwarz-christoffel.md
source_hash: "5680b493"
translator: agent
reviewed_by: ""
---

L'applicazione $z \mapsto z^{\alpha}$ apre o chiude l'angolo in $0$ e mantiene rette le semirette $(0, \infty)$ e $(-\infty, 0)$. La sua derivata è $\alpha z^{\alpha - 1}$ e l'argomento di $z^{\alpha - 1}$ salta di $(\alpha - 1)\pi$ quando $z$ attraversa $0$ lungo l'asse reale. Un prodotto di fattori di questo tipo, uno per ogni vertice, è la derivata di una funzione e ha argomento costante su ogni intervallo dell'asse reale, e quindi manda ogni intervallo su un segmento. Questa è l'idea della formula di Schwarz e Christoffel.

## La formula

Sia $P$ un poligono limitato con vertici $w_1, \dots, w_n$ in ordine antiorario, e sia $(1 - \alpha_k)\pi$ l'angolo interno in $w_k$, con $-1 < \alpha_k < 1$. Quindi $\alpha_k \pi$ è l'angolo di rotazione del bordo in $w_k$, e $\sum_k \alpha_k = 2$, poiché il bordo compie una rotazione completa.

::: theorem thm:conf-schwarz-christoffel (Formula di Schwarz-Christoffel) {lean="none: the formula of Schwarz and Christoffel is not in Mathlib; the proof is long"}
Sia $f$ un'applicazione conforme di $\mathbb{H}$ sull'interno di $P$ che si estende in modo continuo all'asse reale, con $f(x_k) = w_k$ in punti reali $x_1 < x_2 < \dots < x_n$, e con $f(\infty)$ su un lato di $P$. Allora esistono costanti $A \ne 0$ e $B$ tali che
$$ f(z) = A \int_0^z \prod_{k=1}^n (\zeta - x_k)^{-\alpha_k} \, d\zeta + B , $$ {#eq:conf-schwarz-christoffel}
dove ogni potenza è il ramo su $\mathbb{H}$ con argomento di $\zeta - x_k$ in $(0, \pi)$.
:::

::: proof (Traccia)
Su ogni intervallo $(x_k, x_{k+1})$ l'applicazione $f$ è analitica reale fino all'asse e assume valori sul lato $[w_k, w_{k+1}]$. Il principio di riflessione del Capitolo 8 estende $f$ oltre l'intervallo a una funzione olomorfa, con $f' \ne 0$ lì, e le estensioni attraverso intervalli diversi differiscono per moti euclidei del piano. Il loro effetto si cancella nella funzione $g = \frac{f''}{f'}$, che risulta quindi olomorfa su $\mathbb{C}$ tranne nei punti $x_k$. Vicino a $x_k$, l'applicazione $f(z) = w_k + (z - x_k)^{1 - \alpha_k} h(z)$ apre l'angolo $\pi$ all'angolo $(1 - \alpha_k)\pi$, con $h$ olomorfa e $h(x_k) \ne 0$. Quindi $g$ ha un polo semplice in $x_k$ con residuo $-\alpha_k$. Vicino a $\infty$ l'applicazione è conforme da un semidisco all'infinito a un semidisco su un lato, e lì $g(z) = -\frac{2}{z} + O(\frac{1}{z^2})$ tende a $0$. Quindi $g(z) + \sum_k \frac{\alpha_k}{z - x_k}$ è una funzione intera che tende a $0$ all'infinito, ed è identicamente nulla per il teorema di Liouville. Allora
$$ \frac{f''(z)}{f'(z)} = -\sum_{k=1}^n \frac{\alpha_k}{z - x_k} , $$
che integrata dà $f'(z) = A \prod_k (z - x_k)^{-\alpha_k}$, e un'altra integrazione dà l'@eq:conf-schwarz-christoffel.
:::

La **formula di Schwarz-Christoffel** dà la forma dell'applicazione, ma non i numeri $x_k$, i prevertici. Tre di essi si possono scegliere liberamente, poiché un automorfismo di $\mathbb{H}$ manda tre punti reali in tre punti reali qualsiasi nello stesso ordine (@prop:conf-half-plane-automorphisms). Gli altri $n - 3$ sono determinati dalla forma di $P$ e vanno trovati risolvendo le equazioni per le lunghezze dei lati. Questo è il problema dei parametri. Per un triangolo il problema dei parametri non c'è, e per un rettangolo la simmetria lo riduce a un solo numero. La formula vale anche quando un vertice è in $\infty$ oppure quando $f(\infty)$ è un vertice, omettendo in tal caso il fattore corrispondente a quel vertice.

L'esistenza di un'applicazione conforme di $\mathbb{H}$ su $P$ è il teorema di rappresentazione conforme di Riemann del Capitolo 10, insieme all'estensione al bordo enunciata nel Capitolo 10. Viceversa, si può verificare direttamente che ogni integrale @eq:conf-schwarz-christoffel con $\sum \alpha_k = 2$ manda $\mathbb{H}$ sull'interno di un poligono quando le lunghezze dei lati sono compatibili.

## Il rettangolo

Sia $0 < k < 1$ e prendi i quattro prevertici $-\frac1k, -1, 1, \frac1k$ con tutti $\alpha_j = \frac12$. La formula diventa
$$ f(z) = \int_0^z \frac{d\zeta}{\sqrt{1 - \zeta^2} \sqrt{1 - k^2 \zeta^2}} , $$ {#eq:conf-rectangle}
con radici quadrate principali, che sono olomorfe su $\mathbb{H}$. Su $[0, 1]$ la funzione integranda è positiva. Su $(1, \frac1k)$ il fattore $\sqrt{1 - \zeta^2}$ è $-i \sqrt{\zeta^2 - 1}$ quando $\zeta$ proviene da $\mathbb{H}$, quindi la funzione integranda è $\frac{i}{\sqrt{(\zeta^2 - 1)(1 - k^2 \zeta^2)}}$ e $f$ si muove verso l'alto. Su $(\frac1k, \infty)$ la funzione integranda è negativa e $f$ si muove verso sinistra. Con
$$ K = \int_0^1 \frac{dt}{\sqrt{(1 - t^2)(1 - k^2 t^2)}} , \qquad K' = \int_1^{1/k} \frac{dt}{\sqrt{(t^2 - 1)(1 - k^2 t^2)}} , $$ {#eq:conf-k}
i vertici sono $f(\pm 1) = \pm K$ e $f(\pm \frac1k) = \pm K + i K'$, e $f(\infty) = i K'$. Quindi $f$ manda $\mathbb{H}$ sul rettangolo con questi vertici. I numeri $K$ e $K'$ sono gli integrali ellittici completi di prima specie di modulo $k$ e di $k' = \sqrt{1 - k^2}$. La @fig:conf-schwarz-christoffel mostra l'applicazione per $k = \frac12$.

::: figure fig:conf-schwarz-christoffel {fig=n5-conf-schwarz-christoffel width=0.66 panels=2}
(a) Il semipiano superiore con i prevertici $\pm 1$ e $\pm 2$, semicirconferenze $|z| = r$ e semirette da $0$. (b) Le loro immagini tramite l'@eq:conf-rectangle con $k = \frac12$: curve nel rettangolo con vertici $\pm K$ e $\pm K + i K'$, dove $K = 1.6858$ e $K' = 2.1565$. La semicirconferenza $|z| = \sqrt{1/k} = \sqrt2$ va nel segmento da $K + \frac{i}{2} K'$ a $-K + \frac{i}{2} K'$.
:::

## Calcolare l'applicazione

Gli integrali @eq:conf-k hanno singolarità a radice quadrata agli estremi. La sostituzione $t = \sin u$ elimina quella in $K$:
$$ K = \int_0^{\pi/2} \frac{du}{\sqrt{1 - k^2 \sin^2 u}} . $$
Per $K'$ la sostituzione $t = 1 + (\frac1k - 1) \sin^2 u$ elimina entrambe e dà la funzione integranda $\frac{2}{k \sqrt{(t + 1)(\frac1k + t)}}$ su $[0, \frac{\pi}{2}]$. Entrambe le funzioni integrande sono regolari e periodiche, e il metodo di Simpson converge rapidamente. Il Capitolo 13 calcola $K$ con la media aritmetico-geometrica, $K = \frac{\pi}{2 M(1, k')}$, e il programma usa questo valore come controllo.

::: algorithm alg:conf-schwarz-christoffel (L'applicazione sul rettangolo)
1. dato $0 < k < 1$, un numero $n$ di passi di Simpson e punti $z_1, \dots, z_m$ in $\overline{\mathbb{H}}$
2. calcola $K$ e $K'$ come somme di Simpson dei due integrali in $u$ su $[0, \frac{\pi}{2}]$
3. confronta $K$ con $\frac{\pi}{2 M(1, \sqrt{1 - k^2})}$ e $K'$ con $\frac{\pi}{2 M(1, k)}$
4. per $j = 1, \dots, m$
5. | calcola $f(z_j)$ come somma di Simpson dell'@eq:conf-rectangle lungo il segmento $[0, z_j]$
6. restituisci $K$, $K'$ e i valori $f(z_j)$
:::

```go file=examples/N5/mobius/mobius.go region=sides
first := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    return 1 / math.Sqrt(1-k*k*s*s)
}, 0, math.Pi/2, n)
second := Simpson(func(u float64) float64 {
    s := math.Sin(u)
    t := 1 + (1/k-1)*s*s
    return 2 / (k * math.Sqrt((t+1)*(1/k+t)))
}, 0, math.Pi/2, n)
return first, second
```

Per $k = \frac{1}{\sqrt2}$ i due integrali coincidono e il rettangolo è un quadrato di lato $2K = 3.7081$. I test lo verificano, controllano che $f(1000 i)$ sia vicino a $i K'$ e verificano la simmetria $f(-\bar z) = -\overline{f(z)}$, che deriva dalla simmetria del rettangolo rispetto all'asse immaginario.

::: check chk:conf-schwarz-christoffel
1. Quale poligono è l'immagine di $\mathbb{H}$ tramite $\int_0^z \zeta^{-1/2} (\zeta - 1)^{-1/2} \, d\zeta$, che non ha il fattore del vertice $f(\infty)$?
2. Per un triangolo con angoli $\frac{\pi}{2}, \frac{\pi}{4}, \frac{\pi}{4}$, scrivi i numeri $\alpha_k$ e verifica che la loro somma sia $2$.
3. Dimostra che $f'(z)$ nell'@eq:conf-rectangle è puramente immaginaria su $(1, \frac1k)$.
:::
