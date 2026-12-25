---
title: "Collegamento: equivalenza di categorie"
source: content/F7-type-theory/11-identity-types/08-idty-link-f6.md
source_hash: "81c7e2cd"
translator: agent
reviewed_by: ""
---

Questa sezione si collega a F6. Legge il modello dei gruppoidi e l'assioma di univalenza nel linguaggio delle categorie ed enuncia la forma che l'univalenza assume per le categorie. I capitoli successivi non ne dipendono.

## Categorie equivalenti {#sec:idty-f6-link link=F6}

Il modello dei gruppoidi della Sezione 11.4 interpreta un tipo come un [[groupoid|gruppoide]], una categoria in cui ogni morfismo è un isomorfismo. Il suo universo vicino a $\mathrm{Bool}$ è il gruppoide degli insiemi con due elementi e delle biiezioni. F6 dava un'[[equivalence-of-categories|equivalenza di categorie]] tra questo gruppoide e la categoria con un solo oggetto i cui morfismi sono le due permutazioni di due elementi (@def:eqv-equivalence, @ex:eqv-bijections). Un'equivalenza conserva gli oggetti a meno di isomorfismo e i morfismi in modo esatto, quindi i due cappi in $\mathrm{Bool}$ nella @fig:idty-groupoid-model sono le due permutazioni.

In teoria degli insiemi due categorie equivalenti sono raramente uguali, e un enunciato sulle categorie che cambia passando a una categoria equivalente si considera mal posto. I fondamenti univalenti trasformano questa pratica in un teorema. Nella teoria omotopica dei tipi una categoria ha un tipo di oggetti e un insieme di morfismi tra due oggetti qualsiasi. È univalente quando, per due oggetti qualsiasi $a$ e $b$, l'applicazione da $\mathrm{Id}(a, b)$ agli isomorfismi da $a$ a $b$, definita per induzione sui cammini come $\mathrm{idtoeqv}$, è un'equivalenza. Ahrens, Kapulkin e Shulman dimostrarono che per categorie univalenti $\mathcal{C}$ e $\mathcal{D}$, l'applicazione da $\mathrm{Id}(\mathcal{C}, \mathcal{D})$ alle equivalenze di categorie da $\mathcal{C}$ a $\mathcal{D}$ è un'equivalenza di tipi [@ahrens2015; @hottbook2013, Capitolo 9]. Quindi categorie univalenti equivalenti sono uguali, e ogni costruzione sulle categorie rispetta l'equivalenza, per trasporto. Lo stesso articolo dà a ogni categoria un completamento univalente, il completamento di Rezk, con un funtore verso il completamento che è pienamente fedele e suriettivo sugli oggetti a meno di isomorfismo.
