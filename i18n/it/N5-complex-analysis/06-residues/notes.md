---
title: Note
source: content/N5-complex-analysis/06-residues/notes.md
source_hash: "51a83c7f"
translator: agent
reviewed_by: ""
---

## Storia

Leonhard Eulero trovò la somma $\sum \frac{1}{n^2} = \frac{\pi^2}{6}$ in un articolo pubblicato nel 1740 [@euler1740b]. Confrontò le radici di $\sin x$ con le radici di un polinomio e moltiplicò i fattori $1 - \frac{x^2}{n^2 \pi^2}$ senza dimostrare che il prodotto converge. La @prop:res-basel dà lo stesso valore dai residui di $\frac{\pi \cot \pi z}{z^2}$, e il Capitolo 11 dimostra la formula del prodotto per il seno.

Augustin-Louis Cauchy introdusse la parola residuo e il calcolo dei residui nel primo volume dei suoi *Exercices de mathématiques* del 1826 [@cauchy1826]. Lo usò per calcolare integrali reali e somme di serie, e per decomporre funzioni razionali in fratti semplici. Il suo residuo era il coefficiente di $\frac{1}{\varepsilon}$ nello sviluppo di $f(a + \varepsilon)$, che è la @def:res-residue.

Camille Jordan dimostrò la stima del @thm:res-jordan-lemma nella seconda edizione del suo *Cours d'analyse* [@jordan1894], e da allora il lemma porta il suo nome. Il libro di Dragoslav Mitrinović e Jovan Kečkić [@mitrinovic1984] raccoglie i metodi di questo capitolo e di molti altri, con la storia di ciascuno e un'ampio elenco di integrali e somme calcolati con i residui.

## Dove porta

Il Capitolo 7 applica il teorema dei residui alla derivata logaritmica $\frac{f'}{f}$ e ottiene il principio dell'argomento e il teorema di Rouché. Il Capitolo 11 scrive $\pi \cot \pi z$ come somma di fratti semplici. Il Capitolo 12 usa l'integrale della @prop:res-keyhole per la formula di riflessione della funzione gamma, e le somme della @sec:res-sums per valori della funzione zeta. Gli integrali di Fourier della @sec:res-fourier tornano in N8, dove la trasformata di Fourier viene studiata in generale. In P1 l'integrale dell'@ex:res-cauchy-fourier è la funzione caratteristica della distribuzione di Cauchy.

## Altri libri

[@ahlfors1979, Capitolo 4] dimostra il teorema dei residui per cicli e calcola le stesse classi di integrali, con la curva a buco di serratura per potenze e logaritmi. [@steinshakarchi2003, Capitolo 3] dimostra il teorema con curve semplici, calcola $\frac{\pi}{\sin \pi a}$ con un rettangolo e ne deduce la formula di riflessione della funzione gamma. [@needham2023] spiega i residui con immagini del campo vettoriale di $\bar f$. In Mathlib, la @prop:cint-circle-powers per $n = -1$ è `circleIntegral.integral_sub_inv_of_mem_ball`, l'integrale gaussiano e la sua trasformata di Fourier sono `integral_gaussian` e `fourierIntegral_gaussian`, la somma di Basilea è `hasSum_zeta_two` e `riemannZeta_two`, e i fratti semplici di $\pi \cot \pi z$ sono `cot_series_rep` [@mathlib2026]. Il teorema dei residui in sé non si trova in Mathlib nella forma del @thm:res-residue-theorem.
