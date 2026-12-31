---
title: Note
source: content/P1-probability/10-laws-of-large-numbers/notes.md
source_hash: "d1be093f"
translator: agent
reviewed_by: ""
---

## Storia

Jakob Bernoulli lavorò per circa vent'anni al teorema secondo cui la frequenza di un evento in molte prove indipendenti è vicina alla sua probabilità. Apparve nel 1713, dopo la sua morte, nella Parte 4 del suo libro Ars Conjectandi [@bernoulli1713]. Bernoulli non si fermò al limite: calcolò quante prove servono perché la frequenza cada in un dato intervallo con una data certezza, e i suoi numeri di prove erano molto maggiori del necessario. Chebyshev dimostrò la legge debole per variabili indipendenti con varianze limitate nel 1867, con la disuguaglianza del Capitolo 4 [@chebyshev1867]. Aleksandr Chinchin eliminò la varianza nel 1929: un valore atteso finito basta [@khinchin1929].

La legge forte cominciò con Émile Borel. Nel 1909 dimostrò che la frequenza degli uni nelle cifre binarie di un numero casuale tende a $\frac12$ quasi certamente, e che quasi ogni numero è normale [@borel1909]. Francesco Cantelli dimostrò nel 1917 una legge forte con un quarto momento, vicina al @thm:strong-law-fourth-moment [@cantelli1917]. Andrej Kolmogorov dimostrò nel 1930 la legge forte solo con un valore atteso finito, e la incluse nel suo libro del 1933 [@kolmogorov1933]. Nasrollah Etemadi trovò nel 1981 una dimostrazione breve che richiede solo l'indipendenza a due a due [@etemadi1981].

Sergej Bernstein diede la sua dimostrazione del teorema di Weierstrass nel 1912, in un articolo di due pagine [@bernstein1912]. Le maggiorazioni esponenziali arrivarono dopo. Herman Chernoff studiò il tasso esponenziale esatto delle code di somme nel 1952, per il confronto di test statistici [@chernoff1952]. La maggiorazione del @thm:chernoff-bound era già nota prima di lui, e porta il suo nome per convenzione. Wassily Hoeffding dimostrò la sua disuguaglianza per variabili limitate nel 1963 [@hoeffding1963]. Il metodo Monte Carlo ebbe il nome da Nicholas Metropolis e Stanislaw Ulam, che lo usarono a Los Alamos, e il loro articolo del 1949 fu la prima descrizione pubblica [@metropolis1949].

## Dove porta

Il Capitolo 11 chiede di quanto $\overline{X}_n$ si discosti da $\mu$ sulla scala $\frac{\sigma}{\sqrt n}$, e trova la legge normale: il teorema del limite centrale. Dà anche barre d'errore per Monte Carlo più corte di quelle di Hoeffding, ma valide solo nel limite. Il Capitolo 12 dimostra una legge dei grandi numeri per catene di Markov, dove le variabili sono dipendenti: la frazione di tempo in uno stato tende alla sua probabilità stazionaria. Il Capitolo 13 usa Monte Carlo con numeri casuali generati da un elaboratore.

N6 dimostra il @thm:strong-law con un valore atteso finito, e mostra che i tre tipi di convergenza sono tre dei tipi di convergenza di funzioni nella teoria della misura. La statistica usa le leggi dei grandi numeri per dimostrare che gli stimatori convergono ai valori veri, e la teoria dell'apprendimento usa la disuguaglianza di Hoeffding per maggiorare l'errore di un classificatore su dati nuovi.

## Altri libri

William Feller (1968) tratta la legge debole, le prove bernoulliane e gli errori del giocatore, con molti esempi [@feller1968]. Geoffrey Grimmett e David Stirzaker (2020) espongono i tipi di convergenza e la legge forte in modo completo, con la dimostrazione per troncamento [@grimmett2020]. Patrick Billingsley (1995) dimostra il teorema sui numeri normali di Borel nella sua prima sezione, e la legge forte con un valore atteso finito più avanti [@billingsley1995]. Joseph Blitzstein e Jessica Hwang (2019) presentano le disuguaglianze e le leggi con simulazioni [@blitzstein2019]. Charles Grinstead e Laurie Snell (1997) trattano la legge dei grandi numeri con programmi che il lettore può eseguire [@grinstead1997]. L'articolo di Hoeffding del 1963 è breve e leggibile [@hoeffding1963].

## Lean

In Mathlib, la convergenza in probabilità è `MeasureTheory.TendstoInMeasure`, e `MeasureTheory.tendstoInMeasure_of_tendsto_ae` è la @prop:as-implies-probability. La convergenza in distribuzione è `MeasureTheory.TendstoInDistribution`. La legge forte è `ProbabilityTheory.strong_law_ae`, per variabili a valori in uno spazio di Banach, e `ProbabilityTheory.strong_law_ae_real` per variabili reali, tutte e due con indipendenza a due a due e `ProbabilityTheory.IdentDistrib`. `ProbabilityTheory.strong_law_Lp` dà la convergenza dei valori attesi in $L^p$. Mathlib non ha un teorema col nome «legge debole». Segue dalla legge forte con `MeasureTheory.tendstoInMeasure_of_tendsto_ae`, oppure dalla disuguaglianza di Chebyshev `ProbabilityTheory.meas_ge_le_variance_div_sq` con `ProbabilityTheory.IndepFun.variance_sum`. La maggiorazione di Chernoff è `ProbabilityTheory.measure_ge_le_exp_mul_mgf`, e la forma con la funzione generatrice dei cumulanti è `ProbabilityTheory.measure_ge_le_exp_cgf`. La disuguaglianza di Hoeffding passa per le variabili sub-gaussiane: `ProbabilityTheory.HasSubgaussianMGF` afferma che la funzione generatrice dei momenti è al più quella di una variabile normale, e `ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun` maggiora la coda di una somma di variabili indipendenti di questo tipo.
