---
title: Note
source: content/G6-riemann-surfaces/10-fuchsian-groups/notes.md
source_hash: "baedc5c6"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré chiamò questi gruppi fuchsiani in onore di Lazarus Fuchs, il cui lavoro sulle equazioni differenziali lo aveva portato a studiarli. Il suo lungo articolo del 1882 [@poincare1882] li studia come gruppi di moti del piano iperbolico e contiene il teorema sui poligoni. Klein aveva già incontrato prima un gruppo di questo tipo. Il suo articolo sulle trasformazioni di ordine sette [@klein1879] ottiene la superficie di genere $3$ con $168$ automorfismi da $336$ triangoli. Fricke e Klein scrissero un trattato in due volumi sull'argomento. Il primo [@frickeklein1897] contiene la geometria dei gruppi, i poligoni canonici e i loro parametri.

Siegel [@siegel1945] dimostrò nel 1945 che $\frac{\pi}{21}$ è l'area minima. Osservò che il suo calcolo è simile a quello per la maggiorazione di Hurwitz, come nella Sezione 10.5.

Il conteggio $3g - 3$ è dovuto a Riemann. Teichmüller [@teichmuller1940] lo trasformò in un teorema su uno spazio di superfici marcate. La rassegna [@acampo2016] segue questa storia. Il testo di Fenchel e Nielsen [@fenchelnielsen2003] fu citato per decenni prima di essere pubblicato nel 2003.

## Dove porta

T7 studia le forme modulari di tutti i pesi e i loro operatori di Hecke, sulle curve della Sezione 10.6. G31 sostituisce il semipiano con lo spazio iperbolico di dimensione $3$, dove i gruppi discreti sono i gruppi kleiniani. G15 studia varietà complesse di dimensione superiore.

Due dimostrazioni in questo capitolo meritano un commento. La dimostrazione del teorema di Poincaré incolla copie del poligono con un gruppo astratto, e così dà insieme le relazioni del gruppo. Per i poligoni con vertici all'infinito serve una condizione in più, e quel caso è solo enunciato. La dimostrazione che $j$ separa le orbite usa l'equazione differenziale di $\wp$ al posto di un integrale di bordo.

In Mathlib [@mathlib2026] abbiamo trovato il dominio modulare `ModularGroup.fd` con il teorema `ModularGroup.exists_smul_mem_fd`, i gruppi `CongruenceSubgroup.Gamma0` e `CongruenceSubgroup.Gamma`, una nozione generale di dominio fondamentale `MeasureTheory.IsFundamentalDomain`, e `ModularForm` e `CuspForm`. Non abbiamo trovato i domini di Dirichlet, il teorema del poligono di Poincaré, la formula dell'area o la formula del genere.

## Altri libri

Katok [@katok1992] è un breve corso sui gruppi fuchsiani, e Beardon [@beardon1983] è un corso più esteso sui gruppi discreti di applicazioni di Möbius. Diamond e Shurman [@diamond2005] trattano le curve modulari e le forme modulari. La raccolta [@levy1999] riguarda la quartica di Klein.
