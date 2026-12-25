---
title: Note
source: content/G2-classical-geometry/09-projective-maps/notes.md
source_hash: "d69f9895"
translator: agent
reviewed_by: ""
---

## Storia

Girard Desargues studiò le coniche come immagini di una circonferenza mediante proiezione centrale, in un breve trattato del 1639 [@field1987]. Blaise Pascal lo lesse e nel 1640, a sedici anni, stampò un saggio di una pagina sulle coniche con il teorema dell'esagono [@pascal1640]. Charles Julien Brianchon dimostrò il teorema duale nel 1806 con poli e polari [@brianchon1806]. Jean-Victor Poncelet scrisse il suo trattato sulle proprietà proiettive delle figure come prigioniero di guerra in Russia, e lo stampò nel 1822 [@poncelet1822]. Fece della proiezione centrale e della reciprocità polare gli strumenti principali della geometria.

August Ferdinand Möbius diede le coordinate omogenee nel suo calcolo baricentrico del 1827, e con esse il birapporto e le trasformazioni proiettive del piano [@mobius1827]. Jakob Steiner costruì le coniche da fasci proiettivi nel 1832 (@thm:pmap-steiner) [@steiner1832]. Karl Georg Christian von Staudt eliminò le ultime nozioni metriche nel 1847: definì le proiettività mediante quaterne armoniche e costruì le coordinate solo dall'incidenza [@staudt1847]. Emil Artin diede l'esposizione moderna del teorema fondamentale, con applicazioni semilineari su un anello a divisione qualsiasi [@artin1957].

## Dove porta questo capitolo

Il Capitolo 10 costruisce il piano iperbolico a partire da una forma di segnatura $(2, 1)$. Il Capitolo 12 lo inserisce dentro una conica di $\mathbb{RP}^2$, come modello di Klein. Lì le rette sono corde, le isometrie sono le trasformazioni proiettive che lasciano invariata la conica, e la distanza è la metà del logaritmo di un birapporto. Il Capitolo 11 usa il birapporto di quattro numeri complessi, che è il birapporto di $\mathbf{P}^1(\mathbb{C})$. La trasformazione proiettiva di quattro punti dell'@alg:pmap-four-points è l'omografia della visione artificiale, che raddrizza le fotografie e le unisce in panorami.

## Altri libri

Richter-Gebert tratta la geometria proiettiva con determinanti e birapporti come strumenti principali, e dà molte dimostrazioni per calcolo del tipo usato qui [@richtergebert2011]. Stillwell tratta le trasformazioni proiettive e il birapporto in un breve corso sulle quattro vie per la geometria [@stillwell2005]. Coxeter e Greitzer presentano i teoremi classici con figure nei Capitoli 3 e 6 [@coxeter1967].

Mathlib ha `Projectivization.map`, l'applicazione tra spazi proiettivi data da un'applicazione semilineare iniettiva. Il gruppo $\mathrm{PGL}_n(R)$ è `Matrix.ProjGenLinGroup`, e `PGL.mk_smul_mk` ne dà l'azione su $\mathbf{P}(K^n)$ per un campo $K$. L'istanza `generalLinearGroup_is_two_pretransitive` afferma che l'azione porta due punti distinti qualsiasi in altri due qualsiasi. In Mathlib non abbiamo trovato né il birapporto, né una conica proiettiva, né l'enunciato del teorema di Pascal [@mathlib2026].
