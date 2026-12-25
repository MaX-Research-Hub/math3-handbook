---
title: Un primo sguardo alle equazioni differenziali
source: content/N1-calculus/17-differential-equations/index.md
source_hash: "034b742b"
translator: agent
reviewed_by: ""
---

Una tazza di tè si raffredda più velocemente quando è calda che quando è tiepida. Una popolazione di batteri cresce più velocemente quando è numerosa. In entrambi i casi una legge di natura non dà la quantità stessa, ma il suo tasso di variazione in funzione della quantità. Un'equazione di questo tipo, fra una funzione incognita e la sua derivata, è un'equazione differenziale. La @fig:ode-direction-field mostra che aspetto ha un'equazione di questo tipo: in ogni punto fissa una pendenza, e una soluzione è una curva che segue tali pendenze.

::: figure fig:ode-direction-field {fig=n1-direction-field width=0.8}
Il campo di direzioni di $y' = y - x$: in ogni punto $(x, y)$ della griglia, un breve segmento con pendenza $y - x$. Le curve sono le soluzioni $y = x + 1 + Ce^x$ per $C = -1, -\tfrac12, -0.1, 0, 0.1, \tfrac12$. La retta $y = x + 1$ (la soluzione con $C = 0$) separa le soluzioni che crescono senza limite da quelle che decrescono senza limite.
:::

Il capitolo usa gli strumenti del volume per un nuovo tipo di problema. L'equazione $y' = ky$ ha esattamente come soluzioni le $Ce^{kx}$, e questo unico fatto copre crescita, decadimento e interessi. Due classi di equazioni del primo ordine hanno una formula risolutiva: le equazioni a variabili separabili, con l'equazione logistica per una popolazione, e le equazioni lineari, con il fattore integrante. L'equazione $y'' + y = 0$ di una molla ha esattamente come soluzioni le $a \cos x + b \sin x$. Ciò fornisce una nuova descrizione del seno e del coseno. Segue poi il teorema principale: se il secondo membro soddisfa una condizione di Lipschitz, il problema di Cauchy ammette esattamente una soluzione su un intervallo sufficientemente breve. La dimostrazione costruisce la soluzione come limite delle iterate di Picard, grazie alla convergenza uniforme del Capitolo 14. Il capitolo si conclude con il metodo di Eulero, che segue le pendenze a passi piccoli. Dimostriamo che il suo errore è al massimo una costante per il passo, ed eseguiamo un programma Go per questo metodo e per quello di Heun.

## Obiettivi

Dopo questo capitolo saprai:

- disegnare il campo di direzioni di un'equazione $y' = f(x, y)$ e leggervi la forma delle soluzioni;
- risolvere $y' = ky$, le equazioni a variabili separabili e le equazioni lineari del primo ordine, e usarle per crescita, decadimento, raffreddamento e il modello logistico;
- dimostrare che $a \cos x + b \sin x$ sono tutte le soluzioni di $y'' + y = 0$;
- enunciare e dimostrare il teorema di Picard e Lindelöf e la disuguaglianza di Grönwall, e fornire un'equazione con più di una soluzione;
- calcolare soluzioni con i metodi di Eulero e di Heun e stimare l'errore del metodo di Eulero.

## Prerequisiti

Ti servono la derivata e le sue regole dal Capitolo 7, con la regola della catena (@thm:chain-rule) e la derivata della funzione inversa (@thm:inverse-derivative). Dal Capitolo 8 ti serve che una funzione con derivata nulla su un intervallo è costante (@prop:zero-derivative-constant), il segno della derivata (@prop:derivative-sign-monotone) e la stima di Lipschitz (@prop:mvt-lipschitz). Ti serve l'integrale di una funzione continua (@thm:continuous-integrable, @thm:integral-properties) e il teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second). Per il teorema principale ti serve la convergenza uniforme dal Capitolo 14 (@thm:uniform-limit-continuous, @thm:uniform-limit-integral, @thm:weierstrass-m-test). Il teorema di Taylor (@thm:taylor-lagrange) fornisce l'errore del metodo di Eulero. Dal Capitolo 16 ti servono $\exp$, $\ln$, $\sin$ e $\cos$ con le loro derivate (@thm:exp-derivative, @def:log, @thm:sin-cos-derivatives).
