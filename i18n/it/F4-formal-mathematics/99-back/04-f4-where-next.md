---
title: Dove andare adesso
source: content/F4-formal-mathematics/99-back/04-f4-where-next.md
source_hash: "28602f36"
translator: agent
reviewed_by: ""
---

Ora sai esporre la matematica in Lean in modo che il kernel la verifichi, trovare ciò che Mathlib già contiene, dimostrare i passaggi intermedi e leggere una vasta libreria e i suoi strumenti. Hai formalizzato un capitolo di A1 dalle definizioni fino al teorema rango-nullità. Queste competenze aprono tre strade.

## F7 Teoria dei tipi

Questo libro ha usato le regole di Lean come le incontra un utente. F7 le espone come sistemi formali: il lambda calcolo, la corrispondenza di Curry e Howard, il Sistema F e il calcolo delle costruzioni induttive con i suoi universi. Dimostra le proprietà di questi sistemi che questo libro ha dato per buone, come la normalizzazione, e studia la metateoria del kernel del Capitolo 3. F7 richiede anche F2 Logica.

## F24 Formalizzazione su larga scala

Il Capitolo 10 ha descritto i grandi progetti degli ultimi vent'anni, e il Capitolo 11 la libreria di questo manuale. F24 prosegue entrambi. Insegna come progettare definizioni che si estendono a una libreria di milioni di righe e come pianificare con un blueprint. Spiega anche che cosa hanno insegnato il Liquid Tensor Experiment, il progetto PFR e il progetto FLT.

## Il Lean di ogni volume

Ogni volume successivo di questo manuale ha legami con Lean: un enunciato del testo è legato a una dichiarazione di math3-lean. Leggi il Lean dei volumi che studi ed esegui gli esercizi con `lean=true` in un checkout di math3-lean, come nella Sezione 11.5. A3 Gruppi e A4 Anelli usano la gerarchia algebrica del Capitolo 4. A2 Algebra lineare avanzata continua il Capitolo 9, con lo spazio quoziente della sua seconda dimostrazione.

## In seguito

Prendi un capitolo di un volume che conosci e formalizzalo come nel Capitolo 9. Pianifica gli enunciati, scrivili con `sorry`, confronta ogni enunciato con il libro e poi dimostrali. Quando un fatto che ti serve manca in Mathlib, dimostralo nella sua forma più generale e proponilo a Mathlib con una piccola pull request, come nella Sezione 10.6. La chat Zulip di Lean è il posto dove fare domande e trovare un progetto che ha bisogno di aiuto.
