---
title: "La distribuzione binomiale"
source: content/S21-counting-and-probability/12-binomial-distribution/index.md
source_hash: "6cf609e4"
translator: agent
reviewed_by: ""
---

Una cestista realizza il 70% dei suoi tiri liberi. In una partita esegue 10 tiri liberi. Il numero più probabile di canestri è 7, cioè il 70% di 10. Ma quanto è probabile che siano esattamente 7? Molti immaginano più di un mezzo. La risposta vera è circa 0.27. In quasi tre partite su quattro realizza un numero diverso di canestri.

::: figure fig:bdi-opening {fig=s21-bdi-opening width=0.85}
La probabilità di $k$ canestri su 10 tiri liberi, quando ogni tiro va a canestro con probabilità 0.7, da $k = 0$ a 10. La barra più alta, a $k = 7$, è circa 0.27. Il numero medio di canestri è 7.
:::

La @fig:bdi-opening mostra la probabilità di ciascun numero di canestri. Ogni tiro è una prova con due risultati, canestro o tiro sbagliato. I tiri si ripetono con la stessa probabilità, e un tiro non cambia il successivo. Il numero di successi in prove di questo tipo ha una distribuzione con una formula. È la distribuzione binomiale, e la sua formula usa i coefficienti binomiali del Capitolo 3 e il teorema binomiale del Capitolo 5. Questo capitolo trova la formula, studia la forma del suo istogramma, e trova la media e la varianza con gli strumenti del Capitolo 11. L'ultima sezione la usa per un primo test: una moneta è equilibrata?

::: note {for=teachers}
La @sec:bdi-trials definisce una prova di Bernoulli e prove indipendenti ripetute, e trova la probabilità di una sequenza di risultati. La @sec:bdi-formula conta le sequenze con $k$ successi e dimostra che le probabilità hanno somma 1 con il @thm:bnt-binomial. La @sec:bdi-shape trova il numero più probabile di successi dal rapporto tra due termini vicini. La @sec:bdi-mean ottiene la media $np$ e la varianza $np(1 - p)$ con le variabili indicatrici, con quasi nessun calcolo. La @sec:bdi-decide è un primo breve sguardo a un test statistico; usa solo parole di questo libro e lascia il linguaggio formale a S22. Gli studenti spesso pensano che il valore più probabile sia probabile. Fai notare con la @fig:bdi-opening e la @fig:bdi-grow che non lo è.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. decidere se un esperimento è una sequenza di prove di Bernoulli, e trovare la probabilità di una sequenza di risultati;
2. usare la formula $P(X = k) = \binom{n}{k} p^k (1 - p)^{n-k}$, e dimostrare con il teorema binomiale che queste probabilità hanno somma 1;
3. trovare il numero più probabile di successi, e descrivere la forma dell'istogramma;
4. usare $E(X) = np$ e $\operatorname{Var}(X) = np(1 - p)$, e dimostrarle con le variabili indicatrici;
5. calcolare la probabilità di un risultato distante dalla media almeno quanto un risultato osservato, e usarla per giudicare se una moneta è equilibrata.

## Che cosa ti serve

Dal Capitolo 3 ti servono i [[binomial-coefficient-school|coefficienti binomiali]] $\binom{n}{k}$ della @def:cmb-combination, e dal Capitolo 5 il [[binomial-theorem-school|teorema binomiale]] @thm:bnt-binomial e la @prop:bnt-rise. Dal Capitolo 9 ti servono le [[independent-trials|prove indipendenti]]. Dal Capitolo 11 ti servono le [[random-variable-school|variabili aleatorie]], le [[indicator-of-event|variabili indicatrici]], la [[linearity-of-expectation|linearità del valore atteso]] @thm:rvr-linearity e la [[variance-school|varianza]].
