---
title: Note
source: content/F7-type-theory/04-cut-elimination/notes.md
source_hash: "d0f657e7"
translator: agent
reviewed_by: ""
---

## Storia

Gentzen introdusse i calcoli dei sequenti LJ e LK nella sua tesi, pubblicata in due parti nel 1935 [@gentzen1935; @gentzen1935b]. La prima parte presenta i calcoli e l'Hauptsatz per la logica del primo ordine, con la regola del mix dell'@exr:cutel-gentzen1935. La seconda parte trae le conseguenze: un metodo decisionale per la logica proposizionale intuizionistica, un Hauptsatz raffinato, la coerenza dell'aritmetica senza induzione e l'equivalenza tra i calcoli dei sequenti e la deduzione naturale. Il suo obiettivo era una dimostrazione della coerenza dell'aritmetica, che diede nel 1936.

I calcoli senza regole strutturali vengono dopo. Ketonen scoprì nel 1944 che le regole della logica classica si possono rendere invertibili, e Kleene, nel suo libro del 1952, diede i calcoli G3 in cui indebolimento e contrazione sono incorporati nelle regole [@kleene1952]. Troelstra e Schwichtenberg chiamarono le forme usate qui G3ip e G3cp e dimostrarono per esse l'ammissibilità con conservazione dell'altezza [@troelstra2000]. Craig dimostrò il suo teorema di interpolazione per la logica del primo ordine nel 1957 [@craig1957]. Maehara diede la dimostrazione a partire da derivazioni senza tagli dividendo in due il lato sinistro, e Schütte la estese alla logica intuizionistica.

La ricerca in LJ entra in ciclo, e in tre trovarono il rimedio della @sec:cutel-g4ip. Vorob'ev descrisse un calcolo di questo tipo negli anni cinquanta. Dyckhoff diede G4ip, chiamato LJT nel suo articolo, con la dimostrazione che ogni ricerca termina [@dyckhoff1992]. Hudelmaier usò un calcolo dello stesso tipo per una procedura decisionale in spazio $O(n \log n)$ [@hudelmaier1993].

## Dove porta questo capitolo

Il Capitolo 5 aggiunge quantificatori sui tipi, e il suo Sistema F è la logica proposizionale del secondo ordine; un calcolo dei sequenti per esso non gode più della proprietà della sottoformula, poiché un'istanza di $\forall X.A$ può essere una qualsiasi formula. F13, Teoria della dimostrazione, riprende il calcolo dei sequenti per la logica del primo ordine e per l'aritmetica: l'eliminazione del taglio con le sue stime, che sono torri di esponenziali, e la dimostrazione di coerenza di Gentzen per l'aritmetica. Il Capitolo 12 ritorna a Lean, e distingue che cosa possono fare le sue tattiche, come `itauto`, da che cosa fa solo il kernel.

## Altri libri

[@troelstra2000] è il riferimento standard sui calcoli dei sequenti: tratta LJ, LK e G4ip con tutte le varianti delle regole, l'eliminazione del taglio con le stime e l'interpolazione. [@negri2001] costruisce tutto sui calcoli G3 di questo capitolo, usando l'ammissibilità con conservazione dell'altezza come strumento principale, e li estende a teorie date da regole. [@sorensen2006] contiene un capitolo sul calcolo dei sequenti e sul suo legame con la deduzione naturale e i termini di prova, vicino alla @sec:cutel-translation.
