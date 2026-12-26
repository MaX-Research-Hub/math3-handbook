---
title: Note
source: content/A5-galois-theory/03-ruler-compass/notes.md
source_hash: "aff16fa9"
translator: agent
reviewed_by: ""
---

## Storia

I tre problemi sono greci. Heath [@heath1921v1, Capitolo VII] raccoglie le soluzioni antiche, che usano tutte qualcosa in più di riga e compasso. Meneamo raddoppiò il cubo con le sezioni coniche e Archimede trisecò l'angolo con una riga con due tacche, la *neusis* della @fig:rcc-neusis. Dinostrato quadrò il cerchio con la quadratrice di Ippia, una curva tracciata da una retta mobile. I Greci sembrano aver creduto che riga e compasso non potessero fare queste cose, ma non avevano modo di dimostrarlo.

La dimostrazione arrivò dall'algebra. Gauss [@gauss1801] mostrò nel 1796, all'età di 18 anni, che il poligono regolare di 17 lati è costruibile. La sua ultima sezione delle *Disquisitiones Arithmeticae* risolve $x^n - 1 = 0$ mediante una catena di equazioni di basso grado, i periodi dell'@exr:rcc-gauss. Enunciò la condizione del @thm:rcc-polygon-necessary e affermò che è anche necessaria. Wantzel [@wantzel1837] diede la prima dimostrazione nel 1837. Mostrò che un numero costruibile soddisfa un'equazione irriducibile di grado potenza di 2. Così risolse in poche pagine i problemi del cubo, dell'angolo e dei poligoni.

Il cerchio richiese più tempo, perché l'algebra da sola non basta. Lindemann [@lindemann1882] dimostrò nel 1882 che $\pi$ è trascendente, basandosi sulla dimostrazione di Hermite per $e$. Di conseguenza, $\sqrt\pi$ non è algebrico e quindi non è costruibile.

## Dove porta questo capitolo

Il Capitolo 6 dimostra il criterio completo della @sec:rcc-converse: un numero algebrico è costruibile esattamente quando il campo di spezzamento del suo polinomio minimo ha grado potenza di 2. La dimostrazione usa il teorema fondamentale e il fatto che un gruppo di ordine $2^n$ ammette una catena di sottogruppi di indice 2. Il Capitolo 7 mostra che il gruppo di Galois di $\mathbb{Q}(\zeta_n)$ ha ordine $\varphi(n)$, il che completa il teorema sui poligoni. Il Capitolo 8 sostituisce le radici quadrate con radici di ordine qualsiasi, per studiare la risoluzione per radicali, e il Capitolo 10 calcola il gruppo di Galois di $x^4 - x - 1$.

Il pacchetto `construct` torna nel Capitolo 7 per i poligoni. Mathlib [@mathlib2026] non ha la nozione di numero costruibile. Ha la funzione di Eulero come `Nat.totient` e i numeri $2^{2^n} + 1$ come `Nat.fermatNumber`. La formula di triplicazione è `Real.cos_three_mul`, e un polinomio di terzo grado senza radice è irriducibile per `Polynomial.irreducible_of_degree_le_three_of_not_isRoot`. La trascendenza è `Transcendental`.

## Altri libri

[@dummitfoote2004, Sezione 13.3] dimostra l'impossibilità di raddoppiare il cubo e di trisecare l'angolo con lo stesso conteggio dei gradi, e rimanda i poligoni al capitolo sui campi ciclotomici.
