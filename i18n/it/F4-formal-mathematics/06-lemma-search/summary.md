---
title: Riepilogo
source: content/F4-formal-mathematics/06-lemma-search/summary.md
source_hash: "3dd1afa0"
translator: agent
reviewed_by: ""
---

- Cerca nell'ordine della @fig:srch-opening: un tentativo sul nome, una ricerca nella libreria, un pattern, le parole, e alla fine una dimostrazione tua. Ogni passo costa più del precedente.
- Un tentativo segue le convenzioni di denominazione della Sezione 5.5. Verificalo con `#check`, `#check @` per gli argomenti impliciti, il riquadro del mouse, il completamento automatico e il salto alla definizione. I vicini di un nome spesso esistono con una sola parola cambiata.
- Una ricerca nella libreria (la @def:srch-library-search) unifica la conclusione di ogni candidato con l'obiettivo e chiude le ipotesi rimanenti dal contesto. Un indice delle conclusioni, costruito alla prima chiamata, la rende veloce. `exact?` chiude l'obiettivo, `apply?` elenca le risposte parziali e `rw?` elenca le riscritture. Nessuna di esse combina lemmi di pari importanza né fa algebra sull'obiettivo.
- Il termine che una ricerca trova passa attraverso il kernel come qualsiasi altro termine, quindi la ricerca non aggiunge fiducia (la @prop:srch-exact-question). Mantieni la riga stampata nel file, non la ricerca.
- Una ricerca per pattern (la @def:srch-type-search) trova le dichiarazioni che contengono un pattern con buchi `_` e `?a`. Loogle prima seleziona le dichiarazioni che usano tutte le costanti, poi unifica. Usa `?a` per legare posizioni, `⊢` per la conclusione e le forme di Mathlib.
- Un servizio web esegue la propria versione di Mathlib, che può differire dal tuo pin. Verifica ogni nome nel tuo progetto. `#find` cerca nei tuoi import, ma è pratico solo con import ridotti.
- Una ricerca a parole, come LeanSearch, confronta significati, non parole. I servizi possono cessare o chiudere; la documentazione, le docstring dei moduli e il codice sorgente in `.lake/packages/mathlib` sono sempre disponibili.
- Quando un fatto manca, dimostralo, enuncialo nel tipo più generale che la dimostrazione consente, dagli un nome secondo le convenzioni nel tuo namespace e mettilo al suo posto.
- Una ricerca fallisce quando l'obiettivo è una forma modificata di un lemma, per esempio con una sostituzione. Trasforma l'obiettivo nella forma della libreria e la ricerca fa il resto.
