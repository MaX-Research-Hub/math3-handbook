---
title: Note
source: content/G6-riemann-surfaces/08-algebraic-curves/notes.md
source_hash: "2eeefd8d"
translator: agent
reviewed_by: ""
---

## Storia

Riemann [@riemann1857] partì da un'equazione algebrica fra due variabili e costruì la sua superficie. Classificò le equazioni secondo i loro campi di funzioni: due equazioni stanno insieme se ognuna si può trasformare nell'altra con sostituzioni razionali. Nel 1882 Dedekind e Weber [@dedekindweber1882] invertirono l'ordine. Partirono dal campo, un'estensione finita di $\mathbb{C}(x)$, ne ricavarono i punti della superficie e dimostrarono il teorema di Riemann-Roch per via algebrica. Il @thm:acrv-equivalence è vicino al loro punto di vista.

Max Noether [@noether1880] studiò le curve date dai differenziali olomorfi. Il teorema dell'@exr:acrv-noether porta il suo nome. Chow [@chow1949] dimostrò nel 1949 che i sottoinsiemi analitici chiusi di uno spazio proiettivo sono algebrici. Serre [@serre1956] estese il confronto ai fasci coerenti e alla loro coomologia nel 1956.

## Dove porta

Il Capitolo 9 trova tutte le superfici semplicemente connesse e scrive ogni superficie come quoziente di una di esse. Il Capitolo 10 costruisce le curve modulari come quozienti del semipiano, calcola il loro genere e mostra in un esercizio che $X(7)$ è la quartica di Klein. Le curve di questo capitolo sono il primo caso di geometria algebrica, dove $\mathbb{C}$ viene sostituito da altri campi e le curve da varietà di dimensione superiore.

In Mathlib [@mathlib2026] abbiamo trovato le estensioni di campo, il grado di trascendenza, le curve ellittiche date da equazioni di Weierstrass e la loro legge di gruppo. Non abbiamo trovato il campo di funzioni di una superficie di Riemann compatta, i sistemi lineari su una superficie, l'applicazione canonica né la formula del genere per le curve piane.

## Altri libri

Miranda [@miranda1995] tratta gli embedding proiettivi, l'applicazione canonica e le equazioni delle curve di genere piccolo con molti esempi, e suppone all'inizio che esistano abbastanza funzioni meromorfe. Griffiths e Harris [@griffithsharris1978, Capitolo 2] studiano le curve canoniche e dimostrano il teorema di Noether. Kirwan [@kirwan1992] si limita alle curve piane e dimostra la formula del genere con punti singolari. Fulton [@fulton1969] lavora per via algebrica su un campo algebricamente chiuso qualsiasi, e dimostra la formula del genere per le curve con punti multipli ordinari. Forster [@forster1981, Sezione 17] dimostra l'embedding dato da un divisore di grado almeno $2g + 1$ con la coomologia dei fasci.
