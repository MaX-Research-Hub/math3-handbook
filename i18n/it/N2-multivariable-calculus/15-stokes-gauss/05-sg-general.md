---
title: I teoremi generali e le loro ipotesi
source: content/N2-multivariable-calculus/15-stokes-gauss/05-sg-general.md
source_hash: "6f2eeb51"
translator: agent
reviewed_by: ""
---

Abbiamo dimostrato il teorema di Gauss per solidi elementari. La maggior parte dei solidi che incontriamo si può dividere in un numero finito di solidi elementari, come nel Capitolo 13 abbiamo diviso le regioni piane in regioni elementari (@prop:green-pieces). Allora il teorema vale per l'intero solido. Ogni faccia interna appartiene a due pezzi, e le due normali esterne in quei punti sono opposte, quindi i flussi attraverso le facce interne si annullano a vicenda. Ciò che resta è il flusso attraverso il bordo del solido intero.

::: theorem thm:gauss-general (Teorema di Gauss, o teorema della divergenza) {lean="none: the statement uses closed surfaces made of several patches with the outward normal, which this library has not defined yet"}
Sia $E \subseteq \mathbb{R}^3$ un insieme compatto il cui bordo $\partial E$ è unione di un numero finito di superfici chiuse, ciascuna composta da un numero finito di pezzi di superficie regolari, e sia $\partial E$ munito della normale esterna $\mathbf{n}$. Sia $\mathbf{F}$ un campo vettoriale di classe $C^1$ su un aperto che contiene $E$. Allora
$$ \iint_{\partial E} \mathbf{F} \cdot \mathbf{n} \, dS = \iiint_E \operatorname{div} \mathbf{F} \, dV . $$ {#eq:sg-gauss-general}
:::

La formula dell'@eq:sg-gauss-general è il **teorema della divergenza**, chiamato anche teorema di Gauss. Non lo dimostriamo in questa generalità. Se $E$ è suddiviso in solidi elementari che si incontrano lungo facce, la dimostrazione è la somma del @thm:gauss-elementary sui pezzi. Una dimostrazione del teorema per un $E$ qualsiasi richiede o una suddivisione di questo tipo, che può essere difficile da trovare, o gli strumenti del volume G4, *Varietà*. Il teorema vale anche in $\mathbb{R}^n$, con un bordo di dimensione $n - 1$.

## Le ipotesi

Ogni ipotesi del teorema è essenziale. Vediamo che cosa va storto quando ne manca una.

Primo, il campo deve essere di classe $C^1$ su tutto $E$. Il campo inversamente proporzionale al quadrato della distanza $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ ha divergenza 0 lontano dall'origine per l'@ex:sg-radial. Il suo flusso uscente dalla palla di raggio $a$ è $4\pi$ per l'@ex:surf-inverse-square, non 0. Il teorema non si applica, perché $\mathbf{E}$ non è definito nell'origine, che appartiene alla palla. Lo stesso accade nel piano con il campo angolare della @prop:green-angle-field.

Secondo, la normale deve puntare verso l'esterno di $E$. Su un solido con un buco, la normale esterna punta verso il buco sul bordo interno. Per il [guscio sferico]{.idx} $E$ compreso tra le sfere di raggi $a < b$ centrate nell'origine, la normale esterna è $\mathbf{x}/b$ sulla sfera esterna e $-\mathbf{x}/a$ sulla sfera interna. Qui il campo inversamente proporzionale al quadrato della distanza è di classe $C^1$ su un aperto che contiene $E$, e
$$ \iint_{\partial E} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi - 4\pi = 0 = \iiint_E 0 \, dV . $$
Il teorema vale, e il flusso attraverso la sfera esterna è uguale al flusso attraverso la sfera interna.

Terzo, il bordo deve essere composto da pezzi. Deve avere una normale quasi ovunque e deve essere orientabile, perché il flusso sia definito. Il bordo di un solido è sempre orientabile mediante la normale esterna. Spigoli e angoli, come su una scatola o su un cilindro, sono ammessi: stanno sui bordi dei pezzi e hanno contenuto nullo.

::: example ex:sg-shell (Un guscio)
Sia $E$ il guscio $1 \le \lVert \mathbf{x} \rVert \le 2$, e sia $\mathbf{F} = \lVert \mathbf{x} \rVert^2 \mathbf{x}$. Allora $\operatorname{div} \mathbf{F} = 3\lVert \mathbf{x} \rVert^2 + \nabla(\lVert \mathbf{x} \rVert^2) \cdot \mathbf{x} = 5 \lVert \mathbf{x} \rVert^2$, per la regola del prodotto dell'@exr:sg-product-rules. In coordinate sferiche (@thm:spherical-integral),
$$ \iiint_E 5 \rho^2 \, dV = \int_0^{2\pi} \int_0^\pi \int_1^2 5 \rho^4 \sin\varphi \, d\rho \, d\varphi \, d\theta = 4\pi (2^5 - 1) = 124\pi . $$
Sulla sfera esterna $\mathbf{F} \cdot \mathbf{n} = 2^3 = 8$, e sulla sfera interna $\mathbf{F} \cdot \mathbf{n} = -1$. I flussi sono $8 \cdot 16\pi = 128\pi$ e $-4\pi$, con somma $124\pi$.
:::

## Il teorema di Stokes nella stessa prospettiva

Il @thm:stokes-surface ha la stessa struttura: una superficie suddivisa in pezzi, con gli integrali di linea lungo i bordi interni che si annullano a vicenda. Le sue ipotesi sono dello stesso tipo. Il campo deve essere di classe $C^1$ sulla superficie. Per il campo angolare $(-y, x, 0)/(x^2 + y^2)$ attorno all'asse $z$, il disco unitario ha circolazione $2\pi$ lungo il suo bordo, ma il rotore è $\mathbf{0}$ lontano dall'asse. Il teorema non si applica, perché il campo non è definito nel centro del disco. La superficie deve essere orientabile, e il suo bordo deve portare l'orientazione indotta.

I due teoremi e il teorema di Green hanno un'altra forma in comune. Ciascuno afferma che l'integrale di una derivata su un insieme è uguale a un integrale sul suo bordo, come fa il teorema fondamentale del calcolo per un intervallo:
$$ \int_a^b f'(t) \, dt = f(b) - f(a) . $$
Il Capitolo 16 li scrive tutti come un'unica formula, $\int_M d\omega = \int_{\partial M} \omega$.

::: check chk:sg-general
1. Sia $E$ il solido compreso tra le sfere di raggi 1 e 3 centrate nell'origine. Calcola il flusso di $\mathbf{F} = (x, y, z)$ uscente da $E$ in due modi.
2. Il flusso di $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ uscente dalla scatola $[1, 2] \times [-1, 1] \times [-1, 1]$ è uguale a 0? Perché?
:::
