---
title: Note
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/notes.md
source_hash: "91b68edf"
translator: agent
reviewed_by: ""
---

## Storia

Ernst Hairer, Syvert Nørsett e Gerhard Wanner raccontano l'inizio della storia dei teoremi di esistenza [@hairer1993, Capitolo I]. Augustin-Louis Cauchy dimostrò nelle sue lezioni che i poligoni di Eulero convergono a una soluzione, e le dimostrazioni successive di esistenza derivano da quella.

Émile Picard introdusse il metodo delle approssimazioni successive in una lunga memoria del 1890 sulle equazioni alle derivate parziali [@picard1890]. Ogni approssimazione è l'integrale del secondo membro lungo quella precedente, come nel @thm:exu-picard-lindelof. Picard dimostrò la convergenza su un intervallo la cui lunghezza era anch'essa limitata dall'inverso della costante di Lipschitz. Ernst Lindelöf mostrò in una breve nota del 1894 che questa limitazione non è necessaria, e una nota a piè di pagina dice che Ivar Bendixson aveva trovato lo stesso risultato nel 1893 [@lindelof1894]. L'@exr:exu-lindelof-paper segue il suo ragionamento.

Giuseppe Peano dimostrò nel 1890 che un sistema con secondo membro continuo ammette una soluzione, senza condizione di Lipschitz, e mostrò che la soluzione non è necessariamente unica [@peano1890]. William Osgood dimostrò l'esistenza per un'equazione con secondo membro continuo nel 1898, con un altro metodo, e nello stesso articolo diede la condizione più debole per l'unicità che enuncia il @thm:exu-osgood [@osgood1898].

## Dove porta questo capitolo

Il Capitolo 4 dimostra che il flusso della @def:exu-flow è continuo, e di classe $C^1$ quando lo è il campo, con la disuguaglianza di Grönwall, e dimostra la formula di Liouville per le aree della @fig:exu-flow-map. Limita inoltre l'errore dei metodi numerici, del cui risultato l' @pit:exu-numerics-nonunique aveva avvertito. Il Capitolo 5 usa la @prop:exu-linear-growth per mostrare che le soluzioni dei sistemi lineari a coefficienti variabili vivono sull'intero intervallo dei coefficienti. Il Capitolo 9 linearizza un sistema in un equilibrio, e il Capitolo 10 si basa sull'@exr:exu-sublevel: una funzione che decresce lungo le soluzioni dimostra la stabilità. Il Capitolo 11 studia le orbite nel piano, con primi integrali per il pendolo e per il modello predatore-preda, e il Capitolo 12 gli insiemi limite delle orbite. N10 studia i flussi come sistemi dinamici.

## Altri libri

[@teschl2012, Capitolo 2] dimostra il teorema di Picard e Lindelöf, l'estensione alle soluzioni massimali e il teorema di Peano, e [@teschl2012, Capitolo 6] definisce il flusso, le orbite e gli insiemi invarianti. [@hirsch2013, Capitolo 7] tratta esistenza, unicità e flusso per sistemi non lineari, e [@hirsch2013, Capitolo 17] contiene le dimostrazioni. [@hairer1993, Capitolo I] presenta la teoria classica dell'esistenza con il suo contesto storico. In Mathlib un campo che soddisfa le ipotesi del teorema locale è `IsPicardLindelof`, e `IsPicardLindelof.exists_eq_forall_mem_Icc_hasDerivWithinAt` fornisce la soluzione sull'intervallo. L'unicità è `ODE_solution_unique`, con le varianti `ODE_solution_unique_of_mem_Icc` e `ODE_solution_unique_univ`. Un'applicazione localmente lipschitziana su un insieme è espressa con `LipschitzOnWith`. Un flusso è la struttura `Flow`, con la legge di gruppo `Flow.map_add`, e `Flow.orbit` e `IsInvariant` sono l'orbita e l'insieme invariante. Mathlib non contiene soluzioni massimali, nessun teorema sull'uscita da insiemi compatti e nessuna condizione di Osgood [@mathlib2026].
