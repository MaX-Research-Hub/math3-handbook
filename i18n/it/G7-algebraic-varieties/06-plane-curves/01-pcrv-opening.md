---
title: Incroci e punte
source: content/G7-algebraic-varieties/06-plane-curves/01-pcrv-opening.md
source_hash: "8b746748"
translator: agent
reviewed_by: ""
---

## Guardando più da vicino

Prendi la curva $y^2 = x^3 + x^2$ e osserva l'origine attraverso una lente d'ingrandimento sempre più potente. Un punto $(x, y)$ dell'immagine è il punto $(tx, ty)$ della curva, dove $t$ è piccolo. Quindi l'immagine mostra la curva
$$ (ty)^2 = (tx)^3 + (tx)^2 , \qquad \text{cioè} \qquad y^2 = x^2 + t x^3 . $$
Per $t \to 0$ il termine $tx^3$ scompare. Ciò che resta è $y^2 = x^2$, due rette che si incontrano. Su $\mathbb{R}$ vediamo la curva avvicinarsi a queste rette (@fig:pcrv-lowest).

::: figure fig:pcrv-lowest {fig=g7-pcrv-lowest width=0.95}
La curva $y^2 = x^3 + x^2$ vicino all'origine, ingrandita dei fattori $1$, $4$ e $16$. Le rette tratteggiate sono gli zeri della parte più bassa $y^2 - x^2$. L'ultima immagine mostra quasi solo queste rette.
:::

Non serve un limite: abbiamo ordinato i termini per grado e tenuto i più bassi. Questo è possibile su ogni campo, e così definiremo le rette tangenti nei punti singolari. Ecco le parti più basse per le sei curve della figura iniziale.

| Curva | Parte più bassa nell'origine | Zeri della parte più bassa |
| --- | --- | --- |
| $y^2 = x^3 + x^2$ | $y^2 - x^2$ | le rette $y = x$ e $y = -x$ |
| $y^2 = x^3 - x^2$ | $y^2 + x^2$ | le rette $y = ix$ e $y = -ix$, dove $i^2 = -1$ |
| $y^2 = x^3$ | $y^2$ | la retta $y = 0$, due volte |
| $y^2 - y^3 = x^4$ | $y^2$ | la retta $y = 0$, due volte |
| $(x^2 + y^2)^2 + 3x^2y = y^3$ | $3x^2y - y^3$ | le rette $y = 0$ e $y = \pm\sqrt{3}\,x$ |
| $y^3 = x^4$ | $y^3$ | la retta $y = 0$, tre volte |

## Che cosa nasconde un disegno reale

Un disegno reale può ingannarci in tre modi.

- *Rami mancanti.* Il punto reale isolato della seconda curva è un incrocio su $\mathbb{C}$, ma le sue due rette tangenti non sono reali.
- *Punte mancanti.* I punti reali di $y^3 = x^4$ formano il grafico di $y = x^{4/3}$, che ha una derivata in $0$. Ma la parte più bassa ha grado $3$.
- *Punti mancanti.* Un disegno reale mostra un solo pezzo affine della curva, e anche i punti all'infinito possono essere singolari.

Perciò lavoriamo con equazioni su un campo algebricamente chiuso. I disegni di questo capitolo sono reali, e diciamo che cosa manca.

## Due domande

1. La parte più bassa dipende dalle coordinate? Una curva in $\mathbb{P}^2$ non ha un pezzo affine preferito. Questo è l'argomento della @sec:pcrv-multiplicity.
2. Quando due punti singolari sembrano uguali? La terza e la quarta curva hanno la stessa parte più bassa $y^2$. Nella @sec:pcrv-double scopriamo quali dei termini successivi contano.

::: example ex:pcrv-hidden (I termini successivi)
Sia $\operatorname{char} k \ne 2$ e $f = y^2 - 2x^2y + x^4 + y^3$. La parte più bassa è $y^2$. I termini successivi sull'asse $x$ sembrano essere $x^4$, come per $y^2 + x^4$, dove due rami si toccano: $y^2 + x^4 = (y - ix^2)(y + ix^2)$ con $i^2 = -1$. Ma $f = (y - x^2)^2 + y^3$. Con $u = y - x^2$ si ha $f = u^2 + (x^2 + u)^3 = u^2 + x^6 + \cdots$. Quindi i due rami sono vicini a $u = \pm ix^3$. Tutti e due seguono la parabola $y = x^2$, e si toccano più strettamente di quelli di $y^2 + x^4 = 0$.
:::

Perciò prima di leggere un termine, dobbiamo scegliere le coordinate giuste, qui $x$ e $u$. In generale $u$ è $y$ meno una serie di potenze in $x$, e il lemma di Hensel lo troverà.

::: check chk:pcrv-opening
1. Trova la parte più bassa di $x^3 + y^3 - 3xy$ nell'origine, e nel punto $(1, 1)$ la parte più bassa di $x^2 + y^2 - 2$. Sia $k = \mathbb{C}$.
2. Ingrandisci la curva $y = x^2 + x^3$ nell'origine del fattore $1/t$, come sopra. Quale retta vedi per $t$ piccolo?
3. Perché il disegno reale di $x^2 + y^2 = 0$ nasconde un incrocio?
:::
