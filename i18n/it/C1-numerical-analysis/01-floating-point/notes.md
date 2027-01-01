---
title: Note
source: content/C1-numerical-analysis/01-floating-point/notes.md
source_hash: "9da54316"
translator: agent
reviewed_by: ""
---

## Cenni storici

Il calcolatore a relè Z3 di K. Zuse, del 1941, usava già la virgola mobile binaria. Negli anni sessanta e settanta ogni costruttore di calcolatori aveva il proprio formato e le proprie regole di arrotondamento. W. Kahan guidò il lavoro che nel 1985 divenne lo standard IEEE 754, rivisto nel 2008 e nel 2019 [@ieee2019], e per questo ricevette il Premio Turing nel 1989. La sua nota sulla somma compensata [@kahan1965] è ancora più antica.

J. Wilkinson creò l'analisi degli errori di arrotondamento negli anni cinquanta presso il National Physical Laboratory in Inghilterra. Il suo articolo [@wilkinson1959] descriveva il polinomio della @sec:flp-conditioning, che incontrò per caso, e il suo libro [@wilkinson1963] fece dell'analisi degli errori all'indietro il metodo standard. P. Sterbenz dimostrò il suo lemma nel 1974, e la rassegna di D. Goldberg [@goldberg1991] portò questi risultati ai programmatori. W. Horner pubblicò il suo metodo nel 1819, ma matematici cinesi del XIII secolo e I. Newton lo conoscevano già prima.

## Dove porta

Il modello standard avvia ogni analisi degli errori di questo volume. Il Capitolo 2 usa il limite d'errore in esecuzione del metodo di Horner per arrestare il metodo di Newton. Il Capitolo 7 dimostra la stabilità all'indietro dell'eliminazione di Gauss a partire dall'@eq:flp-model, e il Capitolo 11 trasforma la ricorrenza instabile della @sec:flp-stability in una teoria della stabilità per i metodi a più passi. C3 continua l'analisi per l'algebra lineare numerica.

Le trasformazioni prive di errore, come nel @lem:flp-two-sum, danno un metodo di Horner compensato e prodotti scalari accurati come se la precisione fosse doppia [@muller2018]. La precisione mista usa formati a 16 bit, come bfloat16 con $u = 2^{-8}$, per la maggior parte del calcolo e la doppia precisione dove l'analisi dice che serve.

## Altri libri

N. Higham [@higham2002], Capitoli 1-5, è il riferimento per questo capitolo, con dimostrazioni complete e cenni storici. M. Overton [@overton2001] è una breve introduzione all'IEEE 754. J.-M. Muller e i suoi coautori [@muller2018] hanno scritto il manuale dell'aritmetica in virgola mobile. L. Trefethen e D. Bau [@trefethenbau1997, Lezioni 13-15] trattano la virgola mobile e la stabilità nel linguaggio dell'algebra lineare.
