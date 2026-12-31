---
title: Note
source: content/G17-geometric-group-theory/11-cube-complexes/notes.md
source_hash: "dbc78b8f"
translator: agent
reviewed_by: ""
---

## Storia

Baudisch studiò questi gruppi nel 1981 sotto il nome di gruppi semiliberi [@baudisch1981]. La rassegna di Charney ne dà un quadro [@charney2007]. Salvetti costruì complessi per i complementari di iperpiani nel 1987 [@salvetti1987]. Nello stesso anno Gromov enunciò la condizione che i link siano flag [@gromov1987]. Sageev costruì complessi cubici a partire da sottogruppi di codimensione 1 nel 1995 [@sageev1995]. Davis e Januszkiewicz dimostrarono nel 2000 che ogni gruppo di Artin ad angoli retti ha indice finito in un gruppo di Coxeter ad angoli retti [@davisjanuszkiewicz2000]. Haglund e Wise introdussero i complessi cubici speciali e il completamento [@haglundwise2008], e Haglund studiò i sottogruppi di indice finito dei prodotti più generali lungo un grafo [@haglund2008]. I teoremi di Kahn e Markovic, di Bergeron e Wise e di Agol uscirono tra il 2012 e il 2013 [@kahnmarkovic2012; @bergeronwise2012; @agol2013].

## Dove porta

Il volume A25 tratta in dettaglio i gruppi che agiscono su complessi cubici e la costruzione di Sageev. G25 contiene i gruppi di Coxeter e i loro complessi, e G31 la geometria delle $3$-varietà.

## Altri libri

I Capitoli II.5 e III.$\Gamma$ di Bridson e Haefliger trattano i complessi cubici e i loro gruppi [@bridsonhaefliger1999]. Il libro di Wise è la fonte per le gerarchie alla base del teorema di Agol [@wise2021]. Per la geometria dei gruppi in generale vedi [@drutukapovich2018].

Mathlib contiene `PresentedGroup`, con cui si può definire $A_\Gamma$, e `Group.ResiduallyFinite` [@mathlib2026]. La definizione `Equiv.extendSubtype` è il @thm:spcc-completion per una lettera. Sceglie le nuove frecce senza nessuna regola, quindi per lettere unite le permutazioni possono non commutare. Lì non abbiamo trovato né complessi cubici né sottogruppi separabili.
