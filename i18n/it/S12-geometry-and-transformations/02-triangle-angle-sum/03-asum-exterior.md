---
title: L'angolo esterno
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/03-asum-exterior.md
source_hash: "288f39ce"
translator: agent
reviewed_by: ""
---

Disegna un triangolo $ABC$ e prolunga il lato $BC$ oltre $C$. In $C$ appare un nuovo angolo, fuori dal triangolo. In questa sezione ne troviamo l'ampiezza dagli angoli in $A$ e in $B$, e poi risolviamo il rompicapo della stella.

## L'angolo esterno di un triangolo

::: definition def:asum-exterior (Angolo esterno)
Sia $ABC$ un triangolo e sia $D$ un punto sulla retta $BC$ oltre $C$. L'angolo $\angle ACD$ formato dal lato $CA$ e dal prolungamento $CD$ è un **angolo esterno** del triangolo in $C$. Gli angoli in $A$ e in $B$ sono i due angoli interni opposti a esso.
:::

L'angolo esterno in $C$ e l'angolo del triangolo in $C$ stanno fianco a fianco sulla retta $BD$. Quindi sono supplementari. In ogni vertice ci sono due angoli esterni, uno per parte, perché puoi prolungare l'uno o l'altro dei due lati. Sono opposti al vertice, quindi sono uguali per il @thm:apl-vertically-opposite.

::: theorem thm:asum-exterior (Teorema dell'angolo esterno)
Un angolo esterno di un triangolo è uguale alla somma dei due angoli interni opposti a esso.
:::

::: proof
Siano $a$, $b$ e $c$ gli angoli del triangolo e sia $d$ l'angolo esterno in $C$, come nella @fig:asum-exterior (a). Gli angoli $c$ e $d$ formano un angolo piatto, quindi $c + d = 180^\circ$. Per il @thm:asum-triangle-sum, $a + b + c = 180^\circ$. Quindi $c + d = a + b + c$, e quindi $d = a + b$.
:::

::: figure fig:asum-exterior {fig=s12-asum-exterior width=0.9}
(a) L'angolo esterno $d$ in $C$ è uguale ad $a + b$. (b) La dimostrazione di Euclide: la retta $CE$ è parallela a $BA$. L'angolo $a$ riappare in $C$ come angolo alterno interno, e l'angolo $b$ come angolo corrispondente.
:::

Euclide dimostra questo teorema insieme alla somma degli angoli, nel Libro I, Proposizione 32 [@joyce1996c]. Traccia la retta $CE$ parallela a $BA$ dentro l'angolo esterno, come nella @fig:asum-exterior (b). La trasversale $AC$ dà $\angle ACE = a$, perché sono angoli alterni interni. La trasversale $BD$ dà $\angle ECD = b$, perché sono angoli corrispondenti. Quindi si ha subito $d = a + b$, e poi $a + b + c = d + c = 180^\circ$.

::: corollary cor:asum-exterior-larger (L'angolo esterno è maggiore)
Un angolo esterno di un triangolo è maggiore di ciascuno dei due angoli interni opposti a esso.
:::

::: proof
L'angolo esterno è $a + b$. Gli angoli $a$ e $b$ sono entrambi maggiori di $0^\circ$, quindi $a + b$ è maggiore di $a$ e maggiore di $b$.
:::

::: example ex:asum-exterior-eq (Equazioni con un angolo esterno)
(a) L'angolo esterno in $C$ è $130^\circ$ e i due angoli interni opposti sono $x$ e $x + 20^\circ$. Per il @thm:asum-exterior, $x + (x + 20) = 130$. Quindi $2x = 110$ e $x = 55$. Gli angoli sono $55^\circ$ e $75^\circ$. L'angolo del triangolo in $C$ è $180^\circ - 130^\circ = 50^\circ$. Verifica: $55 + 75 + 50 = 180$.

(b) Un angolo esterno di un triangolo isoscele, nel vertice tra i lati uguali, è $110^\circ$. I due angoli alla base sono uguali e hanno per somma $110^\circ$, quindi ciascuno è $55^\circ$.
:::

::: pitfall pit:asum-wrong-pair (La coppia sbagliata)
L'angolo esterno in $C$ è la somma degli angoli in $A$ e in $B$, non degli angoli in $C$ e in un altro vertice. L'angolo in $C$ è accanto all'angolo esterno ed è il suo supplementare. Prima di sommare, metti un dito sull'angolo esterno e somma i due angoli che sono lontani da esso.
:::

## Il rompicapo della stella

Torniamo ora alla stella della @fig:asum-opening.

::: proposition prop:asum-star (Le punte di una stella)
Disegna una stella a cinque punte in un solo tratto, in modo che ciascuno dei suoi cinque segmenti ne incroci altri due. Allora gli angoli nelle sue cinque punte hanno per somma $180^\circ$.
:::

::: proof
Chiamiamo le punte $A$, $B$, $C$, $D$ ed $E$ attorno alla stella, come nella @fig:asum-star. La penna va da $A$ a $C$, a $E$, a $B$, a $D$ e di nuovo ad $A$. Siano $a$, $b$, $c$, $d$ ed $e$ gli angoli nelle punte. La retta $EB$ incontra la retta $AD$ in $X$ e la retta $AC$ in $Y$.

Guarda il triangolo $DXB$. Gli angoli in $D$ e in $B$ sono le punte $d$ e $b$. L'angolo $\angle AXY$ è formato tra il prolungamento $XA$ del lato $DX$ e il lato $XB$. Quindi è un angolo esterno di questo triangolo, e $\angle AXY = b + d$ per il @thm:asum-exterior.

 Allo stesso modo, $\angle AYX$ è un angolo esterno del triangolo $CYE$, con le punte $c$ ed $e$ opposte a esso. Quindi $\angle AYX = c + e$.

Ora gli angoli del triangolo $AXY$ sono $a$, $b + d$ e $c + e$. Per il @thm:asum-triangle-sum, $a + b + c + d + e = 180^\circ$.
:::

::: figure fig:asum-star {fig=s12-asum-star width=0.55}
Nel triangolo $AXY$ colorato, l'angolo $x$ è un angolo esterno del triangolo $DXB$, quindi $x = b + d$. L'angolo $y$ è un angolo esterno del triangolo $CYE$, quindi $y = c + e$.
:::

Quindi Ben non può disegnare una stella le cui punte abbiano per somma $200^\circ$. Le misure di Mai hanno dato $180^\circ$, e ora sappiamo perché. Una misura che dà $181^\circ$ ha un errore di un grado.

::: check chk:asum-exterior
1. I due angoli interni opposti a un angolo esterno sono $48^\circ$ e $67^\circ$. Trova l'angolo esterno e il terzo angolo del triangolo.
2. Un angolo esterno di un triangolo è $90^\circ$. Che tipo di triangolo è?
3. Un angolo esterno di un triangolo può essere $20^\circ$, se uno degli angoli interni opposti a esso è $35^\circ$? Quale risultato te lo dice?
4. Quattro punte di una stella a cinque punte sono $40^\circ$, $32^\circ$, $28^\circ$ e $45^\circ$. Trova la quinta punta.
:::
