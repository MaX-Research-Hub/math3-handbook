---
title: "A sinistra e a destra"
source: content/S17-functions-and-graphs/02-moving-graphs/02-tr-left-right.md
source_hash: "c8dbab0c"
translator: agent
reviewed_by: ""
---

Una lampada si accende a mezzogiorno e la sua temperatura segue una funzione $T(t)$, con $t$ in ore dopo mezzogiorno. Il giorno seguente la lampada si accende invece alle 15. Alle 17 è accesa da 2 ore, quindi la sua temperatura è $T(2)$. Al tempo $t$ dopo mezzogiorno è accesa da $t - 3$ ore, e la sua temperatura è $T(t - 3)$. Ogni evento del primo giorno avviene 3 ore dopo. Sull'asse del tempo il grafico si sposta di 3 a destra, anche se la formula sottrae 3. Questa sezione spiega il segno.

## Modificare l'ingresso prima della macchina

Sia $h$ un numero e sia $g(x) = f(x - h)$. La macchina $g$ prima sottrae $h$ dall'ingresso e poi fa funzionare $f$. Quindi $g$ accetta $x$ esattamente quando $f$ accetta $x - h$. Il dominio di $g$ è l'insieme dei numeri $a + h$ con $a$ nel dominio di $f$.

::: theorem thm:tr-horizontal (Traslazione orizzontale)
Sia $f$ una funzione, $h$ un numero e $g(x) = f(x - h)$ per ogni $x$ con $x - h$ nel dominio di $f$. Allora un punto $(a, b)$ appartiene al grafico di $f$ esattamente quando il punto $(a + h, b)$ appartiene al grafico di $g$. Quindi il grafico di $g$ è il grafico di $f$ spostato a destra di $h$ quando $h > 0$, e a sinistra di $-h$ quando $h < 0$.
:::

::: proof
Sia $(a, b)$ un punto del grafico di $f$. Allora $a$ è nel dominio di $f$ e $b = f(a)$. Il numero $x = a + h$ soddisfa $x - h = a$ nel dominio di $f$, quindi $x$ è nel dominio di $g$, e $g(a + h) = f(a + h - h) = f(a) = b$. Quindi $(a + h, b)$ è nel grafico di $g$.

Ora sia $(c, b)$ un punto del grafico di $g$. Poniamo $a = c - h$. Allora $a$ è nel dominio di $f$, e $b = g(c) = f(c - h) = f(a)$. Quindi $(a, b)$ è nel grafico di $f$, e $(c, b) = (a + h, b)$. Ogni punto del grafico di $g$ si ottiene così.
:::

Questo spostamento è una **traslazione orizzontale**. Ogni punto si muove lungo una retta orizzontale della stessa distanza $|h|$, quindi la forma non cambia. I valori di $g$ sono i valori di $f$, con ingressi diversi. Quindi l'immagine resta la stessa, e il dominio si sposta di $h$.

## Perché il segno sembra sbagliato

La dimostrazione dà il motivo. Il grafico di $g$ deve raggiungere in $a + h$ l'altezza che $f$ raggiunge in $a$. L'ingresso di $g$ deve essere $h$ più grande perché l'ingresso di $f$ sia uguale ad $a$. Quindi $g$ è in ritardo di $h$, e un grafico in ritardo sta a destra. Una buona verifica è un punto. Chiediti: «Dove $g$ fa ciò che $f$ fa in 0?» La risposta è dove $x - h = 0$, cioè in $x = h$.

::: example ex:tr-shape-right
La @fig:tr-right mostra il grafico di $y = f(x - 2)$ per la funzione $f$ della @fig:tr-shape. Il punto più alto $(-1, 3)$ di $f$ si sposta in $(1, 3)$, perché $1 - 2 = -1$. Il punto più basso $(1, 0)$ si sposta in $(3, 0)$. Il dominio $[-3, 3]$ diventa $[-1, 5]$: l'ingresso $x$ è ammesso quando $-3 \le x - 2 \le 3$, cioè quando $-1 \le x \le 5$. L'immagine resta $[0, 3]$.
:::

::: figure fig:tr-right {fig=s17-tr-right width=0.8}
Il grafico di $f$ (tratto pieno) e di $y = f(x - 2)$ (tratteggiato). Ogni punto si sposta di 2 unità a destra. Il dominio $[-3, 3]$ diventa $[-1, 5]$, e l'immagine $[0, 3]$ non cambia.
:::

::: example ex:tr-sqrt-left
La funzione $g(x) = \sqrt{x + 2}$ è $f(x - h)$ con $f(x) = \sqrt x$ e $h = -2$, perché $x + 2 = x - (-2)$. Quindi il suo grafico è il grafico di $\sqrt x$ spostato di 2 a sinistra. L'estremo $(0, 0)$ si sposta in $(-2, 0)$. Il dominio $[0, \infty)$ diventa $[-2, \infty)$, il che è coerente con la condizione $x + 2 \ge 0$.
:::

::: example ex:tr-reciprocal-right
Il grafico di $y = \frac{1}{x - 2}$ è il grafico di $y = \frac1x$ spostato di 2 a destra. La funzione $\frac1x$ esclude solo 0, quindi $\frac{1}{x - 2}$ esclude solo $x = 2$. Il grafico di $\frac1x$ si avvicina all'asse $y$, cioè $x = 0$. Il grafico spostato si avvicina alla retta $x = 2$. Il Capitolo 11 chiama asintoto una retta così.
:::

## Due traslazioni insieme

La forma canonica $y = a(x - h)^2 + k$ di S15 usa entrambe le traslazioni. S15 ha dimostrato che il suo grafico è il grafico di $y = ax^2$ spostato di $h$ a destra e di $k$ verso l'alto (@prop:par-vertex-form). I due teoremi di questo capitolo dimostrano ora la stessa cosa per ogni funzione.

::: proposition prop:tr-shifts-commute (Due traslazioni)
Sia $g(x) = f(x - h) + k$. Un punto $(a, b)$ appartiene al grafico di $f$ esattamente quando $(a + h, b + k)$ appartiene al grafico di $g$. Il risultato è lo stesso se prima si trasla verso l'alto e poi a destra, oppure prima a destra e poi verso l'alto.
:::

::: proof
Poniamo $u(x) = f(x - h)$. Allora $g(x) = u(x) + k$. Per il @thm:tr-horizontal, $(a, b)$ è nel grafico di $f$ esattamente quando $(a + h, b)$ è nel grafico di $u$. Per il @thm:tr-vertical, questo vale esattamente quando $(a + h, b + k)$ è nel grafico di $g$. Nell'altro ordine, poniamo $w(x) = f(x) + k$. Allora $g(x) = w(x - h)$, e gli stessi due teoremi danno gli stessi punti.
:::

::: example ex:tr-delay
Una ciclista va alla velocità costante di 6 m al secondo. La sua distanza da un ponte, in metri, $t$ secondi dopo mezzogiorno è $d(t) = 6t$. La sua amica va alla stessa velocità, ma parte 3 secondi dopo e 10 m dietro il ponte. La distanza dell'amica al tempo $t$ è $6(t - 3) - 10 = 6t - 28$ per $t \ge 3$. Il suo grafico è il grafico di $d$ spostato di 3 a destra e di 10 verso il basso. Le due rette sono parallele, quindi il distacco è sempre $6t - (6t - 28) = 28$ metri.
:::

::: pitfall pit:tr-inside-outside (Dentro e fuori)
Le funzioni $f(x - 3)$ e $f(x) - 3$ sono diverse. La prima sposta il grafico di 3 a destra, la seconda lo sposta di 3 verso il basso. Per $f(x) = x^2$ e $x = 0$ si ottiene $f(0 - 3) = 9$ e $f(0) - 3 = -3$. Una modifica dentro le parentesi agisce sulla coordinata $x$. Una modifica fuori agisce sulla coordinata $y$.
:::

::: pitfall pit:tr-direction (La direzione di una traslazione)
Il grafico di $f(x + 4)$ si trova 4 unità a sinistra del grafico di $f$, non a destra. Scrivi $x + 4 = x - (-4)$, quindi $h = -4$. Per verificare, trova dove il nuovo ingresso di $f$ è 0: $x + 4 = 0$ in $x = -4$.
:::

::: check chk:tr-left-right
1. Il punto $(5, 2)$ appartiene al grafico di $f$. Quale punto appartiene al grafico di $y = f(x + 3)$, e quale al grafico di $y = f(x - 1) + 4$?
2. Descrivi il grafico di $y = (x + 1)^2 - 5$ come grafico traslato di $y = x^2$. Indica il suo vertice e la sua immagine.
3. Il dominio di $f$ è $[0, 4]$. Trova il dominio di $g(x) = f(x - 2)$ e di $u(x) = f(x + 5)$.
4. Il grafico di $y = \sqrt{x}$ viene spostato di 3 a destra e di 1 verso il basso. Scrivi la formula del nuovo grafico e il suo dominio.
:::
