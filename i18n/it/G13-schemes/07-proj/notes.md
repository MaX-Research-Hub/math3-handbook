---
title: Note
source: content/G13-schemes/07-proj/notes.md
source_hash: "2e0bcf6c"
translator: agent
reviewed_by: ""
---

## Storia

Serre lavorò con i fasci sullo spazio proiettivo su un campo algebricamente chiuso nel 1955. Nel suo articolo una funzione su $\mathbb{P}^r$ è localmente una frazione $P/Q$ di due polinomi omogenei dello stesso grado. I moduli graduati sull'anello dei polinomi danno i fasci su $\mathbb{P}^r$ [@serre1955]. Grothendieck definì lo spettro dei primi omogenei per ogni anello con una graduazione, nella Sezione 2 della seconda parte degli *Éléments* [@grothendieck1961a]. La stessa parte contiene i morfismi proiettivi (Definizione 5.5.2) e il teorema che sono propri (Teorema 5.5.3). Definisce lo scoppiamento di un sottoschema chiuso come Proj di un'algebra di Rees (Definizione 8.1.3).

Gli *Éléments* danno il nome «lemma di Chow» al Teorema 5.6.1. L'articolo di Chow del 1957 riguarda l'embedding proiettivo delle varietà omogenee [@chow1957]. Le varietà proprie che non sono proiettive furono trovate dapprima da Nagata: gli *Éléments* citano i suoi esempi nell'Osservazione 5.5.4. La varietà liscia di dimensione tre dell'@ex:prj-hironaka proviene da un articolo di Hironaka sulle deformazioni di varietà complesse [@hironaka1962].

## Dove porta

Il Capitolo 8 associa un fascio a ogni modulo graduato, e i sottoschemi chiusi diventano fasci di ideali. Il Capitolo 9 descrive i morfismi verso $\mathbb{P}^n$ mediante fibrati in rette e dimostra la proprietà universale dello scoppiamento. Il Capitolo 12 descrive come un funtore i morfismi da ogni schema verso $\mathbb{P}^n$. L'algebra di Rees si trova nel Capitolo 8 di A7. L'anello graduato $\bigoplus_n I^n/I^{n + 1}$ è definito lì e studiato nel Capitolo 9, e il polinomio di Hilbert si trova anch'esso nel Capitolo 9. L'eliminazione si trova nel Capitolo 13 di quel volume. Le varietà proiettive, l'embedding di Segre e gli scoppiamenti di punti sono nei Capitoli 2, 3 e 9 di G7.

In Mathlib [@mathlib2026] lo schema è `AlgebraicGeometry.Proj`. L'isomorfismo del @thm:prj-proj è `Proj.basicOpenIsoSpec`, e il morfismo verso $\operatorname{Spec} S_0$ è `Proj.toSpecZero`. La libreria mostra che questo morfismo è separato e che è proprio se $S_\bullet$ è un'algebra finitamente generata su $S_0$. Non vi abbiamo trovato lo scoppiamento di un sottoschema chiuso.

## Altri libri

Hartshorne costruisce Proj nel Capitolo II, Sezione 2, e mostra nella Sezione 4 che i morfismi proiettivi sono propri [@hartshorne1977]. I suoi scoppiamenti nella Sezione 7 usano fasci coerenti di ideali su schemi noetheriani. Vakil ha Proj nel Capitolo 4 e gli scoppiamenti nel Capitolo 22, e confronta spesso le diverse definizioni di «proiettivo» [@vakil2025]. Görtz e Wedhorn trattano i morfismi proiettivi nel Capitolo 13 per algebre graduate quasicoerenti su una base qualsiasi [@gortzwedhorn2010]. Eisenbud e Harris disegnano molte figure di schemi proiettivi e di scoppiamenti su $\mathbb{Z}$ [@eisenbudharris2000]. Lo Stacks project tiene distinte le denominazioni «proiettivo» e «H-proiettivo»: la seconda è la @def:prj-projective [@stacksproject2026].
