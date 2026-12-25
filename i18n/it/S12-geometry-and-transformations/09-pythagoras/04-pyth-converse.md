---
title: L'inverso
source: content/S12-geometry-and-transformations/09-pythagoras/04-pyth-converse.md
source_hash: "1edd8b78"
translator: agent
reviewed_by: ""
---

Il teorema di Pitagora dice: se un triangolo ha un angolo retto in $C$, allora $a^2 + b^2 = c^2$. Ora gira la frase: se $a^2 + b^2 = c^2$, il triangolo ha un angolo retto in $C$? Questa nuova frase è l'inverso del teorema. L'inverso è un'affermazione nuova e ha bisogno di una sua dimostrazione. Per esempio, «se una figura è un quadrato, allora ha quattro lati uguali» è vero, ma il suo inverso è falso, perché anche un rombo ha quattro lati uguali.

## La corda con dodici nodi

All'inizio del Capitolo 3, due giardinieri costruirono un triangolo con lati di 3 m, 4 m e 5 m usando delle corde. I costruttori usano la stessa idea. Prendono una corda ad anello con 12 nodi a distanze uguali e la tendono attorno a tre paletti, con 3, 4 e 5 parti sui lati, come nella @fig:pyth-rope. L'angolo tra i lati di 3 e 4 parti è un angolo retto. Perché?

::: figure fig:pyth-rope {fig=s12-pyth-rope width=0.45}
Una corda ad anello con 12 nodi a distanze uguali, tesa in un triangolo con 3, 4 e 5 parti sui lati. L'angolo tra i lati di 3 e 4 parti è un angolo retto.
:::

I lati hanno lunghezze 3, 4 e 5, e $3^2 + 4^2 = 9 + 16 = 25 = 5^2$. Quindi l'inverso, se è vero, spiega la corda.

::: theorem thm:pyth-converse (L'inverso del teorema di Pitagora)
Se i lati di un triangolo $ABC$ soddisfano $a^2 + b^2 = c^2$, allora l'angolo in $C$ è un angolo retto.
:::

::: proof
Costruisci un secondo triangolo $A'B'C'$ con un angolo retto in $C'$, il cateto $C'B' = a$ e il cateto $C'A' = b$. Il Capitolo 3 ha mostrato come disegnare un angolo retto e copiare una lunghezza con riga e compasso. Sia $d$ la sua ipotenusa $A'B'$, come nella @fig:pyth-converse.

Per il @thm:pyth-theorem, $d^2 = a^2 + b^2$. Per la condizione, $a^2 + b^2 = c^2$. Quindi $d^2 = c^2$. Le lunghezze $d$ e $c$ sono positive e hanno lo stesso quadrato, quindi $d = c$ per il @thm:sqr-one-root.

Ora i due triangoli hanno gli stessi tre lati: $a$, $b$ e $c = d$. Per il [[sss-test|criterio LLL]] (@thm:cng-sss), sono congruenti. Quindi i loro angoli opposti al lato $c$ sono uguali (@prop:cng-parts). L'angolo in $C'$ è un angolo retto, quindi anche l'angolo in $C$ è un angolo retto.
:::

::: figure fig:pyth-converse {fig=s12-pyth-converse width=0.85}
(a) Un triangolo $ABC$ con $a^2 + b^2 = c^2$; l'angolo in $C$ non è ancora noto. (b) Un triangolo $A'B'C'$ con un angolo retto in $C'$ e i cateti $a$ e $b$. La sua ipotenusa $d$ è uguale a $c$, quindi i due triangoli sono congruenti.
:::

La dimostrazione usa il teorema per dimostrare il suo inverso. Questo succede spesso in geometria.

::: example ex:pyth-test (Retto o non retto?)
Quali di questi triangoli hanno un angolo retto? (a) I lati 6, 8 e 10. (b) I lati 5, 6 e 8.

Soluzione. Controlla il lato più lungo, perché solo l'ipotenusa può essere il lato più lungo (@prop:pyth-longest). (a) $6^2 + 8^2 = 36 + 64 = 100 = 10^2$. Per il @thm:pyth-converse, il triangolo ha un angolo retto, opposto al lato 10. (b) $5^2 + 6^2 = 25 + 36 = 61$, ma $8^2 = 64$. La somma non è uguale al quadrato del lato più lungo. Se il triangolo avesse un angolo retto, il teorema darebbe $61 = 64$. Quindi non ha un angolo retto.
:::

## Acutangolo o ottusangolo

Che cosa succede quando $a^2 + b^2$ non è uguale a $c^2$? I due triangoli della @fig:pyth-not-right suggeriscono una risposta. Con l'angolo acuto in $C$, la somma $a^2 + b^2$ era maggiore di $c^2$. Con l'angolo ottuso, era minore. Per dimostrarlo, disegna la perpendicolare da $B$ alla retta $CA$, con piede $H$, come nella @fig:pyth-acute-obtuse. Esiste ed è unica per la @prop:apl-one-perpendicular-through. Sia $h = BH$ e $x = CH$.

::: figure fig:pyth-acute-obtuse {fig=s12-pyth-acute-obtuse width=0.95}
La perpendicolare da $B$ alla retta $CA$ la incontra in $H$. (a) L'angolo in $C$ è acuto, e $H$ sta dalla stessa parte di $A$ rispetto a $C$. (b) L'angolo in $C$ è ottuso, e $H$ sta dall'altra parte di $C$.
:::

::: proposition prop:pyth-acute-obtuse (L'angolo in C e i quadrati)
In un triangolo $ABC$:

1. se l'angolo in $C$ è acuto, allora $c^2 = a^2 + b^2 - 2bx$, quindi $c^2 < a^2 + b^2$;
2. se l'angolo in $C$ è ottuso, allora $c^2 = a^2 + b^2 + 2bx$, quindi $c^2 > a^2 + b^2$.
:::

::: proof
Prima di tutto, dove si trova $H$? Non è $C$, perché l'angolo in $C$ non è retto. Quindi $BHC$ è un triangolo con un angolo retto in $H$, e il suo angolo in $C$ è acuto, perché la somma degli angoli è $180^\circ$ (@thm:asum-triangle-sum). Se $H$ sta sulla semiretta da $C$ per $A$, questo angolo acuto è l'angolo $ACB$. Se $H$ sta dall'altra parte di $C$, l'angolo $ACB$ è il supplementare di quest'angolo acuto, quindi è ottuso. Quindi un angolo acuto in $C$ dà il caso (a), e un angolo ottuso dà il caso (b). In entrambi i casi $x > 0$.

Usiamo il teorema nel triangolo rettangolo $BHC$: $a^2 = x^2 + h^2$.

(1) La distanza da $H$ ad $A$ è $b - x$ oppure $x - b$, e il suo quadrato è $(b - x)^2$ in entrambi i casi. Nel triangolo rettangolo $BHA$ (se $H = A$, allora $c = h$ e la formula vale comunque),
$$
c^2 = (b - x)^2 + h^2 = b^2 - 2bx + x^2 + h^2 = b^2 - 2bx + a^2 .
$$
Qui $(b - x)^2 = b^2 - 2bx + x^2$ è la regola del quadrato di un binomio, che puoi controllare con un disegno come nella @sec:pyth-proof. Poiché $2bx > 0$, si ha $c^2 < a^2 + b^2$.

(2) La distanza da $H$ ad $A$ è $b + x$. Nel triangolo rettangolo $BHA$,
$$
c^2 = (b + x)^2 + h^2 = b^2 + 2bx + x^2 + h^2 = b^2 + 2bx + a^2 ,
$$
quindi $c^2 > a^2 + b^2$.
:::

Ogni angolo è acuto, retto o ottuso, e ogni caso dà un risultato diverso. Quindi le implicazioni valgono anche nel verso opposto.

::: theorem thm:pyth-angle-test (Il criterio per l'angolo in C)
In un triangolo $ABC$, l'angolo in $C$ è

- acuto esattamente quando $c^2 < a^2 + b^2$;
- retto esattamente quando $c^2 = a^2 + b^2$;
- ottuso esattamente quando $c^2 > a^2 + b^2$.
:::

::: proof
I tre casi dell'angolo si escludono a vicenda, e lo stesso vale per i tre casi del confronto. Per il @thm:pyth-theorem e la @prop:pyth-acute-obtuse, ogni caso dell'angolo dà il caso del confronto della sua riga. Ora sia $c^2 < a^2 + b^2$. Se l'angolo fosse retto, allora $c^2 = a^2 + b^2$; se fosse ottuso, allora $c^2 > a^2 + b^2$. Entrambi sono falsi, quindi l'angolo è acuto. Le altre due righe si dimostrano allo stesso modo.
:::

Per trovare il tipo di un triangolo intero, usa il criterio sul lato più lungo $c$. Gli altri due angoli sono sempre acuti. Per l'angolo in $A$, il lato $a$ non è più lungo di $c$, quindi $a^2 \le c^2 < b^2 + c^2$, e il @thm:pyth-angle-test con le lettere in un ordine diverso dice che l'angolo in $A$ è acuto. Lo stesso vale in $B$.

::: check chk:pyth-converse
1. Il triangolo con lati 9, 40 e 41 è un triangolo rettangolo?
2. Un triangolo ha i lati 4, 5 e 6. È un triangolo acutangolo, rettangolo o ottusangolo?
3. Uno studente dice: «Il triangolo 2, 3, 4 ha $2^2 + 3^2 = 13$, e 13 non è 16, quindi non ha un angolo retto. Quindi è acutangolo.» Che cosa c'è di sbagliato?
:::
