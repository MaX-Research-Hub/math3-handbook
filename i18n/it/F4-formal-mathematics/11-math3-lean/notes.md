---
title: Note
source: content/F4-formal-mathematics/11-math3-lean/notes.md
source_hash: "87a49e8c"
translator: agent
reviewed_by: ""
---

## Storia

Gli strumenti di questo capitolo sono giovani. Lake, il sistema di compilazione e il gestore di pacchetti di Lean 4, fa parte della distribuzione di Lean 4. Il gestore di versioni `elan` è, secondo la sua stessa descrizione, un fork di `rustup`, lo strumento che svolge lo stesso lavoro per Rust [@elan2026]. Rust ha la stessa coppia di file di Lean: uno che fissa la versione del compilatore e uno di blocco (*lock file*) che fissa ogni pacchetto. Lean ha aggiunto una data all'attributo `deprecated` nel 2024, e ora Mathlib richiede la data per ogni deprecazione ed elimina i vecchi alias dopo sei mesi [@mathlibstyle2026]. Le versioni mensili di Lean e i tag di Mathlib con gli stessi nomi riducono il pin di un progetto a una riga in ciascuno di due file [@leanreleases2026].

I legami tra un testo e le dichiarazioni Lean sono precedenti a math3-lean. Il comando `\lean` di `leanblueprint` associa, per un nodo di un blueprint, le dichiarazioni Lean che lo dimostrano, e lo strumento colora il nodo quando sono dimostrate [@massot2021]. Il Capitolo 10 ha usato questi blueprint. math3-lean ribalta la direzione: l'etichetta risiede in Lean, l'attributo la verifica, e il testo indica solo l'etichetta [@math3lean2026].

## Dove porta

Ogni volume della serie che ottiene una libreria è collegato nel modo della Sezione 11.5, quindi i conteggi della @fig:m3l-coverage crescono a ogni versione di math3-lean. Mathlib stesso esegue lo stesso tipo di controlli su ogni pull request, su scala molto più ampia [@mathlib2026].

## Altri libri

Il README di math3-lean spiega in forma breve la struttura, la compilazione, gli esercizi e i controlli, e il suo file CONTRIBUTING dà le regole per un nuovo capitolo e un nuovo volume [@math3lean2026]. La guida allo stile di Mathlib dà le regole per i nomi, le deprecazioni e le pull request che math3-lean segue [@mathlibstyle2026].
