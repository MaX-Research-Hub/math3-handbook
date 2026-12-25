---
title: Riepilogo
source: content/F4-formal-mathematics/11-math3-lean/summary.md
source_hash: "83cad12c"
translator: agent
reviewed_by: ""
---

- math3-lean è un unico pacchetto Lake con una libreria per ogni volume, una libreria `Math3Core` e le librerie `Exercises` e `Solutions`. Il file `volumes.json` dà il grafo dei volumi, e un file può importare solo i volumi richiesti dal proprio volume, direttamente o tramite altri.
- Un legame del libro (la @def:m3l-tie) collega un'etichetta del manuale a una dichiarazione nel namespace `Math3` con l'attributo `@[book "label"]`. L'attributo verifica il formato `kind:slug`. Il testo menziona solo l'etichetta, quindi un cambio di nome in Lean non cambia nulla nel testo.
- `bookexport` scrive ogni legame in `book.json`, con il nome, il file, le righe, l'enunciato, gli assiomi, il tipo e lo stato. Lo stato è `sorry`, `axiom`, `proved`, `stated` o `defined`.
- `checkaxioms` accetta una dichiarazione di una libreria principale esattamente quando `#print axioms` elenca solo i tre assiomi standard (la @prop:m3l-axioms-check). Solo gli scheletri non etichettati di `Exercises` possono usare `sorry`. `checkimports` controlla gli import rispetto a `volumes.json`, e un test golden verifica `bookexport`.
- `scripts/ci.sh` esegue tutti i controlli in ordine su ogni pull request. Le librerie principali si compilano con `--wfail`, quindi un avviso, anche una deprecazione, blocca la compilazione.
- Un pin della toolchain (la @def:m3l-toolchain-pin) fissa Lean e ogni pacchetto. In math3-lean è `lean-toolchain`, il tag in `lakefile.toml` e `lake-manifest.json`. `EDITION` fissa il commit di math3-lean per il manuale.
- Lean e Mathlib escono in una nuova versione ogni mese. Un aggiornamento è una pull request a sé, e la maggior parte delle rotture deriva da lemmi rinominati: prima un alias deprecato, dopo sei mesi un nome sconosciuto. La soluzione è il nuovo nome.
- Un esercizio con `lean=true` è un enunciato di tipo `Prop` in `Exercises` con uno scheletro, e una dimostrazione in `Solutions`, tutti collegati da un'unica etichetta.
