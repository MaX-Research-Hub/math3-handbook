---
title: Aprire un incrocio
source: content/G7-algebraic-varieties/09-blowing-up/01-blw-opening.md
source_hash: "de6206e3"
translator: agent
reviewed_by: ""
---

## La pendenza come nuova coordinata

Sia $\operatorname{char} k \ne 2$ e sia $C$ il nodo $y^2 = x^3 + x^2$. Vicino all'origine la sua equazione è quasi $y^2 = x^2$, quindi nell'origine $C$ ha due rami, uno con pendenza $1$ e uno con pendenza $-1$. La pendenza della retta dall'origine a un punto $(x, y)$ con $x \ne 0$ è $y/x$. La prendiamo come nuova coordinata $y_1$, così $y = xy_1$. L'equazione di $C$ diventa
$$ x^2y_1^2 = x^3 + x^2 , \qquad \text{cioè} \qquad x^2(y_1^2 - x - 1) = 0 . $$ {#eq:blw-node}
Il fattore $x^2$ dice che $x = 0$ è soluzione per ogni $y_1$. L'altro fattore è la parabola liscia $x = y_1^2 - 1$. Incontra la retta $x = 0$ nei due punti $y_1 = 1$ e $y_1 = -1$, come nella @fig:blw-opening.

L'applicazione $(x, y_1) \mapsto (x, xy_1)$ dal piano nuovo a quello vecchio è l'applicazione dell'@ex:vdim-crush. È biiettiva fuori dalle rette $x = 0$ e manda la retta $x = 0$ del piano nuovo nell'origine. Ma la retta verticale $x = 0$ del piano vecchio ha pendenza $\infty$ e i suoi punti diversi dall'origine non hanno controimmagine. La curva $xy = x^3 + y^3$ ha un ramo nell'origine con questa retta tangente, e il piano nuovo ne mostra solo l'altro ramo. La coordinata $x_1 = x/y$ lo mostrerebbe. Per trattare tutte le direzioni allo stesso modo prendiamo le due carte insieme. L'insieme di tutte le pendenze è allora $k$ con un punto in più, una retta proiettiva $\mathbb{P}^1$.

## Tre domande

*Esiste sempre un ultimo passo?* Per il tacnodo $y^2 = x^4$ troviamo $x^2(y_1^2 - x^2) = 0$. Questo è ancora un incrocio, e serve un secondo passo.

*Che cosa perdiamo con il fattore $x^2$?* Il suo esponente è la molteplicità dell'origine su $C$. Questi esponenti determinano il numero dei punti comuni e il genere.

*Quali sono le nuove superfici?* Le due carte insieme formano una superficie che non è affine (@exr:blw-not-affine). Se partiamo da $\mathbb{P}^2$, otteniamo superfici proiettive e contiamo i punti comuni di curve su di esse.

::: check chk:blw-opening
1. Sostituisci $y = xy_1$ nell'equazione della cuspide $y^2 = x^3$. Qual è la nuova curva e in quali punti incontra la retta $x = 0$?
2. Quali punti $(x, y)$ non sono nell'immagine dell'applicazione $(x, y_1) \mapsto (x, xy_1)$?
3. Come appaiono le rette $y = cx$ con $c \in k$ nelle coordinate $(x, y_1)$?
:::
