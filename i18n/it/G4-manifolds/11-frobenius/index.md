---
title: Distribuzioni e teorema di Frobenius
source: content/G4-manifolds/11-frobenius/index.md
source_hash: "8a0ab12f"
translator: agent
reviewed_by: ""
---

Un campo vettoriale assegna una retta in ogni punto, e il Capitolo 5 ha mostrato che queste rette sono sempre tangenti a delle curve. Un campo di piani richiede invece delle superfici. I piani orizzontali $dz = 0$ di $\mathbb{R}^3$ sono tangenti ai piani $z = c$. I piani $\ker(dz - y \, dx)$ si inclinano sempre di più al crescere di $y$, e nessuna superficie, per piccola che sia, è tangente a essi. La @fig:frb-opening mostra i due campi di piani. Il teorema di Frobenius dice che la parentesi di Lie decide tra i due casi.

::: figure fig:frb-opening {fig=g4-frb-opening width=1.0}
Due campi di piani in $\mathbb{R}^3$. (a) I piani orizzontali $dz = 0$ in una griglia di punti, impilati nelle superfici $z = c$. (b) I piani $\ker(dz - y \, dx)$ negli stessi punti. Ognuno contiene la direzione di $\partial/\partial y$, e la sua pendenza nella direzione di $x$ è $y$, quindi i piani ruotano al crescere di $y$. Nessuna superficie è tangente a essi.
:::

La Sezione 11.1 definisce una distribuzione, cioè un campo liscio di piani di dimensione $k$, e dà gli esempi del capitolo. La Sezione 11.2 definisce le varietà integrali e le distribuzioni involutive, e dimostra che una distribuzione con varietà integrali è involutiva. Per il nucleo di una $1$-forma $\theta$ riduce l'involutività all'equazione $\theta \wedge d\theta = 0$. La Sezione 11.3 dimostra il teorema di Frobenius per induzione a partire dal teorema della scatola di flusso del Capitolo 5, e dimostra che campi indipendenti che commutano sono campi coordinati.

La Sezione 11.4 incolla le varietà integrali nelle foglie di una foliazione. I suoi esempi sono le sfere centrate nell'origine, le rette di Kronecker sul toro e la foliazione di Reeb del toro pieno. La Sezione 11.5 applica il teorema alle equazioni totali $u_x = f$, $u_y = g$. La Sezione 11.6 guarda che cosa succede quando il teorema non vale: i piani dell'auto che avanza e sterza, e il teorema di Chow secondo cui le parentesi di Lie permettono all'auto di raggiungere ogni posizione.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un campo di piani è involutivo, con le parentesi di un riferimento locale o con $\theta \wedge d\theta = 0$;
- dimostrare il teorema di Frobenius a partire dal teorema della scatola di flusso, e trovare carte piatte in esempi concreti;
- raddrizzare una famiglia di campi indipendenti che commutano in campi coordinati;
- descrivere le foglie delle foliazioni in sfere, di Kronecker e di Reeb;
- risolvere un'equazione totale compatibile $u_x = f$, $u_y = g$, e verificare la condizione di compatibilità;
- calcolare il movimento laterale di un'auto che parcheggia come parentesi di Lie, ed enunciare il teorema di Chow;
- verificare l'involutività e seguire campi di piani al calcolatore.

## Prerequisiti

Capitolo 5: flussi, parentesi di Lie, lo scarto dei quattro flussi, flussi che commutano e teorema della scatola di flusso. Capitolo 3: sottovarietà immerse, teorema del rango e la retta densa sul toro. Capitolo 6: sottofibrati. Capitolo 8: la derivata esterna e la sua formula invariante. Capitolo 10: il lemma di Poincaré. Da N2, $1$-forme chiuse e uguaglianza delle derivate parziali miste.
