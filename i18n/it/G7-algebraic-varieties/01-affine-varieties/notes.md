---
title: Note
source: content/G7-algebraic-varieties/01-affine-varieties/notes.md
source_hash: "36ed4ab1"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert dimostrò il teorema degli zeri nel 1893 come strumento per la teoria degli invarianti [@hilbert1893]. Rabinowitsch dedusse la sua forma forte dalla forma debole in un articolo di una pagina, con una variabile in più [@rabinowitsch1930]. La stessa variabile rende $D(f)$ una varietà affine nella @prop:avar-principal. Lasker decompose gli ideali di polinomi in ideali primari nel 1905 [@lasker1905], e Noether dedusse queste decomposizioni dalla condizione sulle catene nel 1921 [@noether1921].

Nel 1944 Zariski introdusse una topologia sull'insieme delle valutazioni di un campo di funzioni algebriche e dimostrò che questo spazio è quasicompatto [@zariski1944]. La topologia sulle varietà con gli insiemi degli zeri porta il suo nome.

Motzkin e Taussky dimostrarono nel 1955 che la varietà delle coppie di matrici che commutano è irriducibile [@motzkintaussky1955]. Questo è l'@exr:avar-commuting. Ax dimostrò il teorema dell'@exr:avar-ax mediante una riduzione ai campi finiti [@ax1969].

## Dove porta

Il Capitolo 2 aggiunge i punti all'infinito e dimostra lo stesso dizionario per le varietà proiettive. Il Capitolo 3 definisce le funzioni sugli insiemi aperti che non sono principali e le applicazioni date da rapporti. I Capitoli 4 e 5 trattano la dimensione e gli spazi tangenti. L'ultima sezione del Capitolo 12 ritorna ai punti chiusi dello spettro e dice che cosa aggiungono le funzioni nilpotenti.

In Mathlib [@mathlib2026], `MvPolynomial.zeroLocus` e `MvPolynomial.vanishingIdeal` sono le applicazioni $V$ e $I$ per i polinomi. Il Nullstellensatz forte è `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`, e la parte 3 del @thm:avar-dictionary per $X = \mathbb{A}^n$ è `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton`. I punti chiusi di uno spazio topologico sono `closedPoints`.

## Altri libri

[@shafarevich2013, Capitolo I] tratta gli insiemi chiusi e le applicazioni polinomiali nella Sezione 2 e gli insiemi irriducibili nella Sezione 3. [@reid1988, Capitolo II] è un breve corso introduttivo con lo stesso dizionario. [@harris1992, Lezioni 1 e 2] offre un'ampia gamma di esempi, per la maggior parte proiettivi. [@mumford1999] parte dalle varietà con insiemi chiusi irriducibili e prosegue verso gli schemi.
