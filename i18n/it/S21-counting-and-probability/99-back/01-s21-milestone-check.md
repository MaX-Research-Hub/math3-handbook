---
title: Verifica di tappa
source: content/S21-counting-and-probability/99-back/01-s21-milestone-check.md
source_hash: "8baf0370"
translator: agent
reviewed_by: ""
---

Questa verifica controlla gli obiettivi del libro: contare ordinamenti e scelte con permutazioni e combinazioni, sviluppare $(a + b)^n$ con il teorema binomiale e calcolare probabilità con la probabilità condizionata, il teorema di Bayes e la distribuzione binomiale. La verifica ha 15 domande, una o due per ogni capitolo. Usa carta e penna, e una calcolatrice per i numeri grandi. Dai ogni probabilità come frazione, e anche come numero decimale quando la frazione non è semplice. Di solito servono circa 75 minuti. Le risposte sono nella @sec:s21-answers e ogni risposta indica la parte del libro da rileggere.

## Contare

1. Una password ha 6 caratteri. Ogni carattere è una delle 26 lettere minuscole o una delle 10 cifre. Quante password ci sono? Quante non hanno nessuna cifra? Quante hanno almeno una cifra?
2. In quanti modi 8 corridori possono occupare il primo, il secondo e il terzo posto? In quanti modi 6 persone possono sedersi attorno a un tavolo rotondo, se conta solo l'ordine attorno al tavolo?
3. Quante stringhe diverse si possono formare con tutte e sei le lettere di BANANA?
4. Un comitato di 4 persone viene scelto tra 7 donne e 5 uomini. Quanti comitati ci sono? Quanti hanno esattamente 2 donne? Quanti hanno almeno un uomo?
5. Una mano è formata da 5 carte di un mazzo di 52. Quante mani hanno esattamente due assi? Trova la probabilità di una mano così.
6. In quanti modi si possono distribuire 10 caramelle identiche a 4 bambini? E in quanti modi, se ogni bambino riceve almeno una caramella?

## Triangolo di Tartaglia e teorema binomiale

7. Scrivi la riga 6 del triangolo di Tartaglia. Poi spiega con un conteggio di comitati perché $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ per $1 \le k \le n - 1$.
8. Un cammino su un reticolo va da $(0, 0)$ a $(5, 3)$ con passi di un'unità verso destra o verso l'alto. Quanti cammini ci sono? Quanti di essi passano per il punto $(2, 1)$?
9. Trova il coefficiente di $x^3$ in $(2x - 1)^7$. Poi usa il teorema binomiale per dimostrare che $\binom{n}{0} + \binom{n}{1} + \dots + \binom{n}{n} = 2^n$.

## Complementare e principio di inclusione-esclusione

10. Quanti numeri da 1 a 1000 sono divisibili per 3, per 5 o per 7?

## Probabilità

11. Si lanciano due dadi equilibrati. Trova la probabilità che la somma sia 8, sapendo che almeno un dado mostra un 6.
12. Gli eventi $A$ e $B$ sono indipendenti, $P(A) = 0.4$ e $P(B) = 0.5$. Trova $P(A \cap B)$ e $P(A \cup B)$. Due eventi incompatibili con probabilità 0.4 e 0.5 possono essere indipendenti? Spiega perché.
13. Una malattia colpisce l'1% degli abitanti di una città. Il test per questa malattia dà esito positivo nel 90% dei malati e nel 5% dei sani. Una persona della città risulta positiva al test. Trova la probabilità che sia malata.
14. Una moneta equilibrata viene lanciata 3 volte e $X$ è il numero di teste. Dai la distribuzione di $X$ e trova $E(X)$ e $\operatorname{Var}(X)$. Un dado equilibrato viene lanciato 60 volte. Trova il valore atteso del numero di sei.
15. Un test ha 10 domande, ciascuna con 4 opzioni e una sola risposta esatta. Uno studente dà ogni risposta a caso. Trova la probabilità di dare esattamente 3 risposte esatte e quella di darne almeno una. Trova il valore atteso del numero di risposte esatte.
