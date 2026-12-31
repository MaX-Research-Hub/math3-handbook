---
title: Note
source: content/P1-probability/08-conditional-expectation/notes.md
source_hash: "d8f2f438"
translator: agent
reviewed_by: ""
---

## Storia

La media di una grandezza per ogni valore di un'altra nacque dai dati. Nel 1886 Francis Galton confrontò le altezze di 928 figli adulti con quelle dei loro genitori [@galton1886]. Chiamò l'effetto che trovò regressione verso la mediocrità.

Condizionare a un evento di probabilità 0 creò problemi per molto tempo. Émile Borel discusse il punto su una sfera nel suo manuale del 1909 [@borel1909elements]. Andrej Kolmogorov diede la definizione generale della @sec:ce-general nel 1933, con il teorema di Radon e Nikodym [@kolmogorov1933]. Joseph Doob fece del valore atteso condizionato a una σ-algebra lo strumento principale del suo libro del 1953 sui processi stocastici e con esso la teoria delle martingale [@doob1953].

Abraham Wald dimostrò nel 1944 l'identità del @thm:wald-identity per una somma che si ferma a un tempo casuale [@wald1944]. Gli serviva per l'analisi sequenziale, dove un test prende le osservazioni una alla volta e si ferma quando i dati sono abbastanza convincenti.

## Dove porta

Il Capitolo 9 trova la funzione generatrice di una somma aleatoria condizionando al numero di termini. Il Capitolo 12 costruisce le catene di Markov e l'analisi del primo passo, come nell'esempio del robot, dà le loro probabilità di raggiungimento e i tempi medi di raggiungimento. In statistica, il miglior predittore dà la regressione ai minimi quadrati e la media a posteriori dell'esempio della moneta è uno stimatore bayesiano. P3 studia il valore atteso condizionato a una σ-algebra, le martingale e il teorema dell'arresto opzionale, che contiene l'@exr:ce-wald-proof.

## Altri libri

Joseph Blitzstein e Jessica Hwang (2019) danno molti esempi di condizionamento e della regola della torre, che chiamano legge di Adamo; chiamano invece legge di Eva il @thm:total-variance [@blitzstein2019]. Geoffrey Grimmett e David Stirzaker (2020) trattano l'argomento nelle Sezioni 3.7 e 4.6 [@grimmett2020]. William Feller (1968) usa il condizionamento e l'analisi del primo passo in molti problemi su giochi e tempi di attesa [@feller1968]. Charles Grinstead e Laurie Snell (1997) danno simulazioni di leggi condizionate [@grinstead1997]. Patrick Billingsley (1995) dimostra l'esistenza del valore atteso condizionato e discute il paradosso di Borel e Kolmogorov nella Sezione 33 [@billingsley1995].

## Lean

In Mathlib il valore atteso condizionato a una σ-algebra `m` è `MeasureTheory.condExp`, scritto `P[Y | m]`; è una funzione misurabile rispetto a `m`, definita a meno di un insieme di misura nulla come nel @thm:conditional-expectation-exists. La σ-algebra di una variabile aleatoria `X` è `MeasurableSpace.comap X`, quindi $\mathbb{E}[Y \mid X]$ è `P[Y | MeasurableSpace.comap X inferInstance]`. La regola della torre è `MeasureTheory.integral_condExp`, usata nell'@exr:ce-lean-tower, e la sua forma per due σ-algebre è `MeasureTheory.condExp_condExp_of_le`. La @prop:independent-conditioning è `MeasureTheory.condExp_indep_eq`. La varianza condizionata è `ProbabilityTheory.condVar`. La legge condizionata di $Y$ dato $X$ è il nucleo `ProbabilityTheory.condDistrib`. Quando `Y` non è integrabile, `P[Y | m]` vale 0 per convenzione, quindi un enunciato in Lean richiede `Integrable Y P` dove il libro dice «se $Y$ ha un valore atteso».
