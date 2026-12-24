---
title: Note
source: content/S21-counting-and-probability/11-numbers-from-chance/notes.md
source_hash: "aada20bf"
translator: agent
reviewed_by: ""
---

## Storia

Christiaan Huygens scrisse il primo libro stampato sulla probabilità nel 1657 [@huygens1657]. Calcolò il valore di un gioco come il prezzo equo per giocare, e il testo latino chiama questo valore *expectatio*. È il valore atteso della @sec:rvr-expected, secoli prima delle parole «variabile aleatoria».

Le parole arrivarono tardi. Jeff Miller trova «random variables» in inglese in un articolo del 1914 su *Biometrika*. Francesco Paolo Cantelli scrisse «variabile casuale» nel 1916, e Andrej Kolmogorov usò un termine tedesco nel suo libro del 1933 [@miller2026r]. Quel libro definì una variabile aleatoria come una funzione su uno spazio campionario, come nella @def:rvr-variable [@kolmogorov1933]. Il termine inglese ha un posto più evidente in un libro di Harald Cramér del 1937. Alcuni autori preferivano *chance variable*. Joseph Doob ricordava che lui e William Feller dovevano usare lo stesso nome nei loro libri, così lanciarono una moneta per deciderlo, e vinse Feller [@miller2026r].

Karl Pearson diede alla deviazione standard il suo nome in una conferenza del 1893 e a stampa nel 1894: «Allora σ sarà detta la sua deviazione standard» [@pearson1894; @miller2026s]. Ronald Fisher diede il nome alla varianza in un articolo del 1918: «Useremo il termine varianza per questa quantità» [@fisher1918, p. 399; @miller2026v].

## Dove porta questo capitolo

Il Capitolo 12 applica questo capitolo al numero di successi in $n$ prove indipendenti. Le variabili indicatrici e la linearità danno in poche righe la sua media $np$ e la sua varianza $np(1 - p)$. S22, *Statistica*, usa la media e la deviazione standard di un campione, e chiede quanto possa essere lontana una media campionaria dalla media vera. Il volume P1, *Probabilità*, definisce variabili aleatorie su spazi campionari che possono essere infiniti, dove le somme diventano serie e integrali. Lì, la stima dell'@exr:rvr-chebyshev dimostra una legge dei grandi numeri.

## Altri libri

Grinstead e Snell [@grinstead1997, Capitolo 6] trattano il valore atteso e la varianza di variabili aleatorie discrete, con simulazioni; il libro è gratuito. Blitzstein e Hwang [@blitzstein2019] usano le variabili indicatrici e la linearità in molti esempi. Feller [@feller1968, capitolo IX] è il testo classico sulle variabili aleatorie e il valore atteso. Mosteller [@mosteller1965] contiene problemi brevi in cui i valori attesi danno risposte rapide.
