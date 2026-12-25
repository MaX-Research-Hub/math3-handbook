---
title: Note
source: content/F7-type-theory/08-inductive-types/notes.md
source_hash: "b1852052"
translator: agent
reviewed_by: ""
---

## Storia

Gödel definì il sistema T nel 1958, nell'articolo in cui diede la sua interpretazione «Dialectica» dell'aritmetica [@godel1958]. Tait dimostrò che i suoi termini sono normalizzanti, con il metodo del Capitolo 2 [@tait1967]. Martin-Löf enunciò le regole di ciascun tipo della sua teoria come formazione, introduzione, eliminazione e uguaglianza, e aggiunse i tipi W degli alberi ben fondati [@martinlof1984].

Coquand e Paulin aggiunsero i tipi induttivi al calcolo delle costruzioni e mostrarono che un costruttore positivo ma non strettamente positivo porta lì a una contraddizione [@coquand1990]. Paulin-Mohring espose le regole delle definizioni induttive in Coq, con parametri, il ricursore e le restrizioni all'eliminazione da `Prop` [@paulinmohring1993]. Dybjer diede uno schema per famiglie induttive con indici, con le relative regole di eliminazione e uguaglianza [@dybjer1994]. Mendler aggiunse tipi induttivi al λ-calcolo del secondo ordine, con condizioni di positività sui tipi [@mendler1991]. Lean 4 verifica le dichiarazioni induttive nel suo kernel secondo le regole di questo capitolo e traduce le definizioni ricorsive nei ricursori [@demoura2021].

## Dove porta questo capitolo

Il Capitolo 9 colloca le dichiarazioni di questo capitolo nelle regole del calcolo delle costruzioni induttive, riduce i tipi annidati e mutui a tipi ordinari e mette i ricursori di Lean accanto ai punti fissi con guardia di Coq. Il Capitolo 10 spiega quali proposizioni induttive si possono eliminare in `Type`, la regola alla base di `Acc`. Il Capitolo 11 legge l'uguaglianza come famiglia induttiva e torna all'estensionalità funzionale e ai tipi W, e il Capitolo 12 dimostra `funext` dai quozienti del kernel.

## Altri libri

[@martinlof1984] dà le regole dei tipi W e degli altri tipi della teoria. [@girard1989] tratta il sistema T, la sua normalizzazione e le funzioni che definisce, accanto al Sistema F.
