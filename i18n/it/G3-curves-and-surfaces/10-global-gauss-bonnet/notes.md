---
title: Note
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/notes.md
source_hash: "798ab39e"
translator: agent
reviewed_by: ""
---

## Storia

Il risultato più antico del capitolo è il teorema di Cartesio: la somma dei difetti angolari di un poliedro convesso è otto angoli retti, $4\pi$ nelle nostre unità (@thm:ggb-descartes). Sta in un breve manoscritto sugli elementi dei solidi, scritto intorno al 1630. Il manoscritto è andato perso, e lo conosciamo da una copia che Leibniz fece a Parigi nel 1676, ritrovata e pubblicata nell'Ottocento. Il libro di Federico contiene il testo, una traduzione e un commento [@federico1982]. Cartesio dà anche la relazione tra il numero dei vertici, delle facce e degli angoli piani: letta con attenzione, dà $V - E + F = 2$. Però non diede un nome agli spigoli e non scrisse la formula in questa forma.

Eulero scrisse la formula $V - E + F = 2$ in una lettera a Goldbach nel 1750 e la pubblicò nei suoi *Elementa doctrinae solidorum* [@euler1758]. Gli spigoli sono un'idea sua: li chiama acies ed è il primo a contarli. Un secondo articolo dello stesso volume cerca di dimostrare la formula togliendo i vertici del poliedro uno alla volta, e questa dimostrazione ha delle lacune. Legendre diede la prima dimostrazione completa nei suoi *Éléments de géométrie* [@legendre1794]. Proietta il poliedro su una sfera da un punto interno e somma le aree dei poligoni sferici, come nel @thm:ggb-euler-polyhedra.

Gauss dimostrò nel 1827 che la somma degli angoli di un triangolo geodetico è $\pi$ più la sua curvatura integrale. Nella sua memoria del 1848 sulla teoria generale delle superfici, Bonnet introdusse la curvatura geodetica di una curva su una superficie. Estese il teorema a qualsiasi regione del tipo di un disco [@bonnet1848]. Questo è il teorema locale del capitolo precedente. Per la forma per una superficie compatta, il @thm:ggb-gauss-bonnet, serve la caratteristica di Eulero di una superficie, ed è arrivata più tardi nel secolo.

Möbius mostrò nel 1863 che ogni superficie chiusa orientabile nello spazio è legata a una sfera con manici da quella che chiamò relazione elementare [@mobius1863]. Le dimostrazioni della classificazione rigorose nel senso di oggi usano triangolazioni, e Radó dimostrò nel 1925 che ogni superficie ne ha una [@rado1925].

Poincaré, nella terza parte della sua memoria sulle curve definite da equazioni differenziali [@poincare1885], studiò gli zeri di un campo vettoriale su una superficie chiusa di genere $p$. Dimostrò che nodi, fuochi e selle soddisfano $N + F - C = 2 - 2p$ (@exr:ggb-poincare1885). Hopf estese il teorema a varietà di qualsiasi dimensione [@hopf1927]: la somma degli indici di un campo vettoriale è la caratteristica di Eulero (@exr:ggb-hopf1927). Per questo il @thm:ggb-poincare-hopf porta i due nomi.

## Dove porta

G5, *Topologia algebrica*, dimostra che la caratteristica di Eulero di una superficie compatta non dipende dalla struttura liscia, e la definisce per qualsiasi complesso di celle finito. Dimostra anche la classificazione delle superfici compatte che questo capitolo enuncia. G8, *Geometria riemanniana*, dimostra il teorema di Gauss-Bonnet per superfici compatte con qualsiasi metrica riemanniana, non solo per superfici in $\mathbb{R}^3$, e lo usa nei teoremi di confronto. G11, *Classi caratteristiche*, dimostra il teorema di Chern-Gauss-Bonnet. Su una varietà riemanniana compatta orientabile di dimensione pari, l'integrale di un polinomio nella curvatura è un multiplo della caratteristica di Eulero. D1, Capitolo 13, dimostra la formula di Eulero per i grafi piani, e D3, Capitolo 12, usa la caratteristica di Eulero di una superficie per definire il genere di un grafo. Nella grafica al computer il teorema discreto della @sec:ggb-discrete serve a verificare che una maglia sia chiusa e a trovarne il genere.

## Altri libri

[@docarmo2016, Sezione 4-5] contiene il teorema di Gauss-Bonnet locale e globale, regioni regolari, triangolazioni e la caratteristica di Eulero, e l'indice di un campo vettoriale con il teorema di Poincaré. Enuncia l'esistenza delle triangolazioni e la classificazione senza dimostrazione, come questo capitolo. [@pressley2010, Capitolo 13] contiene il teorema di Gauss-Bonnet per curve chiuse semplici e poligoni curvilinei, il numero di Eulero di una superficie compatta, l'olonomia e i punti singolari dei campi vettoriali. [@richeson2008] è una storia della formula di Eulero da Cartesio alla topologia moderna, con molte dimostrazioni. Mathlib contiene il teorema fondamentale dell'algebra come `Complex.exists_root`, che l'@exr:ggb-index-power dimostra con gli indici [@mathlib2026]. Non vi abbiamo trovato le triangolazioni delle superfici, la caratteristica di Eulero di una superficie, il teorema di Gauss-Bonnet o il teorema della palla pelosa.
