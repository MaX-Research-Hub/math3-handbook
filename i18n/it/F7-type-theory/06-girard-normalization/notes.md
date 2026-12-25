---
title: Note
source: content/F7-type-theory/06-girard-normalization/notes.md
source_hash: "b1dc263f"
translator: agent
reviewed_by: ""
---

## Storia

Tait introdusse la riducibilità nel 1967 per dimostrare che i termini del sistema T di Gödel sono normalizzanti [@tait1967], con il metodo del Capitolo 2. Girard lo estese al Sistema F in una comunicazione al Secondo Simposio Scandinavo di Logica, pubblicata nel 1971 [@girard1971]. Lì definì i candidati di riducibilità, lesse $\forall X$ come un'intersezione su tutti i candidati e usò il risultato per dimostrare l'eliminazione del taglio nell'aritmetica del secondo ordine. Lo stesso articolo estendeva l'interpretazione di Gödel all'aritmetica del secondo ordine, come dice il titolo. La sua tesi del 1972 estese il metodo al Sistema F$\omega$, diede per esteso l'interpretazione dell'aritmetica del secondo ordine nel Sistema F alla base del @thm:girsn-unprovable e caratterizzò le funzioni definite dai termini [@girard1972].

La funzione della @prop:girsn-ackermann risale alla funzione di Ackermann di tre argomenti [@ackermann1928]. La forma a due argomenti della @def:prec-ackermann proviene da Péter e Robinson [@peter1935; @robinson1948].

Gallier confrontò le condizioni che diversi autori impongono ai candidati, per il Sistema F e le sue estensioni [@gallier1990]. L'@exr:girsn-gallier1990 segue uno di questi confronti, con gli insiemi saturi.

## Dove porta questo capitolo

Il Capitolo 7 enuncia la normalizzazione forte del calcolo delle costruzioni, le cui dimostrazioni estendono i candidati di questo capitolo. Il Capitolo 10 torna all'impredicatività di `Prop`, che rese possibili le definizioni della @sec:girsn-lean. Il Capitolo 13 colloca il teorema di Girard tra i risultati che misurano la forza di una teoria dei tipi attraverso l'aritmetica che la dimostra coerente.

## Altri libri

[@girard1989] dà la dimostrazione di questo capitolo nella forma originale di Girard, con le condizioni CR1, CR2 e CR3. Contiene anche una traccia del teorema di rappresentazione. [@gallier1990] è un'ampia rassegna delle varianti del metodo per il Sistema F e le sue estensioni.
