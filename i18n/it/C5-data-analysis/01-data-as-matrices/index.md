---
title: I dati come matrici
source: content/C5-data-analysis/01-data-as-matrices/index.md
source_hash: "844d4f65"
translator: agent
reviewed_by: ""
---

Le misurazioni di un uccello possono dirne la specie? La @fig:dmx-opening rappresenta 342 pinguini di tre specie in funzione della lunghezza del becco e della lunghezza della pinna. Appaiono tre gruppi e due numeri per uccello quasi li separano. Per usare tutte e quattro le misurazioni, e usarle bene, dobbiamo prima trasformare gli uccelli in una matrice e decidere come confrontarne le righe.

::: figure fig:dmx-opening {fig=c5-dmx-opening width=0.85}
I 342 pinguini di Palmer con tutte e quattro le misure corporee, nel piano becco-pinna. Gli Adelie (151, punti pieni) hanno il becco corto, i pinguini di Armatura (68, punti vuoti) hanno il becco lungo e le pinne corte, e i Gentoo (123, croci) hanno il becco lungo e le pinne lunghe.
:::

Questo capitolo prepara una tabella di dati per i metodi del libro. Una riga è un elemento e una colonna è una variabile. Riprendiamo la matrice dei dati, i dati centrati e la covarianza campionaria da A1, e incontriamo i nove insiemi di dati del volume. Le variabili categoriche diventano colonne di indicatrici, e con troppe indicatrici la matrice del disegno non ha rango pieno. La standardizzazione cambia le componenti principali, e la matrice di correlazione non lo vede. Vengono poi le distanze tra le righe: la distanza euclidea, quella di Manhattan e quella di Mahalanobis, e la matrice delle distanze al quadrato, che la matrice di Gram $X X^{\mathsf T}$ fornisce. Trattiamo quindi i valori mancanti, la strana geometria di molte dimensioni e tre modi di osservare una tabella. I programmi sono in `examples/C5/dataset` e `examples/C5/describe`.

## Obiettivi

Dopo questo capitolo potrai:

- caricare i nove insiemi di dati del volume e dire cosa significano una riga e una colonna di ciascuno;
- codificare le variabili categoriche con indicatrici e dimostrare quando una matrice del disegno con un'intercetta perde rango;
- standardizzare i dati, calcolare la matrice di correlazione campionaria e dire quando la standardizzazione cambia le componenti principali;
- calcolare le distanze euclidee, di Manhattan, del coseno e di Mahalanobis, sbiancare i dati e ottenere tutte le distanze al quadrato dalla matrice di Gram;
- indicare i meccanismi dei dati mancanti e calcolare l'effetto dell'imputazione con la media sulla varianza;
- dimostrare che le distanze si concentrano in alta dimensione e leggere una matrice di grafici a dispersione, un grafico a coordinate parallele e una mappa di calore delle correlazioni.

## Prerequisiti

Da A1 Capitolo 14: la [[data-matrix|matrice dei dati]], i [[centred-data|dati centrati]] e la [[sample-covariance|covarianza campionaria]] (@def:centred-data, @def:sample-covariance). Sempre da lì: il teorema che $S$ è semidefinita positiva (@thm:covariance-psd) e le componenti principali (@thm:pca-variance). Da P1: la [[correlation|correlazione]] e la disuguaglianza di Chebyshev (@thm:chebyshev-inequality). Da P2 Capitolo 1: la [[median-absolute-deviation|deviazione mediana assoluta]] (@def:desc-mad) e la correlazione campionaria $r$. Da P2 Capitolo 2: la [[covariance-matrix|matrice di covarianza]] di un vettore aleatorio (@sec:sdist-mvn). Da P2 Capitolo 10: la [[design-matrix|matrice del disegno]] (@def:ols-design-matrix) e la trappola di un'indicatrice di troppo (@pit:ols-dummy-trap).
