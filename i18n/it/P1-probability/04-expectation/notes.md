---
title: Note
source: content/P1-probability/04-expectation/notes.md
source_hash: "2f0e0971"
translator: agent
reviewed_by: ""
---

## Storia

Il valore atteso è più antico della probabilità. Nel 1657 Christiaan Huygens calcolò il prezzo equo di un gioco come media ponderata dei suoi pagamenti, e la traduzione latina del suo libro usò per questo prezzo la parola «expectatio» (attesa) [@huygens1657]. Per un secolo, i problemi di probabilità furono problemi su prezzi equi, e il valore atteso venne prima della probabilità di un evento.

Il gioco di San Pietroburgo mostrò i limiti di questa visione. Daniel Bernoulli ne scrisse nel 1738 negli atti dell'accademia di San Pietroburgo, e propose di valutare il denaro con il suo logaritmo [@bernoulli1738]. Questa idea di utilità è ancora oggi alla base dell'economia. William Feller diede nel 1945 la soluzione dell'@exr:exp-st-petersburg, una legge dei grandi numeri con l'insolita normalizzazione $n \log_2 n$ [@feller1945].

La disuguaglianza del @thm:chebyshev-inequality compare per la prima volta in un articolo di Irénée-Jules Bienaymé del 1853 [@bienayme1853]. Pafnutij Chebyshev la ritrovò nel 1867 e la usò per dimostrare una legge dei grandi numeri per variabili indipendenti [@chebyshev1867]. La disuguaglianza più semplice del @thm:markov-inequality porta il nome del suo allievo Andrei Markov, che lavorò a lungo su queste maggiorazioni e sulle loro applicazioni [@markov1906]. Johan Jensen dimostrò la disuguaglianza per funzioni convesse nel 1906, per medie finite [@jensen1906].

La definizione generale della @sec:exp-general deriva dall'integrale che Henri Lebesgue costruì nel 1902 [@lebesgue1902]. Andrej Kolmogorov definì il valore atteso come questo integrale nel 1933, e così ogni teorema sulle medie divenne un teorema della teoria degli integrali [@kolmogorov1933].

## Dove porta

I Capitoli 5 e 6 calcolano medie e varianze delle leggi classiche, soprattutto con indicatrici, la formula della coda e il @thm:lotus. Il Capitolo 7 aggiunge la covarianza e dimostra che il valore atteso di un prodotto di variabili indipendenti è il prodotto dei valori attesi, quindi le loro varianze si sommano. Il Capitolo 8 definisce il valore atteso condizionato. Il Capitolo 9 raccoglie tutti i momenti nelle funzioni generatrici. Il Capitolo 10 applica la disuguaglianza di Chebyshev alla media di molte prove e dimostra la legge debole dei grandi numeri. Il Capitolo 11 mostra che la deviazione standard stabilisce la scala delle deviazioni di una media. N6 costruisce l'integrale di Lebesgue e dimostra la parte 1 del @thm:exp-general-agrees, la linearità generale e la formula generale della coda.

## Altri libri

William Feller (1968) tratta in profondità il gioco di San Pietroburgo e il valore atteso di variabili discrete [@feller1968]. Joseph Blitzstein e Jessica Hwang (2019) offrono molti esempi di linearità con indicatrici, come nell'@ex:exp-hats [@blitzstein2019]. Charles Grinstead e Laurie Snell (1997) trattano medie e varianze con simulazioni [@grinstead1997]. Geoffrey Grimmett e David Stirzaker (2020) danno la definizione generale per approssimazione, come qui [@grimmett2020]. Patrick Billingsley (1995) dimostra i teoremi che abbiamo enunciato per N6 [@billingsley1995].

## Lean

In Mathlib il valore atteso è l'integrale di Bochner `∫ ω, X ω ∂P`, scritto `P[X]` con `open ProbabilityTheory`, e `MeasureTheory.Integrable X P` afferma che $X$ è integrabile. La linearità è `MeasureTheory.integral_add` con `MeasureTheory.integral_smul`, e la monotonia è `MeasureTheory.integral_mono`. La disuguaglianza di Markov è `MeasureTheory.mul_meas_ge_le_integral_of_nonneg`, e la disuguaglianza di Chebyshev è `ProbabilityTheory.meas_ge_le_variance_div_sq`, usata nell'@exr:exp-lean-chebyshev. La varianza è `ProbabilityTheory.variance`, e `ProbabilityTheory.variance_eq_sub` è la @prop:variance-formula. Una differenza è rilevante. L'integrale di Bochner di una funzione non integrabile è 0 per convenzione. Perciò un enunciato di Lean su `P[X]` richiede la condizione `Integrable X P` dove il libro dice «se $X$ ammette valore atteso».
