---
title: Note
source: content/G17-geometric-group-theory/10-mapping-class-groups/notes.md
source_hash: "f6e84200"
translator: agent
reviewed_by: ""
---

## Storia

Dehn pubblicò il suo studio del gruppo delle classi di applicazioni nel 1938 [@dehn1938]. Lickorish arrivò ai twist dalle 3-varietà: aveva bisogno di omeomorfismi delle superfici per incollare questi spazi a partire da pezzi semplici [@lickorish1962]. La successione di Birman nasce dal suo studio dei gruppi delle trecce [@birman1969].

## Dove porta

*Gruppi lineari.* $\operatorname{Mod}(S_g)$ è isomorfo a un gruppo di matrici su un campo? Per $g = 1$ e $g = 2$ lo è. Nel dicembre 2026 Brevidelli descrive ancora la questione come aperta per $g \geq 3$ [@brevidelli2026]. *Proprietà (T).* Per $g = 1$ e $g = 2$ il gruppo non ce l'ha. Per genere maggiore esistono due preprint. Andersen afferma che non vale per $1 \leq g \leq 4$; una prima versione con un'affermazione per ogni $g \geq 2$ conteneva un errore [@andersen2007]. Yang afferma che $\operatorname{Mod}(S_g)$ ha la proprietà (T) esattamente per $g \geq 5$ [@yang2026]. Nessuno dei due testi è stato sottoposto a revisione, e non abbiamo controllato nessuna delle due dimostrazioni.

*Altri volumi.* G18 studia le 3-varietà che si ottengono incollando superfici, dove il tipo della classe di applicazioni determina la geometria. G33 studia l'intero gruppo dei diffeomorfismi di una superficie, di cui $\operatorname{Mod}(S)$ è il gruppo delle componenti.

## Altri libri

Quello di Farb e Margalit [@farbmargalit2012] è il testo di riferimento. Dimostra ciò che enunciamo sulle isotopie, sulla successione di Birman e sui tre tipi di classi. Quello di Clay e Margalit [@claymargalit2017] è un primo libro di teoria geometrica dei gruppi con capitoli sulle trecce e sui gruppi delle classi di applicazioni. La rassegna di Korkmaz [@korkmaz2002] raccoglie l'omologia dei gruppi. Mathlib contiene $\mathrm{SL}(2, \mathbb{Z})$ e i suoi generatori, ma nel dicembre 2026 non contiene gruppi delle classi di applicazioni [@mathlib2026].
