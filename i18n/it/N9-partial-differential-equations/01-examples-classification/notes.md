---
title: Note
source: content/N9-partial-differential-equations/01-examples-classification/notes.md
source_hash: "c3c2e83e"
translator: agent
reviewed_by: ""
---

## Storia

Le equazioni alle derivate parziali entrarono nella matematica con la corda vibrante. D'Alembert trovò l'equazione delle onde e la sua soluzione come somma di due onde viaggianti in una memoria dell'Accademia di Berlino del 1747 [@dalembert1747]. Fourier ricavò l'equazione del calore dal bilancio di calore e dalla sua legge del flusso, e la risolse con serie trigonometriche, nel libro del 1822 [@fourier1822].

Cauchy dimostrò nel 1842 con le serie maggioranti che alcuni problemi analitici hanno soluzioni analitiche [@cauchy1842]. Kovalevskaya, allieva di Weierstrass, trovò indipendentemente il teorema generale. Lo pubblicò nel 1875 come parte del suo lavoro di dottorato [@kovalevskaya1875]. L'articolo mostra con l'equazione del calore che la serie formale può divergere, come nella @prop:pcl-heat-diverges. Per questo la superficie non può essere caratteristica. Il libro di Cooke segue i suoi articoli [@cooke1984].

Hadamard si chiese nel 1902 quali problemi della fisica abbiano una e una sola soluzione [@hadamard1902]. Le sue lezioni a Yale contengono l'esempio della @prop:pcl-hadamard e la teoria delle caratteristiche per equazioni di ordine $2$ [@hadamard1923]. L'equazione di Lewy del 1957 sorprese gli esperti, che si aspettavano che le equazioni lineari regolari avessero soluzioni locali [@lewy1957].

## Dove porta

Il Capitolo 2 risolve equazioni di ordine $1$ con le loro curve caratteristiche. I Capitoli 3 e 4 trattano l'equazione di Laplace, il Capitolo 5 l'equazione del calore e il Capitolo 6 l'equazione delle onde, e ognuno dimostra che i suoi problemi sono ben posti. Il Capitolo 11 torna al simbolo: la trasformata di Fourier trasforma un operatore differenziale a coefficienti costanti nella moltiplicazione per un polinomio.

## Altri libri

[@strauss2008, Capitolo 1] ricava le equazioni modello dalla fisica e introduce i problemi ben posti e i tipi. [@evans2010, Capitolo 1] è un breve elenco di equazioni importanti, e la Sezione 4.6 dello stesso libro dimostra il teorema non lineare di Cauchy-Kovalevskaya con le serie maggioranti. [@john1982, Capitoli 1-3] tratta le caratteristiche, le forme canoniche e il teorema di Holmgren. [@isakov2017] è una monografia di ricerca su problemi che non sono ben posti.

Mathlib non ha una definizione del tipo di un'equazione. Ha il laplaciano come `InnerProductSpace.laplacian`. Le stime di Cauchy sono `Complex.norm_iteratedDeriv_le_of_forall_mem_sphere_norm_le` [@mathlib2026]. Il teorema di Cauchy-Kovalevskaya non è in Mathlib.
