---
title: Note
source: content/S18-exponentials-and-logarithms/09-exponential-equations/notes.md
source_hash: "34aa5c02"
translator: agent
reviewed_by: ""
---

## Storia

Le domande che portano alle equazioni esponenziali sono antiche. Una tavoletta d'argilla babilonese, risalente al periodo tra il 2000 e il 1700 a.C. e ora conservata al Louvre, chiede, a quanto pare, quanto tempo occorre a un prestito per raddoppiare con interesse composto. Il tasso non è indicato sulla tavoletta, ma gli storici adottano il 20% annuo, perché è quello che dà una risposta coerente [@lewin2019]. Nelle nostre parole, la domanda è $1.2^x = 2$. La risposta esatta è $\log_{1.2} 2 \approx 3.802$ anni. Gli scribi non avevano i logaritmi. La risposta sulla tavoletta è di 3 anni e 283 giorni, circa $3.787$ anni. Gli storici ritengono che lo scriba abbia trovato la risposta tra 3 e 4, poiché $1.2^3 = 1.728$ e $1.2^4 = 2.0736$, e l'abbia poi cercata sulla retta che passa per questi due punti [@lewin2019]. Questo metodo dà un buon risultato per una domanda che ha dovuto aspettare altri tre millenni per avere una risposta esatta.

La risposta esatta è arrivata con il logaritmo. Nepero pubblicò le sue tavole nel 1614 e Briggs le sue tavole dei logaritmi decimali nel 1624. Con queste tavole, la soluzione $x = \frac{\log 2}{\log 1.2}$ richiede di cercare due valori e di fare una divisione. Per più di tre secoli, astronomi, banchieri e ingegneri risolsero equazioni esponenziali in questo modo, finché la calcolatrice elettronica non sostituì le tavole.

## Dove porta questo capitolo

Il Capitolo 10 usa il @thm:xeq-solve per tempi di dimezzamento, tempi di raddoppio e le scale del decibel e del pH. Il Capitolo 11 adatta modelli esponenziali ai dati, con scale logaritmiche.

Equazioni come $2^x = x^2$ oppure $e^x = 3x$ combinano una potenza con un polinomio. Nessun logaritmo le risolve esattamente. Troviamo le loro soluzioni dimezzando un intervallo, come nel Capitolo 4, oppure con il metodo più rapido di Newton in N1, *Analisi*. S20, *Successioni e serie*, usa il @thm:xeq-solve per determinare quanti termini di una successione geometrica superano un valore dato.

## Altri libri

Axler [@axler2012] risolve equazioni esponenziali e logaritmiche con grande attenzione ai domini. Simmons [@simmons1981] offre una trattazione breve e chiara. Rusczyk e Crawford [@rusczyk2008] hanno molti problemi più difficili, con sostituzioni come $u = b^x$.
