---
title: Note
source: content/F7-type-theory/07-dependent-types/notes.md
source_hash: "4a2079a8"
translator: agent
reviewed_by: ""
---

## Storia

I tipi dipendenti entrarono nella verifica delle dimostrazioni con Automath, il linguaggio che de Bruijn iniziò a Eindhoven nel 1967 [@debruijn1970]. Martin-Löf fece dei tipi Π e dei tipi Σ di questo capitolo il fondamento di una teoria della matematica costruttiva [@martinlof1975; @martinlof1984]. La sua prima teoria aveva un tipo di tutti i tipi, e Girard dimostrò che è incoerente [@girard1972]. La teoria del 1975 ha al suo posto una successione di universi, il piano che Lean segue.

Coquand e Huet unirono i tipi dipendenti di Automath con il quantificatore impredicativo del Sistema F nel calcolo delle costruzioni [@coquand1988]. Barendregt collocò gli otto sistemi ai vertici del λ-cubo [@barendregt1991]. Berardi e Terlouw diedero la forma generale con sort, assiomi e regole, come Barendregt riporta nella sua rassegna, che dimostra anche le proprietà del @lem:dept-pts-basic per ogni sistema di tipi puro [@barendregt1992].

La normalizzazione per valutazione iniziò con Berger e Schwichtenberg, che normalizzavano termini con tipi semplici tramite un'inversa della valutazione [@berger1991]. Coquand usò valori con chiusure e la rilettura per verificare la conversione in una teoria dei tipi dipendenti [@coquand1996], il piano del verificatore di questo capitolo. Le due modalità della verifica bidirezionale furono rese popolari dall'inferenza locale dei tipi di Pierce e Turner [@pierce2000]. Dunfield e Krishnaswami fanno una rassegna del metodo, con la sua correttezza e la sua completezza [@dunfield2021].

## Dove porta questo capitolo

Il Capitolo 8 aggiunge tipi induttivi come `Nat` e `Vec`, e il Capitolo 9 li unisce al calcolo delle costruzioni. Il Capitolo 10 studia gli universi di Lean, il Capitolo 11 il tipo identità, e il Capitolo 12 il kernel di Lean e la sua uguaglianza definizionale.

## Altri libri

[@nederpelt2014] sale il λ-cubo un vertice alla volta, con derivazioni per esteso. [@barendregt1992] dimostra per esteso la teoria dei sistemi di tipi puri.
