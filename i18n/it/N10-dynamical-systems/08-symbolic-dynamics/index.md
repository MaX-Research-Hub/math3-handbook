---
title: Dinamica simbolica
source: content/N10-dynamical-systems/08-symbolic-dynamics/index.md
source_hash: "e8580b90"
translator: agent
reviewed_by: ""
---

Prendi l'applicazione logistica $f(x) = 4.5\, x (1 - x)$. Il suo massimo è $1.125$, sopra il quadrato unitario, quindi i punti del centro di $[0, 1]$ lasciano l'intervallo dopo un passo e non tornano mai più. Quali punti restano in $[0, 1]$ per sempre? La @fig:symb-opening mostra i punti che restano per uno, due e tre passi. Formano $2$, $4$ e $8$ intervalli, e ogni intervallo di una riga si spezza in due nella riga sotto. Assegna a ogni intervallo una parola in $0$ e $1$. La lettera $k$-esima dice se il $k$-esimo punto dell'orbita appartiene all'intervallo di sinistra o a quello di destra della prima riga. I punti che restano per sempre formano un insieme di Cantor, e il nome di ciascuno è una successione infinita di $0$ e $1$.

::: figure fig:symb-opening {fig=n10-symb-opening panels=1 width=0.8}
L'applicazione logistica $f(x) = 4.5\, x (1 - x)$ e i punti le cui orbite restano in $[0, 1]$ per uno, due e tre passi. La prima riga ha gli intervalli $I_0 = [0, \frac13]$ e $I_1 = [\frac23, 1]$, la terza riga ha otto intervalli, ognuno indicato con i primi tre simboli del suo itinerario. L'ordine $000, 001, 011, 010, 110, 111, 101, 100$ non è l'ordine dei numeri binari, poiché $f$ inverte l'orientazione su $I_1$.
:::

Il nome di un punto trasforma l'applicazione in una regola sulle successioni: il nome di $f(x)$ è il nome di $x$ con la prima lettera cancellata. Questa regola, lo shift, è l'argomento di questo capitolo. I suoi punti periodici si possono contare e le sue orbite si possono scrivere esplicitamente. Descrive l'applicazione logistica sopra, l'applicazione di raddoppio e l'applicazione a tenda del Capitolo 1, e l'applicazione del gatto del Capitolo 4. Se permetti solo certe coppie di lettere, trovi un sottoshift di tipo finito, descritto da una matrice di $0$ e $1$ e dal suo grafo. I suoi punti periodici si contano con le tracce delle potenze della matrice. Il numero delle sue parole cresce come le potenze della radice di Perron (@thm:man-perron-frobenius), e la sua funzione zeta è l'inverso di un determinante.

## Obiettivi

Dopo questo capitolo potrai:

- lavorare con lo spazio metrico delle successioni, i suoi insiemi cilindro e il suo omeomorfismo con l'insieme di Cantor;
- dimostrare che lo shift è continuo, contare i suoi punti periodici e scrivere un'orbita densa;
- descrivere un sottoshift di tipo finito con una matrice e un grafo, e contare le sue parole e i suoi punti periodici con le potenze della matrice;
- determinare il tasso di crescita delle parole dalla radice di Perron, e leggere dalla matrice se lo shift è transitivo o mescolante;
- codificare l'applicazione logistica con $\mu > 4$ con gli itinerari, e dimostrare che la codifica è una coniugazione quando $\mu > 2 + \sqrt5$;
- costruire partizioni di Markov di applicazioni a tratti monotone e la semiconiugazione da un sottoshift;
- calcolare la funzione zeta di un sottoshift di tipo finito come $1/\det(I - tA)$.

## Prerequisiti

Dal Capitolo 1 ti servono i punti periodici e il loro conteggio (@def:orb-periodic-point, @lem:orb-prime-period, @eq:orb-divisor-sum), l'applicazione di raddoppio e l'applicazione a tenda (@eq:orb-doubling-binary, @prop:orb-doubling-periodic, @prop:orb-tent-logistic) e la coniugazione (@def:orb-conjugacy). Da N3 ti servono l'insieme di Cantor (@def:cpt-cantor-set, @prop:cpt-cantor-digits, @thm:cpt-cantor-set) e i prodotti numerabili di spazi compatti (@thm:cpt-countable-product). Da G1 ti serve il cubo di Cantor (@def:tych-cantor-cube, @thm:tych-cantor-cube), e da A2 il teorema di Perron e Frobenius (@def:man-irreducible, @def:man-primitive, @thm:man-perron-frobenius).
