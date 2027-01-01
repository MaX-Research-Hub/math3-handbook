---
title: Note
source: content/C1-numerical-analysis/11-multistep-methods/notes.md
source_hash: "cb1dd003"
translator: agent
reviewed_by: ""
---

## Cenni storici

J. C. Adams ideò i metodi espliciti che portano oggi il suo nome per calcolare la forma delle gocce di fluido, e apparvero in un libro di F. Bashforth nel 1883 [@bashforth1883]. F. R. Moulton aggiunse i metodi impliciti nel 1926 per problemi balistici [@moulton1926], e li usò come correttori di quelli espliciti. W. E. Milne rese popolari le coppie di predittore e correttore, con la stima dell'errore dell'@eq:lmm-milne e il metodo d'ordine 4 che porta il suo nome e quello di Simpson [@hairer1993, Sezione III.1]. C. F. Curtiss e J. O. Hirschfelder proposero le formule di differenziazione all'indietro nel 1952 per le equazioni della cinetica chimica, le cui soluzioni hanno parti che decrescono con velocità di ordini di grandezza diversi [@curtiss1952].

La teoria generale iniziò con G. Dahlquist nel 1956 [@dahlquist1956]. Dimostrò che un metodo consistente converge se e solo se è zero-stabile e trovò la barriera sull'ordine. P. Henrici diede alla teoria la sua forma standard nel suo libro del 1962, con l'analisi dell'errore per i valori iniziali e per l'arrotondamento [@henrici1962]. C. W. Gear scrisse nel 1971 il primo codice ampiamente utilizzato che varia il passo e l'ordine dei metodi di Adams e BDF insieme [@gear1971]. C. W. Cryer dimostrò nel 1972 che il BDF$k$ è zero-stabile solo per $k \le 6$ [@cryer1972].

## Dove porta

Il Capitolo 12 applica i metodi di questo capitolo a $y' = \lambda y$ con un $h \lambda$ fisso al posto di $h \to 0$. Questo porta alle regioni di stabilità assoluta, alla seconda barriera di Dahlquist e al motivo per cui i metodi BDF sono adatti ai problemi rigidi. Il volume N4, Equazioni differenziali, studia le soluzioni in sé. Codici di grandi dimensioni per equazioni differenziali ordinarie, e molti codici per equazioni alle derivate parziali mediante il metodo delle linee, usano metodi di Adams a ordine variabile per problemi non rigidi e metodi BDF per problemi rigidi.

## Altri libri

Hairer, Nørsett e Wanner [@hairer1993, Capitolo III] trattano i metodi a più passi in modo completo, con passi variabili, la forma di Nordsieck e la dimostrazione della barriera. Henrici [@henrici1962] è la fonte classica per l'analisi dell'errore. Iserles [@iserles2009] e Süli e Mayers [@suli2003] danno brevi introduzioni al livello di questo capitolo, e Butcher [@butcher2016] colloca i metodi a più passi accanto ai metodi di Runge-Kutta nella famiglia più ampia dei metodi lineari generali.
