---
title: Note
source: content/A9-lie-algebras/11-highest-weight-modules/notes.md
source_hash: "8ad419b1"
translator: agent
reviewed_by: ""
---

## Storia

Élie Cartan nel 1913 classificò i moduli irriducibili di dimensione finita delle algebre di Lie semplici su $\mathbb{C}$ mediante i loro pesi massimi. Costruì i moduli dei pesi fondamentali caso per caso e trovò gli altri all'interno di prodotti tensoriali. Una costruzione algebrica che tratta tutti i tipi contemporaneamente usa l'algebra inviluppante. Harish-Chandra la pubblicò nel 1951 [@harishchandra1951]. Prende il quoziente di $U(\mathfrak{g})$ per un ideale sinistro, come nell'@exr:hwm-harish-chandra.

I moduli $M(\lambda)$ prendono il nome dalla tesi di Daya-Nand Verma, che ne annunciò i risultati nel 1968 [@verma1968]. Verma dimostrò che ogni omomorfismo non nullo fra due di essi è iniettivo (@prop:hwm-verma-injective) e trovò molti omomorfismi di questo tipo. Bernstein, Gelfand e Gelfand mostrarono nel 1971 che non ce ne sono altri [@bernstein1971]. La formula di Kostant del 1959 per le molteplicità in $L(\lambda)$ usa la funzione $p$ della @def:hwm-partition-function.

## Dove porta questo capitolo

I moduli di dimensione finita sono ora noti per nome, ma abbiamo trovato le loro dimensioni solo in casi piccoli. Il Capitolo 12 dimostra le formule di Weyl, Freudenthal e Kostant per i caratteri, le dimensioni e le molteplicità.

I pesi dominanti etichettano inoltre le rappresentazioni irriducibili dei gruppi di Lie compatti. Il modulo spin di $\mathfrak{so}_5$ nell'@ex:hwm-b2 è una rappresentazione del rivestimento doppio di $SO(5)$.

In Mathlib [@mathlib2026] la struttura `LieModule.Weight` contiene una funzione su un'algebra di Lie nilpotente $H$ con uno spazio di peso generalizzato non nullo in un dato modulo. L'istanza `LieModule.Weight.instFinite` afferma che un modulo noetheriano senza torsione ha un numero finito di pesi. Il teorema `LieModule.iSupIndep_genWeightSpace` è l'indipendenza che usa l'@exr:hwm-lean. Nella versione che questo libro usa, non abbiamo trovato né il reticolo dei pesi di un'algebra di Lie semisemplice, né i moduli di Verma, né il teorema del peso massimo.

## Altri libri

Humphreys [@humphreys1972] costruisce $L(\lambda)$ come quoziente di un modulo di Verma e dimostra il teorema del peso massimo come facciamo noi. Carter [@carter2005] dà una dimostrazione simile e descrive i moduli fondamentali delle algebre semplici un tipo alla volta. Le note del corso di Etingof [@etingof2024] trattano l'argomento insieme ai gruppi di Lie. Il libro [@humphreys2008] riguarda la categoria dei moduli che contiene i moduli di Verma e i loro quozienti. Kac [@kac1990] tratta i moduli di peso massimo su algebre di dimensione infinita, per le quali solo una parte di questo capitolo resta valida.
