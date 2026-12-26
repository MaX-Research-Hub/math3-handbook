---
title: Note
source: content/N8-fourier-analysis/04-series-at-work/notes.md
source_hash: "185a7e8d"
translator: agent
reviewed_by: ""
---

## Storia

Il libro di Fourier del 1822 risolve l'equazione del calore con serie trigonometriche, e l'anello è uno dei suoi primi esempi [@fourier1822].

Nel 1902 Hurwitz diede due dimostrazioni con le serie di Fourier: una per curve convesse con la funzione di supporto, e la dimostrazione della Sezione 4.3 per tutte le curve chiuse rettificabili [@hurwitz1902]. Il suo articolo contiene anche la disuguaglianza della Sezione 4.2. Porta il nome di Wirtinger: la sua dimostrazione fu pubblicata da Blaschke nel 1916, nel libro sul cerchio e la sfera [@blaschke1916].

Bohl, Sierpiński e Weyl dimostrarono indipendentemente nel 1909 e 1910 che i multipli di un numero irrazionale sono uniformemente distribuiti modulo $1$ [@bohl1909; @sierpinski1910; @weyl1910]. L'articolo di Weyl del 1916 definì la distribuzione uniforme modulo $1$ in generale, dimostrò il criterio con somme esponenziali e trattò i polinomi con il metodo delle differenze dell'@exr:fwrk-weyl-differencing [@weyl1916]. Il teorema delle differenze di van der Corput del 1931 trasformò in un principio generale il passaggio dai polinomi di grado $d$ a quelli di grado $d + 1$ [@kuipers1974, Capitolo 1].

Nel 1881 Newcomb notò che le prime pagine delle tavole logaritmiche erano più consumate delle ultime, ed enunciò la legge $\log_{10}(1 + \frac1d)$ [@newcomb1881]. Benford la riscoprì nel 1938.

Weierstrass presentò la sua funzione all'Accademia di Berlino nel 1872, e du Bois-Reymond la pubblicò nel 1875 [@duboisreymond1875]. Le medie ritardate della Sezione 4.7 portano il nome di de la Vallée Poussin, che le usò nella teoria della migliore approssimazione con polinomi trigonometrici.

## Dove porta

Il Capitolo 7 dimostra la formula di somma di Poisson e da essa l'identità $\sum_n e^{-n^2 t} e^{in\theta} = \sqrt{\pi/t} \sum_k e^{-(\theta - 2\pi k)^2/4t}$, che mostra $H_t > 0$. Il Capitolo 12 risolve l'equazione del calore su $\mathbb{R}^n$, dove il nucleo è la gaussiana, e N9, *Equazioni alle derivate parziali*, la tratta su domini generali.

La discrepanza della Sezione 4.8 misura la qualità degli insiemi di punti per l'integrazione numerica nei metodi quasi-Monte Carlo.

## Altri libri

[@steinshakarchi2003a, Capitolo 4] tratta le stesse quattro applicazioni al livello di questo capitolo. [@korner1988, Parte I] dimostra il teorema di equidistribuzione di Weyl in un breve capitolo con la sua storia. [@kuipers1974, Capitoli 1 e 2] è il riferimento sulla distribuzione uniforme modulo $1$, con il teorema di van der Corput, la discrepanza e la disuguaglianza di Erdős e Turán.

Mathlib ha il coefficiente di Fourier di una derivata su un intervallo come `fourierCoeffOn_of_hasDerivAt`, usato nell'@exr:fwrk-lean, e l'identità di Parseval su `AddCircle T` come `tsum_sq_fourierCoeff` [@mathlib2026]. La rotazione di parametro $a$ della circonferenza è ergodica esattamente quando $a$ ha ordine infinito, `AddCircle.ergodic_add_left`. Il nucleo del calore sulla circonferenza è la funzione theta di Jacobi `jacobiTheta₂` in $z = \theta/2\pi$ e $\tau = it/\pi$. Il caso gaussiano della formula di somma di Poisson è `Real.tsum_exp_neg_mul_int_sq`. Mathlib non ha né il criterio di Weyl né la disuguaglianza di Wirtinger né la disuguaglianza isoperimetrica.
