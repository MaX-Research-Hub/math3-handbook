---
title: Note
source: content/G6-riemann-surfaces/06-riemann-roch/notes.md
source_hash: "684f538a"
translator: agent
reviewed_by: ""
---

## Storia

Riemann dimostrò la disuguaglianza nel 1857 per funzioni con poli semplici, con il conteggio della Sezione 6.1 [@riemann1857]. Roch trovò il termine mancante nel 1865 [@roch1865]. Brill e Noether diedero al teorema una forma per sistemi lineari su curve piane [@brillnoether1874]. La maggiorazione per i divisori speciali è di Clifford [@clifford1878b]. Nel 1938 Weil pubblicò una dimostrazione algebrica [@weil1938]. I funzionali della Sezione 6.4, e il lemma secondo cui due di loro differiscono per un fattore che è una funzione, seguono questa linea. Serre dimostrò il teorema di dualità per i fibrati vettoriali su varietà complesse di qualsiasi dimensione nel 1955 [@serre1955b].

Weierstrass enunciò il teorema delle lacune nelle sue lezioni, probabilmente all'inizio degli anni 1860 [@delcentina2008]. Hurwitz osservò che gli ordini che non sono lacune sono chiusi rispetto all'addizione [@hurwitz1893]. La quartica dell'@ex:rroc-klein proviene dall'articolo di Klein sulle trasformazioni di ordine $7$ [@klein1879]. Elkies descrive i suoi flessi e il suo gruppo completo di $168$ automorfismi [@elkies1999].

## Dove porta

Il Capitolo 7 integra i $g$ differenziali olomorfi e dice quali divisori di grado $0$ sono principali. Dimostra che ogni superficie di genere $1$ è un toro. Il Capitolo 8 usa la @prop:rroc-large-degree per dare un embedding di ogni superficie di Riemann compatta in uno spazio proiettivo, e il divisore canonico per studiare le superfici di genere piccolo.

In Mathlib [@mathlib2026] non abbiamo trovato né i divisori su una superficie di Riemann compatta né il teorema di Riemann-Roch.

## Altri libri

Miranda [@miranda1995] dimostra il teorema con i divisori di code di Laurent e suppone che esistano abbastanza funzioni meromorfe. Forster [@forster1981] usa la coomologia dei fasci e dimostra prima che ha dimensione finita.
