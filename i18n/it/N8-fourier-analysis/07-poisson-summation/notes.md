---
title: Note
source: content/N8-fourier-analysis/07-poisson-summation/notes.md
source_hash: "943a701e"
translator: agent
reviewed_by: ""
---

## Cenni storici

La memoria di Poisson del 1823 contiene la formula per la gaussiana, che è la legge della funzione theta. La trovò mentre stimava il resto nella formula di sommazione di Eulero e Maclaurin [@poisson1823; @kosmann2022, Sezione 2.5]. Il libro di Jacobi del 1829 esprime le funzioni ellittiche con funzioni theta [@jacobi1829], e le sue lezioni successive partono dalla serie theta. Riemann prese la legge da Jacobi per la sua seconda dimostrazione dell'equazione funzionale [@riemann1859], e [@edwards1974] espone entrambe le dimostrazioni.

Gauss congetturò il segno della sua somma nel 1801 e lo dimostrò nel 1805. La dimostrazione, pubblicata nel 1811, è algebrica e usa polinomi oggi detti coefficienti $q$-binomiali [@gauss1811].

E. T. Whittaker studiò nel 1915 la serie @eq:psum-sampling, che chiamò funzione cardinale [@whittaker1915]. Kotelnikov dimostrò teoremi di campionamento per le comunicazioni in un articolo per un congresso sovietico del 1933 [@kotelnikov1933]. L'articolo di Shannon del 1949 rese il teorema ampiamente noto. Shannon scrisse che il risultato era già noto a chi si occupava di comunicazioni, e diede all'intervallo $\frac{1}{2F}$ il nome di Nyquist [@shannon1949b].

## Dove porta

Il Capitolo 8 legge l'@eq:psum-poisson-zero come l'affermazione che il pettine di Dirac è la propria trasformata. Il Capitolo 9 tratta i gruppi abeliani finiti e la trasformata rapida di Fourier. Il Capitolo 11 torna alle funzioni a banda limitata e si chiede quanto una funzione e la sua trasformata possano essere concentrate insieme.

## Altri libri

[@steinshakarchi2003a, Capitolo 5] dimostra la formula per le funzioni di Schwartz, con la funzione theta e la funzione zeta come applicazioni. [@katznelson2004, Capitolo VI] la tratta con ipotesi più deboli.

Mathlib contiene la parte 2 della @prop:psum-periodization-coefficients come `Real.fourierCoeff_tsum_comp_add`, per una funzione continua $f$ i cui traslati hanno, su ogni insieme compatto, massimi con somma finita. Non copre tutto $L^1$. Contiene il @thm:psum-poisson come `Real.tsum_eq_tsum_fourier_of_rpow_decay` e `SchwartzMap.tsum_eq_tsum_fourier` [@mathlib2026]. La funzione theta è `jacobiTheta`, con la legge `jacobiTheta_S_smul`. La funzione di due variabili è `jacobiTheta₂`, con `jacobiTheta₂_functional_equation`. In Mathlib non abbiamo trovato il teorema del campionamento, la formula per un reticolo qualsiasi e il valore di $G(N)$. Un modulo Lean per questo capitolo sarebbe `Math3/N8/Ch07PoissonSummation.lean`.
