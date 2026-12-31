---
title: Note
source: content/P2-statistics/03-point-estimation/notes.md
source_hash: "6122fe5f"
translator: agent
reviewed_by: ""
---

## Storia

Karl Pearson introdusse il metodo dei momenti nel 1894, in un articolo sulla scomposizione di una curva di frequenza in due componenti normali [@pearson1894]. I suoi dati erano misure di granchi del golfo di Napoli. Uguagliò cinque momenti, ridusse il problema a un'equazione di grado 9, trovò due soluzioni ammissibili e scelse fra loro mediante il sesto momento. Améndola, Faugère e Sturmfels riprendono il calcolo [@amendola2016].

R. A. Fisher tracciò il linguaggio di questo capitolo nel 1922, in un lungo articolo sui fondamenti della statistica teorica [@fisher1922]. Indicò tre criteri di stima: consistenza, efficienza e sufficienza. La sua consistenza differisce dalla nostra (@pit:pest-fisher-consistency).

Il teorema di Rao-Blackwell apparve in un articolo di C. R. Rao del 1945 e in un articolo di David Blackwell del 1947 [@rao2008; @blackwell1947]. Nel 1950 Erich Lehmann e Henry Scheffé introdursero le statistiche complete, dimostrarono il teorema che porta il loro nome e chiamarono il risultato precedente teorema di Rao-Blackwell [@lehmann1950; @rao2008].

Il problema dei numeri di serie ha un uso noto. Durante la seconda guerra mondiale, Richard Ruggles, Henry Brodie e i loro colleghi a Londra stimarono la produzione tedesca di pneumatici, carri armati e altro equipaggiamento a partire dai numeri di serie degli oggetti catturati [@ruggles1947]. Dopo la guerra le stime furono confrontate con gli archivi tedeschi e risultarono più precise di quelle dei normali servizi di informazione [@simon2023].

## Dove porta questo capitolo

Il Capitolo 4 costruisce la seconda ricetta generale, la massima verosimiglianza, e la disuguaglianza di Cramér e Rao per la varianza di uno stimatore non distorto. Il Capitolo 5 trasforma gli stimatori e i loro errori standard in intervalli di confidenza. Il Capitolo 7 dà gli stimatori bayesiani, e il Capitolo 9 stima distorsione e varianza con il ricampionamento. P7 tratta in generale sufficienza, completezza, ammissibilità e stimatori minimax. P15 e l'apprendimento automatico si basano sul compromesso tra distorsione e varianza del @thm:pest-bias-variance: la regolarizzazione accetta una certa distorsione per ridurre la varianza.

## Letture consigliate

Lehmann e Casella (1998) sono il riferimento standard per la stima puntuale [@lehmann1998]. Wasserman (2004) tratta questo capitolo in poche sezioni brevi [@wasserman2004]. Blitzstein e Hwang (2019) offrono molti esercizi su distorsione ed errore quadratico medio [@blitzstein2019], e Grimmett e Stirzaker (2020) danno la probabilità che serve [@grimmett2020].

## Lean

Mathlib ha i pezzi per i primi teoremi ma non la sufficienza. Il @thm:pest-bias-variance segue da `ProbabilityTheory.variance_eq_sub` applicato a $T - g(\theta)$, con `ProbabilityTheory.variance_sub_const`. Il @thm:pest-rao-blackwell si basa sulla formula della varianza condizionata, `ProbabilityTheory.integral_condVar_add_variance_condExp`, con la sigma-algebra di $T$. L'errore quadratico medio è il rischio `ProbabilityTheory.avgRisk` di `Mathlib/Probability/Decision/Risk/Defs.lean` con la perdita quadratica e la massa puntuale in $\theta$; lo stesso file definisce `bayesRisk` e `minimaxRisk`. La @def:pest-estimator, il @thm:pest-factorization, il @thm:pest-lehmann-scheffe e la @def:pest-exponential-family non sono in Mathlib, e il modulo `Math3/P2/Ch03PointEstimation.lean` li enuncerà.
