---
title: Note
source: content/F7-type-theory/05-system-f/notes.md
source_hash: "13cf09a7"
translator: agent
reviewed_by: ""
---

## Storia

Girard definì il Sistema F nella sua tesi del 1972 [@girard1972]. Il suo obiettivo era un'interpretazione funzionale dell'aritmetica del secondo ordine, dopo quella dell'aritmetica del primo ordine data da Gödel con i termini del sistema T. Dimostrò che ogni termine è normalizzabile, per mezzo dei candidati di riducibilità del Capitolo 6, e che le funzioni sui numeri che i termini definiscono sono esattamente le funzioni che l'aritmetica del secondo ordine dimostra essere totali. La stessa tesi mostrò che un sistema dotato di un tipo di tutti i tipi è incoerente: il paradosso del Capitolo 10.

Reynolds trovò lo stesso calcolo nello stesso periodo, partendo dalla programmazione [@reynolds1974]. Voleva un programma per ogni funzione polimorfa, come nella @sec:sysf-why, e un senso preciso in cui un programma che usa un tipo astratto non dipende da come il tipo è rappresentato. La sua risposta arrivò nel 1983 con l'interpretazione relazionale e il teorema di astrazione [@reynolds1983], nella forma della @sec:sysf-parametricity. L'anno dopo dimostrò che il Sistema F non ha un modello in cui i tipi siano insiemi e la freccia sia l'insieme di tutte le funzioni [@reynolds1984], il teorema della @sec:sysf-impredicative e dell'@exr:sysf-reynolds1984. Wadler lesse il teorema di astrazione come fonte di equazioni derivabili dai tipi, sotto il titolo «Teoremi gratis!» [@wadler1989b].

L'inferenza di tipi nello stile di Curry era un problema aperto fin dagli anni Settanta. Wells dimostrò nel 1994 che la tipabilità e la verifica dei tipi sono indecidibili, e pubblicò la dimostrazione completa nel 1999 [@wells1999]. I linguaggi di programmazione limitano quindi il polimorfismo, come fa ML con i tipi di Hindley e Milner, oppure richiedono annotazioni, come fa Lean.

## Dove porta questo capitolo

Il Capitolo 6 dimostra la normalizzazione forte per il Sistema F con i candidati di riducibilità di Girard, e con essa la coerenza annunciata nella @sec:sysf-logic. Il Capitolo 7 aggiunge tipi che dipendono da termini; il Sistema F è un angolo del λ-cubo in quel capitolo. Il Capitolo 10 ritorna all'impredicatività, in `Prop` di Lean, e al paradosso di un tipo di tutti i tipi. I tipi induttivi nel Capitolo 8 sostituiscono le codifiche della @sec:sysf-encodings con tipi dotati di costruttori e ricursori.

## Altri libri

I capitoli sul Sistema F di [@girard1989] presentano le codifiche, i candidati di riducibilità e le funzioni rappresentabili, con il punto di vista di Girard sull'argomento. [@sorensen2006] tratta il Sistema F insieme alla logica del secondo ordine, nell'ambito della corrispondenza di Curry-Howard del Capitolo 3.
