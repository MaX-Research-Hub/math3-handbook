---
title: Corpi rigidi
source: content/C8-classical-mechanics/06-rigid-bodies/index.md
source_hash: "58cea503"
translator: agent
reviewed_by: ""
---

Tieni chiuso un libro con un elastico e lancialo in modo che ruoti attorno a uno dei suoi tre assi. Attorno all'asse più lungo ruota tranquillamente, e attorno all'asse passante per le copertine fa lo stesso. Attorno al terzo asse non è così: il libro si capovolge in aria, come nella @fig:rigb-opening. Non puoi impedirlo con un lancio più accurato. Perché?

::: figure fig:rigb-opening {fig=c8-rigb-opening width=1.0}
Una scatola lanciata attorno al suo asse intermedio (freccia), in quattro istanti. La freccia è fissata alla scatola e parte vicino alla direzione verticale del momento angolare. Dopo il tempo $T_f$ tra due ribaltamenti punta verso il basso, benché nessuna forza capovolga la scatola.
:::

Le posizioni di un corpo che ruota attorno a un punto fisso formano il gruppo $SO(3)$. Un moto è una curva in questo gruppo, e la sua velocità è un vettore, la velocità angolare. Questo vettore si può misurare dal corpo o dallo spazio, e le due misure danno risposte diverse. Nel sistema del corpo, il moto libero segue tre equazioni trovate da Eulero. Hanno due costanti, e le due costanti rispondono alla domanda sul libro. Con la gravità il corpo diventa una trottola. Allora le simmetrie del Capitolo 5 danno abbastanza costanti per la trottola simmetrica, e dicono con quanta velocità deve girare perché resti dritta.

## Obiettivi

Dopo questo capitolo potrai:

- descrivere la posizione di un corpo rigido mediante una rotazione, e mediante gli angoli di Eulero dove funzionano;
- passare dalla velocità angolare nel corpo a quella nello spazio;
- calcolare un tensore d'inerzia e trasportarlo in un altro punto fisso;
- ricavare le equazioni di Eulero e usare i loro due integrali;
- stabilire quali rotazioni di un corpo libero sono stabili e calcolare il tempo tra due ribaltamenti;
- ridurre la trottola simmetrica a un solo grado di libertà e trovare la velocità con cui resta dritta;
- calcolare una rotazione in modo che il risultato resti una rotazione.

## Prerequisiti

Da G4 ti servono i [[lie-group|gruppi di Lie]]: la varietà $SO(3)$ (@thm:smf-so3), la sua algebra di Lie come prodotto vettoriale (@prop:lgp-so3-cross), la formula di Rodrigues (@prop:lgp-rodrigues) e i quaternioni unitari (@thm:lgp-su2-so3). Da A1 ti servono gli [[principal-axes|assi principali]] (@cor:principal-axes). Da N2 ti servono il [[moment-of-inertia|momento d'inerzia]] (@def:moment-of-inertia) e il [[centre-of-mass|centro di massa]] (@def:centre-of-mass). Da N4 ti servono la stabilità (@def:lyap-stable), i teoremi di Ljapunov e Četaev (@thm:lyap-stability, @thm:lyap-chetaev) e il moto in una buca (@prop:phpl-period). Da questo volume ti servono il [[angular-momentum|momento angolare]] (@def:nwtn-angular-momentum), i [[natural-mechanical-system|sistemi naturali]] (@def:lagm-natural-system) e il [[dalembert-principle|principio di d'Alembert]] (@thm:lagm-dalembert). Da questo volume ti serve anche il teorema di Noether (@thm:symn-noether).
