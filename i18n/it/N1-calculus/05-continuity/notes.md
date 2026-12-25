---
title: Note
source: content/N1-calculus/05-continuity/notes.md
source_hash: "9d239761"
translator: agent
reviewed_by: ""
---

## Storia

Augustin-Louis Cauchy definì una funzione continua nel suo Cours d'analyse del 1821: un incremento infinitesimo della variabile dà sempre un incremento infinitesimo della funzione [@bradley2009]. Bernard Bolzano aveva dato quasi la stessa definizione quattro anni prima, nel suo articolo del 1817 sul teorema dei valori intermedi. Non usò quantità infinitesime: la differenza $f(x + \omega) - f(x)$ può essere resa minore di qualsiasi quantità data prendendo $\omega$ sufficientemente piccolo [@russ1980]. L'articolo faceva parte del suo sforzo di liberare l'analisi dalla geometria e dagli infinitesimi [@oconnor2005b], ma per lungo tempo fu letto da poche persone.

La forma con $\varepsilon$ e $\delta$ che questo capitolo usa divenne standard attraverso le lezioni di Karl Weierstrass a Berlino. Il suo corso Introduzione all'analisi del 1859-1860 fu il suo primo trattamento dei fondamenti, e il suo modello di rigore segnò l'analisi successiva [@oconnor1998w].

La funzione che vale 1 nei razionali e 0 negli irrazionali porta il nome di Lejeune Dirichlet. Dirichlet la presentò nel suo lavoro sulle serie di Fourier, come esempio di funzione priva di integrale. Nel 1837 propose anche la definizione moderna di funzione, come regola che assegna un valore unico $y$ a ogni $x$ [@oconnor2000l]. Il suo esempio mostra quanto una funzione in questo senso possa essere lontana da una formula.

La funzione $T$ della @sec:cont-gallery porta il nome di Carl Johannes Thomae (1840-1921) [@oconnor2006t], che la descrisse nel 1875. Vito Volterra, da studente a Pisa, pubblicò nel 1881 un articolo sulle funzioni discontinue in modo puntuale [@oconnor2013v]. Contiene il risultato dell'@exr:cont-thomae-volterra: nessuna funzione è continua esattamente nei razionali. Un trattamento in termini moderni si trova in [@abbott2015, Sezione 4.6].

## Dove porta questo capitolo

Il Capitolo 6 dimostra le conseguenze della continuità su un intervallo chiuso: il teorema dei valori intermedi, il teorema di Weierstrass e la continuità uniforme. Il Capitolo 7 definisce la derivata come il limite del rapporto incrementale $(f(x) - f(a))/(x - a)$ per $x \to a$, un limite esattamente del tipo della @def:function-limit, in un punto dove il rapporto non è definito. Lì ritorna l'@ex:cont-x-sin: $x \sin(1/x)$ non ha derivata in 0, mentre $x^2 \sin(1/x)$ ce l'ha. Il Capitolo 10 mostra che la funzione di Thomae ha un integrale di Riemann e la funzione di Dirichlet no. Il Capitolo 14 si chiede quando un limite di funzioni continue è una funzione continua, e il Capitolo 16 dimostra che $\exp$, $\ln$, $\sin$ e $\cos$ sono continue.

## Altri libri

Abbott [@abbott2015, Capitolo 4] tratta i limiti di funzioni e la continuità con lo stesso criterio sequenziale, e conclude il capitolo con un progetto sugli insiemi di discontinuità delle funzioni. Rudin [@rudin1976, Capitolo 4] lavora in spazi metrici fin dall'inizio, quindi le definizioni di questo capitolo vi appaiono in una forma più generale; è un buon passo successivo dopo questo libro.
