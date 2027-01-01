---
title: Note
source: content/C1-numerical-analysis/05-trigonometric-fft/notes.md
source_hash: "d398f5a6"
translator: agent
reviewed_by: ""
---

## Cenni storici

C. F. Gauss usò l'interpolazione trigonometrica nel 1805 per determinare le orbite degli asteroidi Pallade e Giunone a partire da osservazioni con passi angolari uguali. Nello stesso lavoro non pubblicato calcolò i coefficienti scomponendo una trasformata di lunghezza $N = N_1 N_2$ in trasformate più corte, che è l'idea della FFT. Il lavoro apparve solo nel 1866, nelle sue opere complete, in latino e con una notazione che nascondeva il metodo. Heideman, Johnson e Burrus [@heideman1984] ricostruirono questa storia, insieme ai metodi successivi di C. Runge nel 1903, di G. C. Danielson e C. Lanczos nel 1942 e di I. J. Good nel 1958, ciascuno dei quali riscoprì in parte l'idea.

J. W. Cooley e J. W. Tukey pubblicarono l'algoritmo per un $N$ composto qualsiasi nel 1965 [@cooley1965]. I calcolatori digitali dell'epoca lo resero subito utile e, nel giro di pochi anni, fu impiegato in spettroscopia, cristallografia, elaborazione di segnali e nella soluzione di equazioni alle derivate parziali. A. Schönhage e V. Strassen lo utilizzarono nel 1971 per moltiplicare interi di $n$ cifre con $O(n \log n \log \log n)$ operazioni sui bit [@schonhage1971], e D. Harvey e J. van der Hoeven raggiunsero $O(n \log n)$ nel 2021 [@harvey2021]. Le prime analisi d'errore della FFT apparvero negli anni Sessanta, e Higham [@higham2002] dà la stima della @sec:tgi-rounding con la relativa dimostrazione. La rapida convergenza della regola dei trapezi per funzioni periodiche era nota nel XIX secolo, e Trefethen e Weideman [@trefethen2014] ne descrivono la lunga storia.

## Dove porta

Il Capitolo 6 ritorna alla regola dei trapezi periodica attraverso la formula di Eulero-Maclaurin, ricava formule alle differenze finite di ogni ordine e costruisce la quadratura di Clenshaw-Curtis sui coefficienti di Chebyshev della @sec:tgi-chebyshev. Il Capitolo 8 incontra il laplaciano discreto, la cui matrice su una griglia periodica è circolante e viene diagonalizzata dalla FFT, come mostra il @thm:tgi-convolution. Il Capitolo 12 usa gli autovalori $ik$ della derivazione spettrale per spiegare perché queste discretizzazioni di equazioni alle derivate parziali siano rigide.

## Altri libri

Trefethen [@trefethen2019] calcola i coefficienti di Chebyshev con la FFT e spiega il legame tra interpolazione di Chebyshev e interpolazione trigonometrica in brevi capitoli con programmi; la @sec:tgi-chebyshev segue la sua esposizione. Higham [@higham2002] ha un capitolo sull'accuratezza della FFT, con la stima dell'@eq:tgi-fft-error ed esperimenti. Trefethen e Weideman [@trefethen2014] trattano la regola dei trapezi per funzioni periodiche e sulla retta reale, con molti esempi.
