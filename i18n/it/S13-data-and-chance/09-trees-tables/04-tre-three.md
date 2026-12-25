---
title: Tre fasi e una verifica sperimentale
source: content/S13-data-and-chance/09-trees-tables/04-tre-three.md
source_hash: "98c1b503"
translator: agent
reviewed_by: ""
---

Mai lancia tre monete. Leo dice: «Possono uscire 0, 1, 2 o 3 teste, quindi ciascuna ha probabilità $\tfrac{1}{4}$.» Mai disegna un diagramma ad albero, e la classe lancia tre monete 400 volte per controllare.

## Tre fasi

::: proposition prop:tre-three (La regola del prodotto per tre fasi)
Supponiamo che la prima fase di un esperimento abbia $m$ risultati e che dopo ciascuno di essi la seconda fase abbia $n$ risultati. Supponiamo anche che dopo ciascuna coppia di risultati la terza fase abbia $k$ risultati. Allora l'esperimento ha $m \times n \times k$ esiti.
:::

::: proof
Consideriamo le prime due fasi insieme come un'unica fase. Per il @thm:tre-product questa ha $m \times n$ risultati. Dopo ciascuno di essi la terza fase ha $k$ risultati, quindi il @thm:tre-product, usato una seconda volta, dà $(m \times n) \times k$ esiti.
:::

 Allo stesso modo, quattro fasi danno $m \times n \times k \times l$ esiti, e così via. La @fig:tre-three-coins mostra i $2 \times 2 \times 2 = 8$ percorsi di tre monete.

::: figure fig:tre-three-coins {fig=s13-tre-three-coins width=0.8}
L'albero di tre monete ha 8 percorsi. Il numero di teste è 3 in un percorso, 2 in tre percorsi, 1 in tre percorsi e 0 in un percorso.
:::

::: example ex:tre-three-coins (Il numero di teste)
Gli 8 percorsi sono equiprobabili. Quindi $P(\text{0 teste}) = \tfrac{1}{8}$, $P(\text{1 testa}) = \tfrac{3}{8}$, $P(\text{2 teste}) = \tfrac{3}{8}$ e $P(\text{3 teste}) = \tfrac{1}{8}$. I quattro risultati di Leo non sono equiprobabili. La probabilità di ottenere almeno una testa è $1 - \tfrac{1}{8} = \tfrac{7}{8}$.
:::

::: example ex:tre-three-goals (I tre rigori di Leo)
Nel Capitolo 8 una simulazione ha dato 0.35 per tre gol in tre rigori. Ora contiamo. Un blocco di tre cifre casuali ha $10 \times 10 \times 10 = 1000$ risultati equiprobabili, per la @prop:tre-three. Tre gol significa tre cifre da 0 a 6, e questo accade in $7 \times 7 \times 7 = 343$ blocchi. Quindi la probabilità è $\tfrac{343}{1000} = 0.343$. Tre errori accadono in $3 \times 3 \times 3 = 27$ blocchi, con probabilità 0.027.
:::

## Una verifica sperimentale

Un albero dà le probabilità, un esperimento dà le frequenze relative. Se l'albero è corretto, le frequenze relative di molte prove dovrebbero avvicinarsi alle sue probabilità, come nel Capitolo 8.

::: example ex:tre-check (Verificare l'albero di tre monete)
Verifica le probabilità dell'@ex:tre-three-coins con un esperimento.

Passo 1. Prevedi. In 400 lanci di tre monete, aspettati circa $\tfrac{1}{8} \times 400 = 50$ lanci con 0 teste, 150 con 1 testa, 150 con 2 teste e 50 con 3 teste.

Passo 2. Fai l'esperimento. Ognuno di 20 alunni lancia tre monete 20 volte. La classe ottiene 0 teste 52 volte, 1 testa 148 volte, 2 teste 152 volte e 3 teste 48 volte.

Passo 3. Calcola le frequenze relative: $\tfrac{52}{400} = 0.13$, $\tfrac{148}{400} = 0.37$, $\tfrac{152}{400} = 0.38$ e $\tfrac{48}{400} = 0.12$.

Passo 4. Confrontale con 0.125, 0.375, 0.375 e 0.125, come nella @fig:tre-check. Ogni frequenza relativa dista dalla sua probabilità meno di 0.01, quindi l'esperimento è in accordo con l'albero.
:::

::: figure fig:tre-check {fig=s13-tre-check width=0.85}
I 400 lanci di tre monete della classe. Le barre sono le frequenze relative di 0, 1, 2 e 3 teste; i tratti tratteggiati sono le probabilità $\tfrac{1}{8}$, $\tfrac{3}{8}$, $\tfrac{3}{8}$ e $\tfrac{1}{8}$ dell'albero.
:::

::: example ex:tre-reject (Un controesempio: il modello di Leo non supera la verifica)
Il modello di Leo dà a ogni numero di teste la probabilità 0.25, quindi prevede circa 100 lanci con 0 teste su 400. La classe ne ha avuti 52, una frequenza relativa di 0.13. È lontana da 0.25, e lo stesso vale per 3 teste. L'esperimento non è in accordo con il modello di Leo, ma lo è con l'albero.
:::

Un esperimento non può dimostrare che una probabilità è esatta. Ma una grande differenza tra molte prove e una previsione mostra che il modello è sbagliato, oppure che le monete non sono equilibrate.

::: pitfall pit:tre-small-check (Una verifica richiede molte prove)
Leo lancia tre monete 8 volte e ottiene 3 teste due volte. Dice che l'albero, con $\tfrac{1}{8}$, è sbagliato. Ma 8 prove sono troppo poche: come nel Capitolo 8, le frequenze relative di poche prove variano molto. Una verifica richiede molte prove, come le 400 della classe.
:::

::: check chk:tre-three
1. Quanti esiti ha l'esperimento «lancia una moneta, lancia un dado e fai girare una ruota con 4 parti uguali»?
2. Con tre monete, calcola la probabilità di al massimo una testa.
3. Una famiglia ha tre figli. Calcola la probabilità che tutti e tre siano femmine.
4. La classe lancia tre monete 800 volte. Quanti lanci con esattamente 2 teste si deve aspettare?
:::
