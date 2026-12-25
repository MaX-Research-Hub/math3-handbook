---
title: Note
source: content/N1-calculus/08-mean-value/notes.md
source_hash: "321d8819"
translator: agent
reviewed_by: ""
---

## Storia

Pierre de Fermat trovò massimi e minimi con un metodo che confronta $f(x)$ con $f(x + e)$, divide la differenza per $e$ e poi pone $e = 0$. Ci lavorò a Bordeaux alla fine degli anni Venti del Seicento, prima dell'analisi di Newton e Leibniz. Cartesio attaccò il metodo, ma alla fine si riconobbe che Fermat aveva ragione [@oconnor2002f]. Per questo il @thm:fermat-extremum porta il suo nome.

Michel Rolle enunciò il suo teorema nel 1691 per i polinomi, in un lavoro sulle radici delle equazioni. Non usò le derivate nel senso moderno, ed era critico verso l'analisi. Il nome «teorema di Rolle» arrivò solo nel 1846, da Giusto Bellavitis [@oconnor2008r]. Lagrange enunciò il teorema del valor medio nel 1797, pensando al termine di errore dei polinomi di Taylor del Capitolo 9. Cauchy lo dimostrò nelle sue lezioni del 1823 e in seguito diede la forma del @thm:cauchy-mean-value. Hairer e Wanner [@hairer2008] seguono questi passi, con gli argomenti originali.

Il primo libro di testo di analisi, l'*Analyse des infiniment petits* del marchese de L'Hôpital, apparve nel 1696. Contiene la regola per il rapporto $0/0$, ma la regola e gran parte del libro venivano dalle lezioni che Johann Bernoulli diede a L'Hôpital in cambio di un compenso [@oconnor2008h]. Gaston Darboux dimostrò nel 1875 che una derivata assume tutti i valori compresi tra due dei suoi valori, anche quando non è continua [@darboux1875]. Johan Jensen studiò le funzioni convesse nel 1906 e ricavò molte disuguaglianze tra medie da quella che ora porta il suo nome [@jensen1906]. Edmund Landau dimostrò la disuguaglianza dell'@exr:mvt-landau nel 1913 e mostrò che la sua costante è la migliore possibile [@landau1913].

## Dove porta questo capitolo

Il Capitolo 9 estende il teorema del valor medio al teorema di Taylor, che stima l'errore di un'approssimazione polinomiale con una derivata superiore, e dà il criterio della seconda derivata per gli estremi locali. Il Capitolo 11 usa il @cor:mvt-same-derivative per dimostrare che due primitive di una funzione differiscono per una costante, e questo è un passo verso il teorema fondamentale del calcolo integrale. Il Capitolo 13 usa la stima della @prop:mvt-lipschitz per dimostrare che le iterazioni e il metodo di Newton convergono, come nell'@exr:mvt-contraction. Il Capitolo 16 usa l'@exr:mvt-exp-unique per caratterizzare la funzione esponenziale, e il @thm:lhopital per i limiti con $\exp$, $\ln$, $\sin$ e $\cos$. Per le funzioni di più variabili, il teorema del valor medio vale lungo ogni segmento, e le funzioni convesse diventano l'oggetto dell'ottimizzazione convessa.

## Altri libri

Spivak [@spivak2008, Capitolo 11] dà i teoremi di questo capitolo, con la regola di L'Hôpital, la convessità e lo studio dei grafici, e molti esercizi. Abbott [@abbott2015, Capitolo 5] dimostra i teoremi del valor medio, il teorema di Darboux e la regola di L'Hôpital per entrambe le forme $0/0$ e $\infty/\infty$. Rudin [@rudin1976, Capitolo 5] dimostra i teoremi in poche pagine, con la regola di L'Hôpital per i limiti laterali e la disuguaglianza di Landau come esercizio.
