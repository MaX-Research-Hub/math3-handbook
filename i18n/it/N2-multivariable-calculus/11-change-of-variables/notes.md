---
title: Note
source: content/N2-multivariable-calculus/11-change-of-variables/notes.md
source_hash: "ba958c0e"
translator: agent
reviewed_by: ""
---

## Storia

Eulero cambiò le variabili negli integrali doppi in un articolo del 1769 [@euler1769] e trovò il fattore per due variabili. Lagrange fece lo stesso per gli integrali tripli nel 1773, quando calcolò l'attrazione di un ellissoide in coordinate sferiche [@lagrange1773]. Ciascuno di loro trovò il fattore per il proprio caso a mano [@katz1982]. Carl Gustav Jacob Jacobi studiò il determinante delle derivate parziali di $n$ funzioni di $n$ variabili in un lungo articolo del 1841 [@jacobi1841]. Dimostrò le sue proprietà principali, tra cui la regola del prodotto per due applicazioni e il fatto che il determinante è 0 quando le funzioni dipendono l'una dall'altra. Scrisse inoltre la formula per il cambio di variabili in un integrale multiplo. James Joseph Sylvester diede al determinante il nome di jacobiano in un articolo del 1853 [@sylvester1853].

Una dimostrazione valida per tutte le applicazioni di classe $C^1$ con determinante non nullo arrivò molto più tardi. Le dimostrazioni abituali nella prima metà del XX secolo usavano l'induzione sulla dimensione e una fattorizzazione dell'applicazione in applicazioni semplici, ciascuna delle quali cambia una coordinata. Jacob Schwartz diede una breve dimostrazione diretta nel 1954 [@schwartz1954]. Confrontò l'immagine di un piccolo cubo con il parallelepipedo della derivata e usò l'applicazione inversa per la disuguaglianza inversa, come nella @sec:cov-theorem.

Laplace calcolò il valore $\int e^{-x^2} \, dx = \sqrt\pi$ in una memoria del 1774 sulla probabilità [@laplace1774] e Gauss usò lo stesso integrale nel 1809 per la sua legge degli errori [@gauss1809]. La dimostrazione con le coordinate polari nella @prop:gaussian-integral-polar è spesso attribuita a Poisson. Ludwig Schläfli scrisse una geometria di $n$ dimensioni dal 1850 al 1852, con i politopi regolari e con i volumi sulle sfere [@schlafli1901]. Pochi matematici del suo tempo presero sul serio la geometria in più di tre dimensioni e il lavoro fu pubblicato solo nel 1901, dopo la sua morte.

## Dove porta

I Capitoli da 12 a 15 integrano su curve e superfici, che sono immagini di intervalli e rettangoli tramite applicazioni. Lì il fattore è la lunghezza di un vettore tangente, o l'area del parallelogramma di due vettori tangenti, al posto del valore assoluto di un determinante. Il Capitolo 16 scrive il fattore $\det J_{\boldsymbol{\Phi}} \, du_1 \cdots du_n$ come pullback di una forma differenziale, senza il valore assoluto, e il segno diventa l'orientazione. Il volume N6, *Misura*, dimostra la formula del cambio di variabili per l'integrale di Lebesgue, dove $f$ deve essere soltanto integrabile. In probabilità, la densità di un vettore casuale $\boldsymbol{\Phi}(\mathbf{X})$ si ottiene dalla densità di $\mathbf{X}$ con la stessa formula, e la distribuzione normale in $n$ dimensioni è alla base della statistica multivariata.

## Altri libri

[@spivak1965, Capitolo 3] dimostra il teorema del cambio di variabili per induzione sulla dimensione mediante partizioni dell'unità, in poche pagine dense. [@munkres1991, Capitolo 4] lo dimostra fattorizzando il diffeomorfismo in applicazioni che cambiano una coordinata alla volta, con tutti i dettagli. [@lebl2023, Capitolo 10] tratta il teorema con gli insiemi di Jordan misurabili del Capitolo 10 e contiene molti esercizi. Mathlib enuncia il teorema per l'integrale di Lebesgue e per un'applicazione differenziabile e iniettiva su un insieme misurabile, come `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul`, e le coordinate polari come `integral_comp_polarCoord_symm` [@mathlib2026].
