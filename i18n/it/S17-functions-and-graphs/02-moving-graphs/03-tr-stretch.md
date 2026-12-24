---
title: "Dilatazioni e compressioni"
source: content/S17-functions-and-graphs/02-moving-graphs/03-tr-stretch.md
source_hash: "190a17e8"
translator: agent
reviewed_by: ""
---

Una traslazione sposta un grafico senza cambiarne la forma. Una dilatazione ne cambia la forma. Una fotografia su uno schermo può essere allungata in altezza o allargata in larghezza. Allo stesso modo un grafico può essere allontanato dall'asse $x$ o dall'asse $y$. Moltiplicare l'uscita produce il primo effetto. Moltiplicare l'ingresso produce il secondo, con un effetto inverso, come per le traslazioni.

## Moltiplicare l'uscita

Sia $a > 0$ e $g(x) = a f(x)$ sul dominio di $f$. Ogni valore viene moltiplicato per $a$. I punti si muovono lungo rette verticali e ogni punto si allontana dall'asse $x$ o si avvicina. In questa sezione scriviamo $(p, q)$ per un punto, perché le lettere $a$ e $b$ sono i fattori.

::: theorem thm:tr-vertical-stretch (Dilatazione verticale)
Sia $f$ una funzione, $a > 0$ e $g(x) = a f(x)$ sul dominio di $f$. Allora un punto $(p, q)$ appartiene al grafico di $f$ esattamente quando il punto $(p, aq)$ appartiene al grafico di $g$.
:::

::: proof
I domini di $f$ e di $g$ sono lo stesso insieme. Sia $p$ un elemento del dominio. Il punto $(p, q)$ appartiene al grafico di $f$ esattamente quando $q = f(p)$. Poiché $a \ne 0$, questo vale esattamente quando $aq = a f(p) = g(p)$, cioè quando $(p, aq)$ appartiene al grafico di $g$.
:::

Questa trasformazione è una **dilatazione verticale** di fattore $a$. La distanza di ogni punto dall'asse $x$ viene moltiplicata per $a$. Per $a > 1$ il grafico diventa più alto. Per $0 < a < 1$ diventa più piatto e possiamo chiamare la trasformazione una compressione. I punti sull'asse $x$ non si muovono, quindi $f$ e $g$ hanno le stesse radici. Il dominio non cambia e l'immagine viene moltiplicata per $a$.

::: example ex:tr-shape-tall
La @fig:tr-vstretch mostra $y = 2f(x)$ e $y = \frac12 f(x)$ per la funzione $f$ della @fig:tr-shape. Il punto $(-1, 3)$ diventa $(-1, 6)$ e $(-1, 1.5)$. Il punto $(1, 0)$ resta dov'è. L'immagine $[0, 3]$ diventa $[0, 6]$ e $\left[0, \frac32\right]$.
:::

::: figure fig:tr-vstretch {fig=s17-tr-vstretch width=0.8}
Il grafico di $f$ (tratto pieno), di $y = 2f(x)$ (tratteggiato, più alto) e di $y = \frac12 f(x)$ (punteggiato, più piatto). Ogni punto si muove lungo una retta verticale. Il punto $(1, 0)$ sull'asse $x$ non si muove.
:::

## Moltiplicare l'ingresso

Sia $b > 0$ e $g(x) = f(bx)$. La macchina $g$ moltiplica l'ingresso per $b$ e poi applica $f$. Quindi $g$ accetta $x$ esattamente quando $f$ accetta $bx$.

::: theorem thm:tr-horizontal-stretch (Dilatazione orizzontale)
Sia $f$ una funzione, $b > 0$ e $g(x) = f(bx)$ per ogni $x$ tale che $bx$ appartenga al dominio di $f$. Allora un punto $(p, q)$ appartiene al grafico di $f$ esattamente quando il punto $\left(\frac{p}{b}, q\right)$ appartiene al grafico di $g$.
:::

::: proof
Sia $(p, q)$ un punto del grafico di $f$, quindi $q = f(p)$. Il numero $x = \frac{p}{b}$ soddisfa $bx = p$ nel dominio di $f$, e $g\left(\frac{p}{b}\right) = f(p) = q$. Quindi $\left(\frac{p}{b}, q\right)$ appartiene al grafico di $g$.

Ora sia $(c, q)$ un punto del grafico di $g$. Poniamo $p = bc$. Allora $p$ appartiene al dominio di $f$ e $q = g(c) = f(bc) = f(p)$. Quindi $(p, q)$ appartiene al grafico di $f$, e $(c, q) = \left(\frac{p}{b}, q\right)$.
:::

Questa trasformazione è una **dilatazione orizzontale** di fattore $\frac1b$. La distanza di ogni punto dall'asse $y$ viene moltiplicata per $\frac1b$. Quindi $f(2x)$ comprime il grafico alla metà della sua larghezza, e $f\left(\frac{x}{2}\right)$ lo allarga al doppio della sua larghezza. Il motivo è lo stesso delle traslazioni. La funzione $f(2x)$ fa in $x = 1$ ciò che $f$ fa in 2. È in anticipo, e ogni evento avviene a metà dell'ingresso. I punti sull'asse $y$ non si muovono. L'immagine non cambia e il dominio viene moltiplicato per $\frac1b$.

::: example ex:tr-shape-wide
La @fig:tr-hstretch mostra $y = f(2x)$ e $y = f\left(\frac x2\right)$. Per $f(2x)$ il punto $(-1, 3)$ va in $\left(-\frac12, 3\right)$, e il dominio $[-3, 3]$ diventa $\left[-\frac32, \frac32\right]$: l'ingresso $x$ è ammesso quando $-3 \le 2x \le 3$. Per $f\left(\frac x2\right)$ il punto $(-1, 3)$ va in $(-2, 3)$ e il dominio diventa $[-6, 6]$. L'immagine resta $[0, 3]$ in entrambi i casi.
:::

::: figure fig:tr-hstretch {fig=s17-tr-hstretch width=1}
Il grafico di $f$ (tratto pieno), di $y = f(2x)$ (tratteggiato, largo la metà) e di $y = f\left(\frac x2\right)$ (tratteggiato sottile, largo il doppio). Ogni punto si muove lungo una retta orizzontale. Il punto $(0, 1.5)$ sull'asse $y$ non si muove.
:::

## Due nomi per una trasformazione

Per alcune funzioni, una dilatazione orizzontale e una dilatazione verticale producono lo stesso grafico. Per $f(x) = x^2$ si ha $f(2x) = (2x)^2 = 4x^2 = 4f(x)$. Quindi il grafico di $y = 4x^2$ è la parabola $y = x^2$ compressa a metà della larghezza, ed è anche la stessa parabola allungata a quattro volte l'altezza. Allo stesso modo, per $x \ge 0$,
$$ \sqrt{4x} = \sqrt4 \cdot \sqrt x = 2\sqrt x. $$
La @fig:tr-squares mostra entrambi i casi. Questo fatto spiega perché tutte le parabole $y = ax^2$ con $a > 0$ hanno la stessa forma. Ciascuna è la parabola $y = x^2$ vista in un'altra scala.

::: figure fig:tr-squares {fig=s17-tr-squares width=1}
(a) $y = x^2$ (tratto pieno) e $y = (2x)^2 = 4x^2$ (tratteggiato). La compressione a metà della larghezza e la dilatazione a quattro volte l'altezza producono la stessa curva. (b) $y = \sqrt x$ (tratto pieno) e $y = \sqrt{4x} = 2\sqrt x$ (tratteggiato).
:::

::: proposition prop:tr-power-stretch (Dilatazioni di potenze)
Sia $n$ un intero positivo, $f(x) = x^n$ e $b > 0$. Allora $f(bx) = b^n f(x)$ per ogni $x$. Quindi per il grafico di $y = x^n$ la dilatazione orizzontale di fattore $\frac1b$ coincide con la dilatazione verticale di fattore $b^n$.
:::

::: proof
$f(bx) = (bx)^n = b^n x^n = b^n f(x)$, perché una potenza di un prodotto è il prodotto delle potenze.
:::

La funzione $f$ della @fig:tr-shape non ha questa proprietà. I suoi grafici $y = f(2x)$ e $y = 2f(x)$ hanno domini diversi, $\left[-\frac32, \frac32\right]$ e $[-3, 3]$, quindi sono diversi.

::: example ex:tr-replay
Una registrazione sonora dà la pressione dell'aria $P(t)$ al microfono $t$ secondi dopo l'inizio. Riprodotto alla doppia velocità, il suono al tempo $t$ è il suono della registrazione al tempo $2t$, quindi è $P(2t)$. Il grafico viene compresso alla metà della sua larghezza. Una registrazione di 60 secondi dura 30 secondi, perché $P(2t)$ richiede $0 \le 2t \le 60$. Ogni onda è lunga la metà, quindi il suono è più acuto.
:::

::: pitfall pit:tr-factor-direction (Il fattore di una dilatazione orizzontale)
Il grafico di $f(3x)$ è largo un terzo del grafico di $f$, non tre volte più largo. Il punto di $f$ in $x = 6$ va in $x = 2$, perché $3 \cdot 2 = 6$. Come per le traslazioni, verifica con un punto: dove fa la nuova funzione ciò che $f$ fa in $p$? Risolvi $3x = p$.
:::

::: check chk:tr-stretch
1. Il punto $(4, -2)$ appartiene al grafico di $f$. Quale punto appartiene al grafico di $y = 3f(x)$ e quale al grafico di $y = f(4x)$?
2. Il dominio di $f$ è $[-2, 6]$ e la sua immagine è $[1, 5]$. Trova il dominio e l'immagine di $y = \frac12 f(x)$ e di $y = f(2x)$.
3. Dimostra che $\left(\frac x3\right)^2 = \frac19 x^2$. Descrivi il grafico di $y = \frac19 x^2$ in due modi.
4. Il grafico di $y = \sqrt{9x}$ è una dilatazione verticale del grafico di $y = \sqrt x$? Di quale fattore?
:::
