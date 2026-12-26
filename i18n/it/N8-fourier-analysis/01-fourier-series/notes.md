---
title: Note
source: content/N8-fourier-analysis/01-fourier-series/notes.md
source_hash: "0e639ad2"
translator: agent
reviewed_by: ""
---

## Storia

L'`Introductio` di Leonhard Euler del 1748 trattò il seno e il coseno come funzioni di una variabile reale e li scrisse con l'esponenziale, come $e^{i v} = \cos v + i \sin v$ [@euler1748, Capitolo 8].

Nel 1807 Joseph Fourier affermò in una memoria all'Accademia di Parigi che una funzione arbitraria su un intervallo è una somma di seni e coseni. Il suo libro del 1822 risolve l'equazione del calore in un anello, in una sfera e in un cubo con queste serie, e determina i coefficienti per integrali [@fourier1822]. Fourier non diede una dimostrazione generale della convergenza delle serie. L'@exr:fser-heat-ring segue la sua prima serie.

Peter Gustav Lejeune Dirichlet diede la prima dimostrazione corretta di convergenza nel 1829 [@dirichlet1829]. Le sue funzioni sono monotone a tratti con un numero finito di salti e, in un salto, la serie converge alla media dei due limiti laterali. Il Capitolo 2 dimostra il suo teorema con il nucleo che oggi porta il suo nome.

Bernhard Riemann scrisse la sua `Habilitationsschrift` sulle serie trigonometriche nel 1854 e Richard Dedekind la pubblicò nel 1867, dopo la morte di Riemann [@riemann1867]. Per studiare le funzioni che una serie di questo tipo può rappresentare, Riemann definì il suo integrale con somme sulle partizioni. Dimostrò anche che i coefficienti di una funzione integrabile tendono a $0$, con il ragionamento dell'@exr:fser-riemann-lemma.

Georg Cantor dimostrò nel 1872 che una serie trigonometrica che converge a $0$ in ogni punto fuori da un insieme di un certo tipo ha tutti i coefficienti nulli [@cantor1872]. Per descrivere gli insiemi eccezionali definì i punti di accumulazione di un insieme e l'insieme derivato. Il teorema di Cantor riguarda le serie trigonometriche arbitrarie, non solo le serie di Fourier, quindi è un enunciato diverso da quello del @thm:fser-uniqueness.

Le lezioni di Henri Lebesgue del 1906 ricostruirono la teoria con il suo integrale [@lebesgue1906]. Dimostrano che i coefficienti di ogni funzione integrabile tendono a $0$, nella forma del @thm:fser-riemann-lebesgue, e trattano le funzioni a variazione limitata.

## Dove porta

Il Capitolo 2 scrive il nucleo di Dirichlet della @sec:fser-convolution in forma chiusa e si chiede quando $S_N f(\theta)$ converge a $f(\theta)$. Dimostra i criteri di Dini e di Dirichlet e Jordan, somma le serie con le medie di Fejér e di Abel e misura di quanto le somme dell'onda quadra superano il valore vicino al salto. Il Capitolo 3 dimostra di nuovo l'identità di Parseval nel linguaggio di questo capitolo, definisce gli spazi di Sobolev della circonferenza con il decadimento dei coefficienti e somma $\zeta(2k)$. Il Capitolo 4 risolve l'equazione del calore sulla circonferenza, il problema dell'@exr:fser-heat-ring, e dimostra il teorema di equidistribuzione di Weyl.

Su $\mathbb{R}^n$ il coefficiente diventa la trasformata di Fourier del Capitolo 5. Il lemma di Riemann-Lebesgue, la regola del prodotto per la convoluzione e il decadimento delle funzioni regolari valgono anche lì, e le loro dimostrazioni seguono quelle di questo capitolo.

## Altri libri

[@steinshakarchi2003a, Capitoli 2 e 3] trattano le serie di Fourier sulla circonferenza, la convoluzione, i nuclei positivi e l'unicità. [@katznelson2004, Capitolo I] lavora in $L^1(\mathbb{T})$ fin dall'inizio, studia il decadimento dei coefficienti e dimostra che ogni successione convessa pari che tende a $0$ è la successione dei coefficienti di una funzione integrabile. Confronta l'@ex:fser-slow-decay, dove i coefficienti decrescono lentamente quanto si vuole. [@folland1999, Capitolo 8] tratta la convoluzione e le serie di Fourier sul toro in qualsiasi dimensione.

In Mathlib [@mathlib2026], la circonferenza di lunghezza $T$ è `AddCircle T` con la misura `AddCircle.haarAddCircle` di massa $1$, l'onda $e_n$ è `fourier n` e il coefficiente è `fourierCoeff`. Per una funzione su un intervallo, `fourierCoeffOn_eq_integral` dà l'integrale della @def:fser-fourier-coefficient. La @prop:fser-derivative è `fourierCoeffOn_of_hasDerivAt`, il @thm:fser-absolute-convergence è `hasSum_fourier_series_of_summable` e `span_fourier_closure_eq_top` dà la densità alla base del @thm:fser-uniqueness. Mathlib ha il lemma di Riemann-Lebesgue su $\mathbb{R}$ (`Real.zero_at_infty_fourier`) e su $\mathbb{R}^n$ (`Real.zero_at_infty_vector_fourierIntegral`), ma non il lemma sulla circonferenza né la regola del prodotto per i coefficienti di una convoluzione.
