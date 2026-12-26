---
title: Note
source: content/A5-galois-theory/06-galois-fundamental-theorem/notes.md
source_hash: "06d0bb04"
translator: agent
reviewed_by: ""
---

## Storia

Galois scrisse la memoria che contiene questo teorema nel 1830 e nel 1831, e fu pubblicata nel 1846, quattordici anni dopo la sua morte [@galois1846]. Lavorò con il gruppo di un'equazione come insieme di permutazioni delle sue radici, le permutazioni ammissibili dell'@exr:ftgt-galois1846. La sua prima proposizione afferma che una funzione razionale delle radici il cui valore non cambia sotto il gruppo appartiene al campo base, e viceversa. Questa è la condizione (d) del @thm:ftgt-galois-equiv. La sua aggiunta di una radice di un'equazione ausiliaria, e il modo in cui il gruppo si riduce a un sottogruppo, costituiscono la prima metà del @thm:ftgt-fundamental. Non aveva né campi né gruppi quoziente, e non enunciò la corrispondenza come una biiezione.

Dedekind riformulò la teoria nel linguaggio dei campi e dei loro automorfismi. Il suo Supplemento XI alle lezioni di Dirichlet sulla teoria dei numeri [@dedekind1894] tratta il gruppo di un campo normale su un sottocampo come un gruppo di applicazioni. Dimostra anche l'indipendenza di omomorfismi di campi distinti, che è il @thm:ftgt-dedekind. Le lezioni di Artin a Notre Dame [@artin1944] diedero la forma di questo capitolo. Artin partì da un gruppo finito di automorfismi, dimostrò $[L : L^H] = \lvert H\rvert$ con l'algebra lineare (@thm:ftgt-artin) e derivò la corrispondenza senza usare l'elemento primitivo. La dimostrazione del teorema fondamentale dell'algebra nella @sec:ftgt-consequences, mediante il teorema di Sylow e l'assenza di estensioni quadratiche di $\mathbb{C}$, è dovuta anch'essa ad Artin.

Kleiner [@kleiner2007] segue il passaggio da Lagrange e Galois a Dedekind e Artin, e Tignol [@tignol2016] legge in dettaglio la memoria di Galois, con le dimostrazioni delle sue proposizioni in termini moderni.

## Dove porta questo capitolo

Il Capitolo 7 applica la corrispondenza ai campi ciclotomici. $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$, e i sottocampi di $\mathbb{Q}(\zeta_7)$ nella @fig:ftgt-zeta7-preview sono il primo caso. Il Capitolo 8 usa il @thm:ftgt-dedekind per dimostrare che un'estensione ciclica di un campo con sufficienti radici dell'unità è generata da un radicale. Poi combina questo fatto con il punto 3 del @thm:ftgt-fundamental per dimostrare il criterio di Galois per la risolubilità per radicali, e il Capitolo 9 applica il criterio all'equazione di quinto grado. Il Capitolo 10 calcola il gruppo di un dato polinomio come gruppo di permutazioni delle sue radici, partendo dalla @prop:ftgt-transitive.

Il pacchetto `galois` trova il reticolo dei sottogruppi di un piccolo gruppo di permutazioni e un generatore di ciascun campo fisso mediante somme orbitali. In Mathlib [@mathlib2026], gli automorfismi di $L/K$ sono `L ≃ₐ[K] L`, costruiti su `AlgEquiv`, e il gruppo di un polinomio è `Polynomial.Gal`, che agisce fedelmente sulle radici tramite `Polynomial.Gal.galActionHom_injective`. L'azione è transitiva per un polinomio irriducibile per `Polynomial.Gal.galAction_isPretransitive`. I campi fissi sono `IntermediateField.fixedField`, e il @thm:ftgt-dedekind è `linearIndependent_monoidHom`. Il @thm:ftgt-artin è `FixedPoints.finrank_eq_card`. Le estensioni di Galois sono la classe `IsGalois`, e `IsGalois.tfae` elenca le condizioni equivalenti del @thm:ftgt-galois-equiv. La corrispondenza del @thm:ftgt-fundamental è `IsGalois.intermediateFieldEquivSubgroup`, con le due leggi inverse `IsGalois.fixedField_fixingSubgroup` e `IntermediateField.fixingSubgroup_fixedField`, l'indice `IntermediateField.finrank_eq_fixingSubgroup_index`, e il quoziente `IsGalois.normalAutEquivQuotient`. Il teorema fondamentale dell'algebra è `Complex.isAlgClosed`, dimostrato in Mathlib mediante analisi.

## Altri libri

[@dummitfoote2004, Sezione 14.1] definisce il gruppo degli automorfismi di un'estensione e i campi fissi. La Sezione 14.2 dimostra il teorema fondamentale con $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}(\sqrt[3]{2}, \omega)$ e il campo di spezzamento di $x^4 - 2$ come esempi. La Sezione 14.4 aggiunge le estensioni composte, e la Sezione 14.6 calcola i gruppi dei polinomi di terzo e quarto grado.
