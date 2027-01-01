---
title: Metodi kernel
source: content/C5-data-analysis/11-kernel-methods/index.md
source_hash: "3c3ac971"
translator: agent
reviewed_by: ""
---

La @fig:krn-opening mostra due anelli simulati, gli stessi del Capitolo 7: 150 punti su una circonferenza di raggio 1 e 150 su una circonferenza di raggio 3. Questa volta ogni punto ha un'etichetta, interno o esterno. Nessuna retta nel piano separa le due etichette. Aggiungi la distanza al quadrato dall'origine come terza coordinata e un piano li separa.

::: figure fig:krn-opening {fig=c5-krn-opening width=0.95}
Gli anelli simulati con le loro etichette (seme 20261223). (a) Nel piano, l'anello interno con punti pieni e l'anello esterno con punti vuoti. Nessuna retta li separa, ma la circonferenza tratteggiata di raggio 2 sì. (b) L'applicazione $(x_1, x_2) \mapsto (x_1, x_2, x_1^2 + x_2^2)$ solleva i punti su un paraboloide, disegnato con l'altezza scalata di 1/3. L'anello interno si trova sotto l'altezza 1.75 e l'anello esterno sopra l'altezza 7.31, quindi il piano all'altezza 4 li separa. Il piano interseca il paraboloide nella circonferenza di raggio 2.
:::

Un metodo lineare in nuove coordinate è un metodo non lineare nelle vecchie. Se il metodo usa i dati solo attraverso prodotti scalari, possiamo sostituire ogni prodotto scalare con un kernel $k(x, y)$ e non costruire mai le nuove coordinate, che possono essere infinite.

La teoria fornisce i kernel definiti positivi, gli spazi di Hilbert a nucleo riproducente in cui vivono le funzioni da adattare, e il teorema del rappresentante, che riduce un adattamento a $n$ numeri. Con essi adattiamo la percorrenza alla potenza del motore, classifichiamo gli anelli e i tumori del Capitolo 5, e troviamo gli anelli con componenti principali kernel senza le loro etichette. L'ultima sezione sostituisce il kernel esatto con caratteristiche casuali, adatte anche a dati molto numerosi.

I programmi sono in `examples/C5/kernel/`.

## Obiettivi

Dopo questo capitolo potrai:

- decidere se una funzione è un kernel definito positivo, e dimostrare che il kernel gaussiano lo è;
- costruire lo spazio di Hilbert a nucleo riproducente di un kernel e maggiorare una funzione con la sua norma;
- dimostrare il teorema del rappresentante e risolvere la regressione ridge kernel in forma chiusa;
- ricavare da C4 la macchina a vettori di supporto con kernel e il suo duale, e risolvere il duale con ottimizzazione sequenziale minima;
- calcolare le componenti principali kernel dalla matrice di Gram centrata;
- approssimare il kernel gaussiano con caratteristiche casuali di Fourier e stimare l'errore con la disuguaglianza di Hoeffding.

## Prerequisiti

Da A1 ti servono uno [[inner-product-space|spazio con prodotto scalare]] (@def:inner-product-space), la disuguaglianza di Cauchy-Schwarz (@thm:orth-cauchy-schwarz), il teorema di Pitagora (@prop:orth-pythagoras), le [[orthogonal-projection|proiezioni ortogonali]] (@def:orthogonal-projection, @prop:orth-projection-formula, @thm:best-approximation), le matrici [[positive-semidefinite|semidefinite positive]] (@def:positive-semidefinite) e il teorema spettrale (@thm:spectral-real). Da N3 ti serve il [[completion|completamento]] di uno spazio metrico (@def:cmpl-completion, @thm:cmpl-completion-exists). Da C4 ti servono la [[support-vector-machine|macchina a vettori di supporto]] con il suo margine morbido e il suo duale (@eq:ldual-soft-margin, @prop:ldual-svm-dual), la [[strong-duality|dualità forte]] (@thm:ldual-strong-duality), il teorema KKT per problemi convessi (@thm:kkt-convex-slater) e il metodo a coppie @alg:ldual-svm-coordinate. Da P1 ti serve la disuguaglianza di Hoeffding (@thm:hoeffding). Da questo volume ti servono la matrice di Gram del Capitolo 1 (@def:dmx-gram), le spline di regressione del Capitolo 2 (@def:linm-regression-spline) e le componenti principali del Capitolo 3 (@alg:eym-pca, @prop:eym-gram-trick).
