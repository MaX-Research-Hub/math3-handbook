---
title: La teoria delle categorie in Mathlib
source: content/F6-category-theory/13-mathlib/index.md
source_hash: "8002aafc"
translator: agent
reviewed_by: ""
---

Mathlib, la biblioteca matematica dell'assistente di dimostrazione Lean, contiene un'ampia biblioteca di teoria delle categorie. Definisce categorie, funtori, trasformazioni naturali, limiti, aggiunzioni, monadi, categorie abeliane, categorie monoidali, estensioni di Kan e fasci. Ogni capitolo di questo libro ha lì le proprie definizioni, e la @fig:ctml-map mostra dove. Le definizioni coincidono con quelle del libro nella sostanza, ma differiscono nella forma. Lean scrive i composti nell'ordine delle frecce, tiene traccia dei livelli di universo e racchiude un gruppo con le sue operazioni in un unico oggetto di una categoria.

::: figure fig:ctml-map {fig=f6-ctml-map width=0.95}
Ogni capitolo del libro accanto ai file e alle cartelle di Mathlib che contengono le sue definizioni principali. I percorsi sono relativi alla cartella Mathlib/CategoryTheory, tranne per il Capitolo 12, i cui fasci su uno spazio si trovano in Mathlib/Topology/Sheaves. Un percorso che termina con una barra obliqua è una cartella. I Capitoli 5 e 8-12 riempiono ciascuno una o due cartelle, mentre ogni altro capitolo rientra in uno o due file.
:::

Il capitolo esplora questa biblioteca. Mostra come Mathlib enuncia le definizioni dei Capitoli 1-12 e come ne dimostra gli assiomi con l'automazione. Mostra anche come trovare un nome nella biblioteca. L'ultima sezione costruisce un piccolo progetto: la categoria di un insieme parzialmente ordinato finito, un'applicazione monotona come funtore e una connessione di Galois come aggiunzione.

Ogni nome di Mathlib usato nel capitolo è stato verificato sulla versione di Mathlib fissata dal libro, Mathlib v4.36.0 al commit `fc4f59e5` [@mathlib2026]. I nomi in Mathlib cambiano da versione a versione, quindi una versione successiva potrebbe rinominarne alcuni.

## Obiettivi

Dopo questo capitolo sei in grado di:

- leggere la classe `Category` e i suoi livelli di universo, e le notazioni `⟶`, `≫` e `𝟙`;
- usare in Lean le categorie di un universo di tipi, di un preordine, di un monoide e la categoria opposta;
- lavorare con categorie incapsulate come `GrpCat`, `RingCat` e `TopCat`, e con i loro morfismi;
- definire funtori e trasformazioni naturali, e lasciare che l'automazione dimostri i loro assiomi;
- distinguere il dato `IsLimit` dalla proposizione `HasLimit`, e usare `limit.lift` e `limit.hom_ext`;
- enunciare aggiunzioni, l'aggiunzione del gruppo libero e il lemma di Yoneda in Lean;
- trovare un nome nella biblioteca con `#check` e `exact?`;
- trasformare una connessione di Galois tra insiemi parzialmente ordinati finiti in un'aggiunzione e verificare le sue identità triangolari.

## Prerequisiti

Il capitolo usa [[universe-level|livelli di universo]] e il tipo `Type u` di F3 (@def:stl-universe-level), con l'interpretazione di Lean data in F1. Usa [[category|categorie]] e [[opposite-category|categorie opposte]] (@def:cat-category, @def:cat-opposite), e [[functor|funtori]] e [[natural-transformation|trasformazioni naturali]] (@def:fnt-functor, @def:fnt-natural). Usa anche il [[yoneda-lemma|lemma di Yoneda]] (@thm:yon-lemma) e i limiti (@def:lim-limit). Dai Capitoli 6 e 7 usa [[adjunction|aggiunzioni]] e [[galois-connection|connessioni di Galois]] (@def:adj-adjunction, @def:adj-galois), e il teorema generale del funtore aggiunto (@thm:aft-general).
