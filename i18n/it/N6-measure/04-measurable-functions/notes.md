---
title: Note
source: content/N6-measure/04-measurable-functions/notes.md
source_hash: "f7f7f715"
translator: agent
reviewed_by: ""
---

## Storia

Henri Lebesgue definì le funzioni misurabili nella sua tesi del 1902 [@lebesgue1902], con la condizione che gli insiemi $\{a < f < b\}$ siano misurabili. Nelle sue lezioni del 1904 [@lebesgue1904] spezza l'immagine di una funzione in intervalli piccoli e somma le misure delle loro controimmagini: è l'idea alla base delle scale a gradini della @sec:mfn-simple. Lebesgue vide che i limiti di funzioni misurabili restano misurabili, quindi il suo integrale può passare al limite dove quello di Riemann non può.

Dmitri Egoroff dimostrò nel 1911 che la convergenza quasi ovunque è quasi uniforme [@egoroff1911]. Carlo Severini aveva trovato lo stesso risultato nel 1910, in un articolo sulle serie di funzioni ortogonali, e alcuni testi lo chiamano teorema di Severini-Egorov. Nikolai Lusin, studente di Egoroff a Mosca, dimostrò nel 1912 che una funzione misurabile è quasi continua [@lusin1912]. J. E. Littlewood riunì poi questi fatti nei suoi tre principi dell'analisi reale, citati alla fine della @sec:mfn-lusin.

Le misure immagine arrivarono con la probabilità. Quando Kolmogorov fondò la probabilità sulla misura nel 1933 [@kolmogorov1933], una variabile casuale divenne una funzione misurabile e la sua legge l'immagine della probabilità tramite questa funzione, come nella @sec:mfn-link-p1.

## Dove porta

Il Capitolo 5 definisce l'integrale di una funzione semplice tramite la sua forma standard, e l'integrale di una funzione misurabile $f \ge 0$ come estremo superiore degli integrali delle funzioni semplici minori o uguali a $f$. Il suo lemma principale dice che le scale a gradini $\varphi_n$ del @thm:mfn-simple-approx raggiungono questo estremo superiore, e il Capitolo 6 trasforma il lemma nel teorema della convergenza monotona. Il Capitolo 7 dimostra la formula a strati, che calcola $\int |f| \, d\mu$ dalla funzione di distribuzione $\lambda_f$. Il Capitolo 8 mostra che le funzioni continue a supporto compatto sono dense in $L^p$, una forma del teorema di Lusin, e il Capitolo 12 dimostra il teorema di Lusin per le misure di Radon.

## Altri libri

[@folland1999, Capitolo 2] tratta funzioni misurabili, funzioni semplici e il teorema di Egorov nello stesso ordine di questo capitolo, e dimostra il teorema di Lusin per le misure di Radon nel suo Capitolo 7. [@steinshakarchi2005, Capitolo 1] dimostra entrambi i teoremi per la misura di Lebesgue su $\mathbb{R}^n$ ed enuncia i tre principi di Littlewood. [@tao2011, Sezione 1.3] costruisce l'integrale a partire dalle funzioni semplici e dimostra i teoremi di Egorov e di Lusin come forme dei principi di Littlewood. [@billingsley1995] tratta le variabili casuali come funzioni misurabili e le loro leggi come misure immagine.

In Mathlib, una funzione misurabile è `Measurable`, e `Continuous.measurable`, `Measurable.add`, `Measurable.mul` e `measurable_of_tendsto_metrizable` danno la @prop:mfn-continuous-borel, il @thm:mfn-operations e il @thm:mfn-limits. Le funzioni semplici sono `MeasureTheory.SimpleFunc`, e `MeasureTheory.SimpleFunc.eapprox` è una successione a gradini come nel @thm:mfn-simple-approx. Il teorema di Egorov è `MeasureTheory.tendstoUniformlyOn_of_ae_tendsto`, e la misura immagine è `MeasureTheory.Measure.map` [@mathlib2026].
