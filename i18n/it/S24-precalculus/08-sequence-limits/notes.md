---
title: Note
source: content/S24-precalculus/08-sequence-limits/notes.md
source_hash: "a49d41d2"
translator: agent
reviewed_by: ""
---

## Storia

Le regole ricorsive per le radici sono più antiche dell'idea di limite. Erone di Alessandria, nel primo secolo, spiega nella sua *Metrica* come trovare la radice quadrata di 720. Fa la media tra una stima e 720 diviso per la stima, e ripete l'operazione per ottenere un valore migliore [@heath1921]. Una tavoletta d'argilla babilonese di oltre mille anni più antica dà $\sqrt2$ con sei cifre decimali corrette, scritta in base 60, e il metodo potrebbe risalire a quel periodo. Archimede, nel III secolo a.C., racchiuse la circonferenza tra poligoni di 6, 12, 24, 48 e 96 lati e trovò $3\frac{10}{71} < \pi < 3\frac17$ [@heath1921]. Non parlò mai di limite: dimostrò per assurdo che l'area di un cerchio non poteva essere né maggiore né minore di un dato valore, con quello che più tardi fu chiamato metodo di esaustione.

Eulero scrisse il numero $e$ come il valore di $\left(1 + \frac1i\right)^i$ per un numero $i$ infinitamente grande, e lo sviluppò nella serie $1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \dots$ nella sua *Introductio* del 1748 [@euler1748]. Aveva già dimostrato nel 1737 che $e$ è irrazionale, con le frazioni continue. La breve dimostrazione del @thm:sql-e-irrational è generalmente attribuita a Joseph Fourier e fu pubblicata nel 1815 [@maor1994].

La definizione di limite richiese molto tempo. Augustin-Louis Cauchy, nel suo *Cours d'analyse* del 1821, descrisse il limite come un valore a cui una variabile si avvicina quanto si vuole, e usò disuguaglianze nelle sue dimostrazioni [@cauchy1821]. Bernard Bolzano aveva usato un'idea simile nel 1817. La forma con $\varepsilon$ e $N$, in cui ogni frase sull'«avvicinarsi» è sostituita da disuguaglianze, si affermò con le lezioni di Karl Weierstrass a Berlino negli anni Sessanta dell'Ottocento. Intorno al 1872, Richard Dedekind e Georg Cantor definirono i numeri reali in un modo che dimostra la completezza di cui ha bisogno il @thm:sql-monotone [@stillwell2010].

## Dove porta questo capitolo

I prossimi due capitoli usano limiti di successioni senza dirlo a ogni passo. Il Capitolo 9 trova la pendenza di una curva come limite delle pendenze delle rette secanti, e il Capitolo 10 trova l'area sotto una curva come limite di somme di rettangoli. N1, *Analisi*, parte dalla completezza dei numeri reali, ne ricava il @thm:sql-monotone e costruisce i limiti delle funzioni, la continuità, le derivate e gli integrali sulla definizione di questo capitolo. Il criterio del rapporto della @prop:sql-ratio diventa il criterio del rapporto per le serie, e la scala di crescita diventa uno strumento per confrontare i termini delle serie. Le regole ricorsive della @sec:sql-tables portano allo studio dell'iterazione e della velocità di metodi come quello di Erone, che è un caso del metodo di Newton.

## Altri libri

Simmons [@simmons1981] e Axler [@axler2012] trattano entrambi le successioni e i loro limiti prima dell'analisi, con molti esempi. Wu [@wu2020c] dà definizioni e dimostrazioni accurate al livello di questo capitolo. Rusczyk [@rusczyk2009] propone problemi su successioni ricorsive e limiti, e Gelfand, Glagoleva e Shnol [@gelfand1990b] mostrano come leggere il comportamento di una funzione dal suo grafico, il che aiuta con i diagrammi a ragnatela. Abbott [@abbott2015] è un primo libro di analisi che parte dalla definizione di limite e dimostra i teoremi di questo capitolo in modo completo. Maor [@maor1994] racconta la storia del numero $e$, e Stillwell [@stillwell2010] quella del limite e dei numeri reali.
