---
title: Note
source: content/N10-dynamical-systems/04-structural-stability/notes.md
source_hash: "5ab0ab94"
translator: agent
reviewed_by: ""
---

## Storia

Andronov e Pontryagin introdussero la stabilità strutturale nel 1937 con il nome di sistemi grossolani [@andronov1937]. Andronov lavorava sugli oscillatori per la radiotecnica e voleva modelli i cui ritratti fossero affidabili per un fisico. Peixoto dimostrò il teorema sulle superfici compatte orientabili nel 1962 [@peixoto1962], insieme alla densità dei campi stabili, che è il contenuto del @thm:sst-peixoto.

All'inizio Smale sperava che i sistemi di Morse-Smale fossero densi in ogni dimensione, come sulle superfici. Il suo ferro di cavallo mostrò che un diffeomorfismo stabile può avere infiniti punti periodici, e l'applicazione del gatto fornì un esempio stabile con punti periodici densi. Anosov dimostrò nel 1967 che ogni diffeomorfismo e ogni flusso iperbolico in ogni punto è strutturalmente stabile, e che i flussi geodetici in curvatura negativa sono di questo tipo [@anosov1967]. Arnold e Avez fecero dell'automorfismo del toro l'esempio classico, con il loro disegno di un gatto [@arnoldavez1968]. La rassegna di Smale del 1967 [@smale1967] tracciò il programma della dinamica iperbolica. Palis e Smale dimostrarono la stabilità dei sistemi di Morse-Smale nel 1970 [@palis1970], e Shub dimostrò che le applicazioni espandenti sono stabili nel 1969 [@shub1969].

## Dove porta

Il Capitolo 5 studia ciò che accade dove la stabilità viene meno. In una famiglia di applicazioni o di flussi, i parametri per cui il sistema non è stabile sono i valori di biforcazione, e la piega della @fig:sst-persistence è la biforcazione sella-nodo. Le applicazioni espandenti della @sec:sst-expanding sono codificate dalle loro cifre binarie, cosa che il Capitolo 8 sviluppa in dinamica simbolica. Il Capitolo 9 mostra che un ferro di cavallo vicino a un punto omoclinico trasversale è strutturalmente stabile, benché il sistema intorno non sia di Morse-Smale. La densità dei punti periodici dell'applicazione del gatto e la sua espansività ritornano nel Capitolo 10 come segni del caos.

## Altri libri

[@palis1982, Capitolo 4] dimostra che i sistemi di Morse-Smale sono strutturalmente stabili e che sulle superfici sono densi, e questo dà il teorema di Peixoto. [@guckenheimer1983, Sezione 1.7] discute la stabilità strutturale e la genericità per i flussi nel piano, con il teorema di Peixoto.

Mathlib non ha stabilità strutturale, né sistemi di Morse-Smale, né applicazioni espandenti [@mathlib2026]. Ha le matrici a elementi interi e i loro determinanti, che l'@exr:sst-lean usa per la matrice del gatto, e la circonferenza additiva `AddCircle`, sul quale vivono le applicazioni della @sec:sst-expanding.
