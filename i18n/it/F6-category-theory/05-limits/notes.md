---
title: Note
source: content/F6-category-theory/05-limits/notes.md
source_hash: "a1ead06a"
translator: agent
reviewed_by: ""
---

## Storia

I limiti sono giunti nella teoria delle categorie dalla topologia. Eilenberg e Steenrod costruirono l'omologia di Čech di uno spazio come limite inverso dei gruppi di omologia dei nervi delle sue ricoprimenti aperte finite. Diedero anche un trattamento sistematico dei limiti inversi e diretti di gruppi e di spazi [@eilenbergsteenrod1952]. Si trattava di limiti di torri e di sistemi diretti, le forme della @sec:lim-general e della @sec:lim-filtered. I numeri $p$-adici, come limite inverso degli anelli $\mathbb{Z}/p^n$, sono un esempio più antico della stessa idea.

Kan definì i limiti e i colimiti di funtori da una categoria piccola arbitraria, nell'articolo che introdusse i funtori aggiunti [@kan1958]. Descrisse il limite come un aggiunto destro dell'funtore diagonale, come nell'@exr:lim-kan, e il colimite come il suo aggiunto sinistro. Prodotti, equalizzatori, pullback e i loro duali divennero casi particolari di un'unica nozione, e il @thm:lim-products-equalizers divenne un enunciato generale. Il libro di Mac Lane fissò il linguaggio di coni, limiti e categorie complete che questo capitolo usa, e dimostra che i colimiti filtranti di insiemi commutano con i limiti finiti [@maclane1998].

## Dove porta questo capitolo

Il Capitolo 6 definisce i funtori aggiunti e dimostra che un aggiunto destro conserva i limiti e un aggiunto sinistro conserva i colimiti. Questo spiega perché l'funtore dimenticante della @prop:lim-grp-creates conserva i limiti, e spiega i fallimenti della @sec:lim-preservation. Il Capitolo 7 usa le categorie complete per costruire aggiunti: i teoremi del funtore aggiunto richiedono limiti, e il teorema di Freyd mostra che una categoria piccola completa è un preordine. Il Capitolo 9 studia nuclei e conuclei nelle categorie abeliane, dove un prodotto finito è anche un coprodotto, come nella @sec:lim-products. Il Capitolo 12 definisce un fascio mediante una condizione di equalizzatore e le sue spighe mediante i colimiti filtranti della @sec:lim-filtered. G5 calcola il gruppo fondamentale dell'unione di due insiemi aperti come pushout di gruppi, il prodotto libero amalgamato dell'@ex:lim-pushouts.

Il pacchetto `finlim` calcola limiti e colimiti di diagrammi finiti di insiemi finiti, mediante una ricerca delle famiglie compatibili e mediante union-find. Verifica la proprietà universale di un cono per forza bruta, e i suoi test verificano il @thm:lim-products-equalizers e il @thm:lim-filtered-commute su esempi piccoli.

In Mathlib [@mathlib2026] un cono sopra `F : J ⥤ C` è `CategoryTheory.Limits.Cone F`, e un cocono è `Cocone F`. Una dimostrazione che un cono è un limite è un termine di `IsLimit c`, e `IsLimit.uniqueUpToIso` è il @thm:lim-unique. La classe `HasLimit F` afferma che un limite esiste, e allora `limit F` è uno scelto. Le forme speciali hanno nomi propri: `prod X Y` e `coprod X Y`, `equalizer f g` e `coequalizer f g`, `pullback f g` e `pushout f g`. Il predicato `IsPullback` afferma che un quadrato è un quadrato di pullback, e `IsPullback.paste_horiz` è una metà della @prop:lim-pasting. Un oggetto terminale è `IsTerminal T`, con i morfismi `IsTerminal.from` e l'unicità `IsTerminal.hom_ext`. Una categoria completa ha `HasLimits C`, e `has_limits_of_hasEqualizers_and_products` è il @thm:lim-products-equalizers. La conservazione e la creazione sono le classi `PreservesLimit K F` e `CreatesLimit K F`, e `CreatesLimit` estende la riflessione dei limiti, come nella @def:lim-preserves. Una categoria filtrante è `IsFiltered J`, e il @thm:lim-filtered-commute è l'istanza `colimitLimitToLimitColimit_isIso`. Per gli spazi, `TopCat.limitCone` costruisce il limite del @thm:lim-top, e `TopCat.limit_topology` e `TopCat.colimit_topology` identificano le topologie come iniziale e finale.

## Altri libri

[@maclane1998, Capitolo III] definisce limiti e colimiti e dimostra che prodotti ed equalizzatori danno tutti i limiti, e il Capitolo IX tratta i colimiti filtranti e la loro commutazione con i limiti finiti. [@riehl2016, Capitolo 3] tratta limiti, colimiti, conservazione e creazione con molti esempi, e discute le categorie comma di spazi dell'@exr:lim-compactly-generated. [@leinster2014, Capitolo 5] è un'esposizione elementare, con gli stessi esempi negli insiemi, nei gruppi e negli spazi.
