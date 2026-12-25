---
title: Note
source: content/F7-type-theory/11-identity-types/notes.md
source_hash: "15e20f76"
translator: agent
reviewed_by: ""
---

## Storia

Martin-Löf presentò il tipo identità con il suo eliminatore nella sua teoria dei tipi predittiva del 1973 [@martinlof1975]. Le lezioni del 1980 usavano la forma estensionale, con la regola che trasforma una dimostrazione di un'equazione in un'uguaglianza definizionale [@martinlof1984]. Streicher enunciò l'assioma K nella sua tesi di abilitazione del 1993. Hofmann e Streicher costruirono il modello dei gruppoidi e mostrarono così che UIP non segue dalle regole intensionali [@hofmann1998]. La tesi di Hofmann studiò quanta parte della teoria dei tipi estensionale si possa ritrovare in quella intensionale [@hofmann1997]. Hedberg dimostrò UIP per i tipi con uguaglianza decidibile [@hedberg1998].

Awodey e Warren lessero i tipi identità nella teoria dell'omotopia delle categorie modello [@awodey2009]. Lumsdaine e, in modo indipendente, van den Berg e Garner dimostrarono che ogni tipo è un ∞-gruppoide debole [@lumsdaine2010; @vandenberg2011]. Voevodsky propose l'assioma di univalenza e costruì il modello negli insiemi simpliciali che Kapulkin e Lumsdaine misero per iscritto [@kapulkin2021]. L'anno tematico sui fondamenti univalenti all'Institute for Advanced Study nel 2012 e 2013 produsse il libro HoTT [@hottbook2013]. Cohen, Coquand, Huber e Mörtberg presentarono la teoria dei tipi cubica, in cui l'univalenza è un teorema [@cohen2018]. Ahrens, Kapulkin e Shulman costruirono la teoria delle categorie univalenti [@ahrens2015].

## Dove porta questo capitolo

Il Capitolo 12 legge i tre assiomi di Lean, `propext`, `Quot.sound` e `Classical.choice`. `#print axioms` elenca tutti e tre per il teorema della Sezione 11.7, benché la dimostrazione non ne usi nessuno. F11 parte dal tipo identità, dagli h-livelli e dall'assioma di univalenza di questo capitolo, e aggiunge i tipi induttivi superiori. La parte su Lean di questo capitolo si basa su due regole del Capitolo 10: quella che permette di eliminare `Eq` da `Prop` in ogni sort, e l'irrilevanza delle dimostrazioni, che dà UIP.

## Altri libri

[@hottbook2013] è il testo di riferimento: il suo Capitolo 1 presenta le regole e l'induzione sui cammini, il Capitolo 2 la struttura di gruppoide e il trasporto, e il Capitolo 4 le definizioni di equivalenza. [@martinlof1984] presenta le regole nella forma estensionale, e [@hofmann1997] confronta le teorie intensionale ed estensionale.
