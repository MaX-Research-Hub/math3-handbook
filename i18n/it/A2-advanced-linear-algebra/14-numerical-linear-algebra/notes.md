---
title: Note
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/notes.md
source_hash: "1386cd6c"
translator: agent
reviewed_by: ""
---

## Storia

L'algoritmo QR fu scoperto due volte intorno al 1960. J. Francis lo pubblicò in due articoli [@francis1961; @francis1962], il secondo con il doppio shift per matrici reali, e V. Kublanovskaya trovò la stessa iterazione a Leningrado [@kublanovskaya1962]. Nacque dall'algoritmo LR di H. Rutishauser, che usava fattori triangolari al posto di quelli ortogonali ed era meno stabile. C. Lanczos descrisse il suo metodo nel 1950 [@lanczos1950] e W. Arnoldi il suo nel 1951 [@arnoldi1951]. M. Hestenes ed E. Stiefel pubblicarono il metodo del gradiente coniugato nel 1952 [@hestenes1952]. Tutti e tre i metodi furono visti inizialmente come metodi diretti che terminano dopo $n$ passi, e l'arrotondamento sembrava rovinarli. Soltanto intorno al 1970 C. Paige dimostrò che il metodo di Lanczos funziona bene come iterazione, e J. Reid che il gradiente coniugato funziona per sistemi sparsi di grandi dimensioni.

J. Wilkinson creò l'analisi degli errori di arrotondamento. Il suo articolo del 1961 [@wilkinson1961] diede l'analisi dell'errore all'indietro per l'eliminazione e il ruolo del fattore di crescita, e i suoi libri [@wilkinson1963; @wilkinson1965] resero il metodo standard. I metodi randomizzati per l'approssimazione a basso rango arrivarono molto più tardi; la rassegna di N. Halko, P.-G. Martinsson e J. Tropp [@halko2011] raccolse la teoria e la pratica.

## Dove porta questo capitolo

I metodi di questo capitolo sono il cuore di librerie come LAPACK e ARPACK e dell'algebra lineare in ogni sistema per il calcolo scientifico. Nell'analisi numerica, il precondizionamento trasforma $Ax = b$ in un sistema con un numero di condizionamento più piccolo, così che l'@eq:nla-cg-bound dà una convergenza rapida. GMRES è l'analogo del gradiente coniugato, costruito sul metodo di Arnoldi, per matrici non simmetriche. L'analisi del metodo di Lanczos in virgola mobile, dove l'ortogonalità si perde e i valori di Ritz si ripetono, è un campo a sé. I riassunti casuali di matrici («sketch») sono ormai strumenti standard della scienza dei dati e dell'apprendimento automatico. La @sec:nla-next indica i volumi di questo manuale che proseguono il discorso.

## Altri libri

L. Trefethen e D. Bau [@trefethenbau1997] trattano tutto questo capitolo in quaranta brevi lezioni, e l'ordine di questo capitolo segue il loro. Il libro di G. Golub e C. Van Loan [@golubvanloan2013] è il riferimento standard per gli algoritmi. Quello di N. Higham [@higham2002] è il riferimento per gli errori di arrotondamento e la stabilità.
