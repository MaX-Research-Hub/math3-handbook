---
title: Note
source: content/S20-sequences-and-series/08-proof-by-induction/notes.md
source_hash: "fe5caead"
translator: agent
reviewed_by: ""
---

## Storia

Florian Cajori fece risalire il metodo di questo capitolo a Francesco Maurolico, Blaise Pascal, Pierre de Fermat e Jakob Bernoulli, e osservò che nessuno di loro gli diede un nome speciale [@cajori1918, pagine 197-198]. Maurolico, un maestro in Sicilia, scrisse il suo libro di aritmetica nel 1557; il libro fu stampato nel 1575. Contiene una dimostrazione per induzione che è stata chiamata la prima autentica. La sua Proposizione XV è il risultato della @prop:dmn-odd: la somma dei primi $n$ numeri dispari è l'$n$-esimo quadrato [@oconnor2010ma].

John Wallis, nella sua *Arithmetica infinitorum* del 1656, trovò una regola per le somme di quadrati a partire da pochi casi e la chiamò «per modum inductionis», per via d'induzione [@cajori1918, pagina 198; @wallis1656]. Era induzione nel senso di una congettura tratta da esempi, il metodo contro cui mette in guardia la @sec:dmn-patterns. Jakob Bernoulli, nel 1686, migliorò il metodo con l'osservazione che una regola vera per $n$ è vera anche per $n + 1$ [@cajori1918, pagina 199].

Il nome arrivò più tardi. Nel 1838 Augustus De Morgan scrisse l'articolo «Induction (Mathematics)» per la *Penny Cyclopaedia* di Londra. Propose il nome «induzione successiva», e alla fine dell'articolo usò le parole «induzione matematica». Cajori non trovò un uso precedente di questo nome. Isaac Todhunter lo rese popolare nei suoi manuali, e Richard Dedekind scrisse «vollständige Induktion», induzione completa, nel 1887 [@cajori1918, pagine 200-201].

Eulero osservò in una lettera, stampata nel 1774, che $41 - x + x^2$ è primo per ogni $x$ da 0 a 40 [@euler1772]. Con $x = n + 1$ si ottiene $n^2 + n + 41$. Pierre de Fermat congetturò che ogni numero $2^{2^k} + 1$ sia primo, ed Eulero dimostrò in un articolo scritto nel 1732 che $2^{32} + 1$ è divisibile per 641 [@euler1738; @oconnor2018p].

## Letture consigliate

Il breve libro di Sominskii è un intero corso di dimostrazioni per induzione, con somme, divisibilità e disuguaglianze come quelle di questo capitolo [@sominskii1961]. Hammack dedica un capitolo all'induzione e all'induzione forte al livello di un primo corso universitario [@hammack2018, Capitolo 10]. Graham, Knuth e Patashnik risolvono il rompicapo delle torri di Hanoi con una congettura e una dimostrazione per induzione [@graham1994, Sezione 1.1]. Nell'assistente di dimostrazione Lean, una dimostrazione per induzione sui numeri interi usa la regola `Nat.rec`, e l'induzione a partire da un valore iniziale $m$ è il lemma `Nat.le_induction` della libreria Mathlib [@mathlib2026].

## Dove porta questo capitolo

Il Capitolo 9 trova le somme $1^2 + 2^2 + \dots + n^2$ e $1^3 + 2^3 + \dots + n^3$, e l'induzione è uno dei modi per dimostrarle. I Capitoli 10 e 11 studiano somme infinite e usano disuguaglianze tra potenze come quelle della @sec:dmn-divisibility. S21, *Calcolo combinatorio e probabilità*, dimostra per induzione fatti sul numero di disposizioni. F1, *Dimostrazioni*, studia l'induzione, l'induzione forte e il minimo elemento di un insieme di numeri interi con pieno rigore, e dimostra che una scomposizione in primi è unica. D1, *Matematica discreta*, risolve in generale regole come $M_{n + 1} = 2M_n + 1$, e N3, *Analisi reale*, costruisce i numeri reali attraverso dimostrazioni di questo tipo.
