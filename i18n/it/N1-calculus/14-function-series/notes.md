---
title: Note
source: content/N1-calculus/14-function-series/notes.md
source_hash: "83d0e26c"
translator: agent
reviewed_by: ""
---

## Storia

Nel suo *Cours d'analyse* del 1821 Augustin-Louis Cauchy affermò che la somma di una serie convergente di funzioni continue è continua [@bradley2009]. Niels Henrik Abel fece notare nel 1826 che una serie di seni nata dal lavoro di Fourier è un controesempio, poiché la sua somma presenta salti. Bradley e Sandifer discutono il teorema e l'obiezione nelle loro note alla traduzione [@bradley2009]. L'ipotesi mancante è la convergenza uniforme. Karl Weierstrass la studiò e ne fece uno strumento standard nelle sue lezioni a Berlino a partire dal 1856 [@oconnor1998w]; il criterio M porta il suo nome.

Ulisse Dini dimostrò il teorema della @prop:fs-dini nel suo libro del 1878 sui fondamenti della teoria delle funzioni di variabile reale [@oconnor2000u].

Weierstrass presentò la sua funzione continua priva di derivata all'Accademia di Berlino nel 1872. Paul du Bois-Reymond la pubblicò nel 1875 [@duboisreymond1875]. Weierstrass aveva bisogno che $b$ fosse un intero dispari e che $ab > 1 + 3\pi/2$; G. H. Hardy dimostrò nel 1916 che $0 < a < 1$ e $ab \ge 1$ sono condizioni sufficienti [@hardy1916]. Teiji Takagi pubblicò la funzione più semplice della @sec:fs-nowhere-differentiable nel 1903, e fu ritrovata più volte in seguito; Allaart e Kawamura ne esaminano la storia e le proprietà [@allaart2012].

Weierstrass dimostrò il teorema di approssimazione nel 1885, con una dimostrazione che usa integrali con la funzione $e^{-x^2}$. Sergej Bernstein diede la dimostrazione della @sec:fs-approximation nel 1912, con un argomento di probabilità: i lanci di monete della @def:bernstein-polynomial. Pinkus descrive queste dimostrazioni e molte altre [@pinkus2000]. Paul de Casteljau, alla Citroën, e Pierre Bézier, alla Renault, usarono la base di Bernstein per progettare le forme delle carrozzerie intorno al 1960; l'algoritmo di de Casteljau risale al 1959 [@farouki2012].

## Dove porta questo capitolo

Il Capitolo 15 applica il criterio M alle serie di potenze $\sum a_k x^k$: queste convergono uniformemente su ogni intervallo chiuso contenuto nell'intervallo di convergenza, quindi le loro somme sono continue. Per il @cor:fs-termwise si possono integrare e derivare termine a termine. Il Capitolo 16 definisce $\exp$, $\sin$ e $\cos$ come tali somme e ne ricava le derivate in questo modo. Nei volumi successivi la norma uniforme diventa la norma dello spazio delle funzioni continue su $[a, b]$, e la @prop:uniform-cauchy afferma che questo spazio è completo. Il teorema di approssimazione di Weierstrass si estende al teorema di Stone-Weierstrass, che sostituisce i polinomi con altre famiglie di funzioni, e le serie di Fourier sollevano le questioni di questo capitolo per le somme di seni e coseni. I polinomi di Bernstein e l'algoritmo di de Casteljau sono alla base delle curve di Bézier nei programmi di disegno e nella progettazione dei caratteri tipografici.

## Altri libri

Rudin [@rudin1976, Capitolo 7] tratta l'intero capitolo in forma compatta. Il suo Teorema 7.13 è il teorema di Dini. Il suo Teorema 7.18 fornisce una funzione priva di derivata in ogni punto, costruita con una funzione a dente di sega alle scale $4^{-n}$, e il suo Teorema 7.26 è il teorema di approssimazione, dimostrato con integrali con nuclei polinomiali. Abbott [@abbott2015, Capitolo 6] discute a fondo ogni perdita della @sec:fs-pointwise, e la sua Sezione 5.4 costruisce una funzione a dente di sega simile a quella di Takagi. Spivak [@spivak2008, Capitolo 24] tratta la convergenza uniforme in vista delle serie di potenze. Pinkus [@pinkus2000] è una storia scorrevole dell'approssimazione polinomiale, e Farouki [@farouki2012] segue la base di Bernstein dal 1912 alla grafica al computer.
