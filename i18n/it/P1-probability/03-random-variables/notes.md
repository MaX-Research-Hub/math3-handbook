---
title: Note
source: content/P1-probability/03-random-variables/notes.md
source_hash: "61bda675"
translator: agent
reviewed_by: ""
---

## Storia

Per lungo tempo una variabile aleatoria è stata una quantità con un valore che dipende dal caso, ed era descritta dalla sua distribuzione: una tabella di valori e probabilità, oppure una curva di densità. Nessuno chiedeva su quale insieme la quantità fosse una funzione. Andrej Kolmogorov nel 1933 l'ha resa una funzione sullo spazio campionario per cui ogni insieme $\{X < x\}$ è un evento [@kolmogorov1933]. Con questa unica condizione tutta la pratica precedente, con tabelle e densità, è diventata una parte della teoria della misura. Kolmogorov ha scritto la funzione di ripartizione con una disuguaglianza stretta, $F(x) = \mathbb{P}(X < x)$, quindi la sua $F$ è continua a sinistra: da qui nasce il @pit:rv-less-or-equal.

La funzione della @fig:rv-cantor nasce dallo studio degli insiemi di punti. Georg Cantor descrisse l'insieme dei terzi centrali nel 1884, come esempio di un insieme perfetto che non è denso in nessun intervallo, insieme a una funzione continua che è costante su ogni intervallo rimosso [@cantor1884]. Henri Lebesgue usò queste funzioni nelle sue lezioni del 1904 sull'integrazione [@lebesgue1904] per mostrare che una funzione continua crescente non è per forza l'integrale della sua derivata. Nel linguaggio di questo capitolo, una funzione di ripartizione continua non ha per forza una densità.

Il primo volume di William Feller, nella terza edizione del 1968, si limita di proposito agli spazi campionari discreti [@feller1968]. Mostra fino a che punto si può arrivare con le funzioni di massa e le somme prima che compaia un integrale, e gran parte della @sec:rv-discrete ne segue lo stile. Patrick Billingsley nel 1995 dà l'esposizione completa in termini di teoria della misura, con il teorema di unicità e il teorema generale di cambio di variabile [@billingsley1995].

## Dove porta

Il Capitolo 4 definisce il valore atteso, prima come una somma rispetto a una funzione di massa e poi come un integrale rispetto a una densità. I Capitoli 5 e 6 studiano una per una le distribuzioni note dell'@ex:rv-pmf-examples e dell'@ex:rv-density-examples. Il Capitolo 7 pone più variabili aleatorie su uno stesso spazio di probabilità e studia le loro distribuzioni congiunte e l'indipendenza. Il Capitolo 13 usa la trasformazione quantile del @thm:quantile-transform come primo metodo di simulazione, e la distanza $D_n$ della @sec:rv-quantiles per verificare un generatore. In N6 il @thm:rv-uniqueness trova la sua dimostrazione, e una densità diventa una derivata di una misura rispetto a un'altra.

## Altri libri

Charles Grinstead e Laurie Snell (1997) trattano le distribuzioni discrete e continue in capitoli separati, con molti programmi [@grinstead1997, Capitoli 1 e 2]. Joseph Blitzstein e Jessica Hwang (2019) trattano le variabili aleatorie e le loro distribuzioni con molti esempi e figure [@blitzstein2019, Capitoli 3 e 5]. Geoffrey Grimmett e David Stirzaker (2020) danno le definizioni in termini di teoria della misura al livello di questo capitolo [@grimmett2020, Capitolo 2].

## Lean

In Mathlib una variabile aleatoria è una funzione `X : Ω → ℝ` con la proprietà `Measurable X`, come nella @def:random-variable. La sua distribuzione è la misura immagine `MeasureTheory.Measure.map X P`, e `MeasureTheory.Measure.map_apply` la calcola su un insieme misurabile, come nella @def:distribution. L'enunciato `ProbabilityTheory.HasLaw X μ P` dice che $X$ ha distribuzione $\mu$, il $X \sim \mu$ di questo capitolo.

La funzione di ripartizione di una probabilità `μ : Measure ℝ` è `ProbabilityTheory.cdf μ`. Mathlib la costruisce come una `StieltjesFunction`, una funzione non decrescente continua a destra, e le altre parti del @thm:cdf-properties sono `ProbabilityTheory.cdf_nonneg`, `ProbabilityTheory.cdf_le_one`, `ProbabilityTheory.tendsto_cdf_atBot` e `ProbabilityTheory.tendsto_cdf_atTop`. Il teorema `MeasureTheory.Measure.cdf_eq_iff` è il @thm:cdf-determines-distribution, e la sua dimostrazione si basa su `MeasureTheory.Measure.ext_of_Iic`, una forma del @thm:rv-uniqueness. L'@exr:rv-lean-cdf-limits usa i limiti. Le densità sono `MeasureTheory.HasPDF` e `MeasureTheory.pdf`, definite per una misura generale sui valori e quindi più generali della @def:density.
