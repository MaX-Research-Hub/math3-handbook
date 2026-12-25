---
title: Le equazioni del primo ordine e i metodi per risolverle
source: content/N4-ordinary-differential-equations/01-first-order/index.md
source_hash: "44332e5e"
translator: agent
reviewed_by: ""
---

Un'equazione del primo ordine $y' = f(t, y)$ dà la pendenza della curva incognita in ogni punto del piano. In N1 abbiamo risolto due classi di queste equazioni con una formula, quelle a variabili separabili e quelle lineari, e abbiamo disegnato il campo di direzioni delle altre. La maggior parte delle equazioni non ammette una formula per le soluzioni. Anche in questi casi il campo di direzioni dice molto sulle soluzioni. Nella @fig:foe-opening il campo di $y' = y^2 - t$ divide le soluzioni in due tipi. Le soluzioni del primo tipo piegano verso il basso e poi seguono il ramo inferiore della parabola $t = y^2$ per ogni tempo. Le soluzioni del secondo tipo piegano verso l'alto e lasciano il disegno in tempo finito. Una sola soluzione, in colore, separa i due tipi.

::: figure fig:foe-opening {fig=n4-foe-opening width=0.8}
Il campo di direzioni di $y' = y^2 - t$, la parabola $t = y^2$ dove la pendenza è $0$ (tratteggiata) e sette soluzioni. Le soluzioni sotto la curva in colore scendono nella regione lungo $y = -\sqrt{t}$ e vi restano. Quelle sopra tendono all'infinito in tempo finito. La curva in colore parte da $y(0) = 0.7290$ e segue $y = \sqrt{t}$.
:::

Questo capitolo raccoglie i metodi per le equazioni del primo ordine. Alcuni danno formule. Un'equazione esatta dice che una certa funzione è costante lungo la soluzione, quindi le sue soluzioni sono curve di livello di un potenziale, come in N2. Una sostituzione trasforma un'equazione omogenea in una a variabili separabili e un'equazione di Bernoulli in una lineare. Un'equazione di Riccati come $y' = y^2 - t$ diventa un'equazione lineare del secondo ordine. Questo spiega la soluzione della @fig:foe-opening che separa le altre: viene dalla funzione di Airy.

Altri metodi danno un disegno al posto di una formula. Le isocline mettono ordine nel campo di direzioni. Per un'equazione autonoma $y' = f(y)$ l'intero comportamento delle soluzioni sta su una sola retta, la retta di fase, con gli equilibri segnati come punti. Quando $f$ dipende da un parametro, gli equilibri possono apparire, fondersi e sparire. Queste sono le biforcazioni, e spiegano perché una popolazione di pesci può crollare quando si pesca appena un po' di più. L'ultima sezione risolve le equazioni con un programma, usando il metodo di Runge-Kutta classico. I capitoli successivi usano questo metodo per tutti i loro disegni calcolati.

## Obiettivi

Dopo questo capitolo saprai:

- impostare un'equazione del primo ordine a partire da un modello di raffreddamento, mescolamento, caduta o crescita, e distinguere la soluzione generale da una particolare;
- tracciare le soluzioni a partire dalle isocline e intrappolare le soluzioni tra due barriere;
- verificare se un'equazione è esatta, trovare il suo potenziale e trovare un fattore integrante che dipenda da una sola variabile;
- risolvere per sostituzione le equazioni omogenee, di Bernoulli e di Riccati;
- disegnare la retta di fase di un'equazione autonoma e decidere quali equilibri attraggono;
- trovare le biforcazioni sella-nodo, transcritiche e a forcone di una famiglia, e disegnarne il diagramma di biforcazione;
- risolvere un'equazione con i metodi di Eulero, di Heun e di Runge-Kutta, e confrontarne gli errori.

## Prerequisiti

Da N1, Capitolo 17 ti servono il campo di direzioni, le equazioni a variabili separabili e lineari, il teorema di Picard e Lindelöf e i metodi di Eulero e di Heun (@def:ode-first-order, @def:solution-ivp, @prop:ode-separable, @thm:linear-first-order, @thm:picard-lindelof, @alg:euler-method, @alg:heun-method). Da N2 ti servono le derivate parziali, il teorema di Schwarz, il teorema delle funzioni implicite in due variabili e i campi conservativi con il lemma di Poincaré (@thm:schwarz, @thm:implicit-function-two-variables, @def:conservative-field, @thm:poincare-lemma). Da N3 ti serve la dipendenza continua della soluzione dal dato iniziale (@thm:cmap-dependence). Il Capitolo 3 dimostra di nuovo i risultati di esistenza di questo capitolo per i sistemi, e il Capitolo 4 analizza gli errori dei metodi della @sec:foe-numerics.
