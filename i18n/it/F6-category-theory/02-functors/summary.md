---
title: Riepilogo
source: content/F6-category-theory/02-functors/summary.md
source_hash: "d3a1fd5c"
translator: agent
reviewed_by: ""
---

- Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ manda oggetti in oggetti e morfismi in morfismi, e conserva sorgenti, destinazioni, identità e composti (@def:fnt-functor). I funtori dimenticanti, i funtori liberi, l'abelianizzazione, le componenti connesse per cammini $\pi_0$, l'insieme delle parti e le applicazioni monotone sono funtori. Un funtore manda isomorfismi in isomorfismi (@prop:fnt-preserves-iso), e questo dà un modo per mostrare che due oggetti non sono isomorfi.
- Un funtore contravariante inverte le frecce; è un funtore da $\mathcal{C}^{\mathrm{op}}$ (@def:fnt-contravariant). Lo spazio duale $V^{*}$ con l'applicazione duale $T'$, la controimmagine di sottoinsiemi, gli insiemi aperti di uno spazio e l'anello $C(X, \mathbb{R})$ sono contravarianti. Ogni oggetto dà un funtore Hom covariante e uno contravariante (@def:fnt-hom-functors).
- Un funtore è fedele quando è iniettivo su ogni insieme Hom, è pieno quando è suriettivo su ogni insieme Hom, ed è pienamente fedele quando è entrambe le cose (@def:fnt-full-faithful). Una categoria concreta ha un funtore fedele verso $\mathsf{Set}$ (@def:fnt-concrete). Il funtore $\mathrm{Mat}_K \to \mathsf{Vect}_K$ è pienamente fedele (@prop:fnt-mat-vect).
- Un funtore $\mathsf{B}G \to \mathsf{Set}$ è un'azione di $G$ su un insieme (@prop:fnt-actions), e un funtore in $\mathsf{Vect}_K$ è una rappresentazione. Un funtore da una categoria piccola è un diagramma di quella forma (@ex:fnt-diagrams).
- Una trasformazione naturale $\alpha \colon F \Rightarrow G$ è una famiglia di morfismi $\alpha_X \colon F(X) \to G(X)$ i cui quadrati commutano (@def:fnt-natural). Le applicazioni quoziente $G \to G/G'$, le applicazioni $V \to V^{**}$ (@thm:fnt-double-dual) e il determinante (@prop:fnt-determinant) sono naturali. Su $\mathbb{Q}$, nessuna famiglia di isomorfismi $V \to V^{*}$ è naturale (@thm:fnt-no-natural-dual).
- Una trasformazione naturale è un isomorfismo naturale esattamente quando ogni componente è un isomorfismo (@thm:fnt-componentwise-iso).
- I funtori da una categoria piccola $\mathcal{C}$ in $\mathcal{D}$ e le trasformazioni naturali formano la categoria di funtori $[\mathcal{C}, \mathcal{D}]$, per $\mathcal{D}$ localmente piccola (@def:fnt-functor-category). I $G$-insiemi sono $[\mathsf{B}G, \mathsf{Set}]$.
- Le trasformazioni naturali si compongono anche orizzontalmente, $\beta \ast \alpha$ (@def:fnt-horizontal), e i due composti soddisfano la legge di scambio (@thm:fnt-interchange).
- Le categorie piccole e i funtori formano la categoria $\mathsf{Cat}$. Un funtore di due variabili è un funtore su una categoria prodotto, ed è determinato dai suoi funtori parziali quando questi commutano (@thm:fnt-bifunctor). Gli insiemi Hom formano un funtore $\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathsf{Set}$ (@ex:fnt-hom-bifunctor).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\pi_0(X)$ | l'insieme delle componenti connesse per cammini di uno spazio $X$ | @sec:fnt-functors |
| $\mathcal{P}(X)$ | l'insieme delle parti di un insieme, l'insieme dei suoi sottoinsiemi | @sec:fnt-functors |
| $V^{*}$ | lo spazio duale di uno spazio vettoriale | @sec:fnt-contravariant |
| $T'$ | l'applicazione duale di un'applicazione lineare | @sec:fnt-contravariant |
| $C(X, \mathbb{R})$ | l'anello delle funzioni reali continue su uno spazio $X$ | @sec:fnt-contravariant |
| $F \Rightarrow G$ | una trasformazione naturale da un funtore $F$ a un funtore $G$ | @sec:fnt-natural |
| $[\mathcal{C}, \mathcal{D}]$ | la categoria di funtori tra due categorie $\mathcal{C}$ e $\mathcal{D}$, con i funtori da $\mathcal{C}$ a $\mathcal{D}$ come oggetti | @sec:fnt-functor-categories |
| $\beta \ast \alpha$ | il composto orizzontale di due trasformazioni naturali | @sec:fnt-functor-categories |
| $\mathsf{Cat}$ | la categoria delle categorie piccole e dei funtori | @sec:fnt-cat |
