---
title: Note
source: content/C1-numerical-analysis/12-stiffness/notes.md
source_hash: "4900f0f1"
translator: agent
reviewed_by: ""
---

## Cenni storici

C. F. Curtiss e J. O. Hirschfelder incontrarono la rigidità nel 1952 nelle equazioni della cinetica chimica [@curtiss1952]. Osservarono che i metodi espliciti richiedevano passi molto piccoli su soluzioni regolari e proposero le formule di differenziazione all'indietro come rimedio. Il sistema di reazione di H. H. Robertson del 1966 [@robertson1966] divenne il problema di prova standard.

G. Dahlquist diede alla teoria la sua forma nel 1963 [@dahlquist1963]. Definì l'A-stabilità, mostrò che il metodo dei trapezi la possiede e dimostrò la seconda barriera con il limite sulla costante d'errore. Nel 1964 J. C. Butcher studiò i metodi di Runge-Kutta impliciti e i metodi di Gauss di ordine $2 s$ [@butcher1964a], e così divennero possibili metodi A-stabili di ordine elevato. O. Widlund introdusse l'A-stabilità($\alpha$) nel 1967 per i metodi a più passi che la barriera esclude [@widlund1967]. Il codice di C. W. Gear del 1971 cambiò l'ordine e il passo dei metodi BDF, facendone lo strumento standard per i problemi rigidi [@gear1971].

Nel 1978 G. Wanner, E. Hairer e S. P. Nørsett introdussero le stelle d'ordine [@wanner1978]. Con esse stabilirono quali approssimazioni di Padé di $e^{z}$ siano A-stabili e trovarono nuove dimostrazioni delle barriere. Hairer e Wanner raccolsero la teoria e i codici, tra cui il codice Radau IIA di ordine 5, nel loro libro [@hairer1996].

## Dove porta

Il volume N4, Equazioni differenziali, studia le soluzioni delle equazioni che questo capitolo risolve. La maggior parte dei grandi sistemi rigidi deriva dalle equazioni alle derivate parziali mediante il metodo delle linee, come per l'@eq:stf-heat. Il volume C10, Metodi numerici per le equazioni alle derivate parziali, segue questa strada. Lì gli autovalori dell'operatore discreto crescono quando la griglia si infittisce e le regioni di questo capitolo decidono quali passi di tempo sono ammissibili. Ogni passo di un metodo implicito risolve un grande sistema lineare e il volume C3, Algebra lineare numerica, tratta i metodi iterativi per questi sistemi che il Capitolo 8 ha avviato.

## Altri libri

Hairer e Wanner [@hairer1996, Capitoli IV e V] è il riferimento standard, con le dimostrazioni delle barriere, le stelle d'ordine, la teoria dei metodi di Runge-Kutta impliciti e i dettagli dei codici di produzione. Iserles [@iserles2009] offre una trattazione chiara al livello di questo capitolo, stelle d'ordine incluse. Süli e Mayers [@suli2003] trattano le regioni di stabilità nel loro capitolo sui problemi di Cauchy, e Butcher [@butcher2016] tratta in profondità la stabilità dei metodi di Runge-Kutta e dei metodi lineari generali.
