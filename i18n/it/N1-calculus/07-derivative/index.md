---
title: La derivata
source: content/N1-calculus/07-derivative/index.md
source_hash: "a7b0a86b"
translator: agent
reviewed_by: ""
---

Una pietra cade da ferma. Dopo $t$ secondi ha percorso circa $s(t) = 5t^2$ metri. Tra gli istanti $1$ e $1 + h$ cade di $s(1 + h) - s(1) = 10h + 5h^2$ metri, quindi la sua velocità media in questo intervallo di tempo è $10 + 5h$ metri al secondo. Per $h = 0.1$ si ottiene $10.5$, e per $h = 0.001$ si ottiene $10.005$. Quando $h$ tende a 0 le velocità medie tendono a 10, e diciamo che 10 è la velocità della pietra nell'istante 1. Lo stesso limite si vede in un grafico. La velocità media è la pendenza della retta per due punti del grafico di $s$, e quando il secondo punto si avvicina al primo questa retta diventa la retta tangente. La @fig:der-secant-to-tangent lo mostra per un'altra funzione.

::: figure fig:der-secant-to-tangent {fig=n1-secant-to-tangent width=0.8}
Il grafico di $f(x) = x^2/4 + \tfrac12$ e le rette per $P = (1, f(1))$ e $Q_h = (1 + h, f(1 + h))$ per $h = 2, 1, \tfrac12$. Le loro pendenze sono $\tfrac12 + h/4$, cioè $1$, $\tfrac34$ e $\tfrac58$. Per $h \to 0$ le pendenze tendono a $\tfrac12$ e le rette si avvicinano alla retta tangente in $P$, disegnata a colori.
:::

La velocità e la pendenza sono entrambe limiti del tipo del Capitolo 5, in un punto dove il rapporto non è definito. Questo capitolo definisce la derivata come limite di questo tipo e la calcola per potenze, polinomi, funzioni razionali e radici. Poi mostra che una funzione derivabile è vicina alla sua retta tangente, con un errore piccolo rispetto al passo $h$. Volumi successivi estendono questa nozione di derivata a funzioni di più variabili. Seguono le regole per somme, prodotti, quozienti e composizioni, con una dimostrazione completa della regola della catena, e poi la regola per la derivata della funzione inversa. Il capitolo si conclude con le derivate di ordine superiore e le classi $C^k$ di funzioni con $k$ derivate continue. Le derivate di $\exp$, $\sin$ e $\cos$ richiedono le definizioni del Capitolo 16; qui queste funzioni compaiono solo in esempi che lo dichiarano.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare una derivata dalla definizione e stabilire in quali punti una funzione come $|x|$ non ha derivata;
- scrivere una funzione derivabile vicino a un punto come la sua retta tangente più un errore piccolo rispetto al passo, e stimare così dei valori;
- dimostrare e usare le regole per somme, prodotti, quozienti e composizioni, e la regola per la derivata della funzione inversa;
- calcolare derivate superiori e stabilire a quale classe $C^k$ appartiene una funzione come $x|x|$.

## Prerequisiti

Ti servono il limite di una funzione (la @def:function-limit), i limiti laterali (la @def:one-sided-limit) e le regole per i limiti di somme, prodotti e quozienti (la @prop:cont-limit-algebra), con il teorema del confronto per le funzioni (la @prop:cont-squeeze), tutti del Capitolo 5. Dallo stesso capitolo ti servono la continuità (la @def:continuous-at), la sua formulazione con le successioni (il @thm:sequential-criterion) e il fatto che una funzione continua conserva il segno vicino a un punto (la @prop:cont-sign). Dal Capitolo 6 ti servono le funzioni strettamente monotone (la @def:strictly-monotone) e la continuità delle loro inverse (il @thm:continuous-inverse). Le radici quadrate e le radici $n$-esime sono quelle del Capitolo 1 (il @thm:reals-nth-root). Le dimostrazioni per induzione e il teorema binomiale sono quelli di F1, Capitolo 7.
