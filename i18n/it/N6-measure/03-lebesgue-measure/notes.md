---
title: Note
source: content/N6-measure/03-lebesgue-measure/notes.md
source_hash: "5370c816"
translator: agent
reviewed_by: ""
---

## Storia

Camille Jordan misurò un insieme limitato del piano nel 1892 mediante somme interne ed esterne di un numero finito di quadrati [@jordan1892]. È il contenuto di Jordan di N2, e la @prop:omeas-jordan mostra che la misura di Lebesgue coincide con esso. Ricoprimenti finiti non possono misurare i razionali, e Henry Smith aveva già trovato insiemi chiusi privi di intervalli che non hanno ricoprimenti finiti piccoli [@smith1875]. L'insieme di Cantor del 1883 [@cantor1883] divenne l'esempio standard di un insieme di misura $0$ non numerabile.

Émile Borel compì il passo ai ricoprimenti numerabili nelle sue lezioni del 1898 [@borel1898]. Assegnò una misura agli insiemi che si ottengono da intervalli mediante unioni numerabili e complementari, gli insiemi di Borel, e chiese che fosse numerabilmente additiva. Non dimostrò che esiste una misura di questo tipo. Lo fece Henri Lebesgue nella sua tesi del 1902 [@lebesgue1902]. Definì la misura esterna della @def:omeas-lebesgue-outer e una misura interna, e chiamò misurabile un insieme limitato quando le due coincidono, cioè quando vale l'@eq:omeas-lebesgue-original. Giuseppe Vitali dimostrò nel 1905 che alcuni insiemi non soddisfano questa condizione [@vitali1905].

Thomas Joannes Stieltjes introdusse l'integrale rispetto a una funzione crescente nel 1894, in una memoria sulle frazioni continue, e interpretò la funzione come una distribuzione di massa su una retta [@stieltjes1894]. Johann Radon costruì nel 1913 le misure sugli insiemi di Borel di $\mathbb{R}^n$ determinate da queste distribuzioni di massa, e l'integrale rispetto a esse [@radon1913]. Le misure $\mu_F$ della @sec:omeas-stieltjes sono esempi di quelle che oggi si chiamano misure di Radon.

Constantin Carathéodory diede gli assiomi di una misura esterna e il criterio della @def:omeas-caratheodory nel 1914 [@caratheodory1914]. Voleva la lunghezza di curve nello spazio, dove non esiste una misura interna, e costruì la misura lineare dell'@exr:omeas-caratheodory-linear. Il suo libro del 1918 [@caratheodory1918] sviluppa la misura e l'integrale a partire da questo criterio, e ha fissato l'ordine di questo capitolo: prima la misura esterna, poi gli insiemi misurabili.

## Dove porta

Il Capitolo 4 studia le funzioni misurabili, e il Capitolo 5 le integra rispetto a una misura qualsiasi, così l'integrale rispetto a $m$ e rispetto a $\mu_F$ si ottiene subito. La densità di una misura, come per la $F$ della @fig:omeas-stieltjes, diventa la derivata di Radon-Nikodym dei Capitoli 9 e 10. Questi capitoli scompongono inoltre una misura $\mu_F$ nei suoi atomi, nella sua parte con densità e nella sua parte simile alla misura di Cantor. Il Capitolo 7 costruisce misure prodotto e dimostra che $m_n$ è il prodotto di $n$ copie di $m$, e il Capitolo 11 dimostra che un'applicazione lineare $T$ moltiplica la misura di Lebesgue per $|\det T|$. Il Capitolo 13 applica il criterio di Carathéodory ai ricoprimenti dell'@exr:omeas-caratheodory-linear con potenze del diametro, e ottiene le misure di Hausdorff. In probabilità, la @sec:omeas-link-p1 dà a P1 e ai volumi di probabilità successivi la loro legge uniforme e le loro distribuzioni sulla retta.

## Altri libri

[@folland1999, Capitolo 1] segue l'ordine di questo capitolo. Passa dalle misure esterne e dal criterio di Carathéodory alle premisure, alla loro estensione e alle misure di Lebesgue-Stieltjes. [@steinshakarchi2005, Capitolo 1] costruisce la misura di Lebesgue su $\mathbb{R}^n$ direttamente dalla misura esterna con i cubi. [@steinshakarchi2005, Capitolo 6] tratta il criterio astratto di Carathéodory, le misure esterne metriche e il teorema di estensione. [@tao2011, Capitolo 1] parte dalla misura elementare e di Jordan, come nella @sec:omeas-rn, e arriva alla misura di Lebesgue attraverso la misura esterna.

In Mathlib, una misura esterna è `MeasureTheory.OuterMeasure`, i suoi insiemi misurabili sono `MeasureTheory.OuterMeasure.caratheodory`, e `MeasureTheory.OuterMeasure.toMeasure` è il @thm:omeas-caratheodory. La misura di Lebesgue su $\mathbb{R}$ è `volume`, con `Real.volume_Icc` per gli intervalli, e `StieltjesFunction.measure` è la misura $\mu_F$ [@mathlib2026].
