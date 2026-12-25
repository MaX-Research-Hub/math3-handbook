---
title: Dove andare adesso
source: content/F7-type-theory/99-back/02-f7-where-next.md
source_hash: "ed4c1579"
translator: agent
reviewed_by: ""
---

Ora sai scrivere λ-termini, dare loro un tipo e dimostrare che i termini tipati non hanno riduzioni infinite, con il metodo di Tait per i tipi semplici e con i candidati di riducibilità di Girard per il Sistema F. Sai trasformare una dimostrazione in un programma e viceversa, eliminare i tagli da una derivazione di sequenti e leggere un teorema gratuito da un tipo polimorfo. Hai costruito verificatori di tipi per i tipi dipendenti, scritto i ricursori dei tipi induttivi e seguito il calcolo delle costruzioni induttive fino al kernel di Lean. Sai che cosa controlla Lean e di che cosa si fida, e quanto è forte la sua teoria dei tipi. Queste competenze aprono diverse strade.

## F13 Teoria della dimostrazione

I Capitoli 4 e 6 dimostravano l'eliminazione del taglio per la logica proposizionale intuizionistica e la normalizzazione del Sistema F, e il Capitolo 13 confrontava la forza delle teorie. F13 misura la forza di una teoria con gli ordinali di cui la teoria dimostra il buon ordinamento e con le funzioni di cui dimostra la totalità. Dimostra il teorema di Gentzen sulla coerenza dell'aritmetica di Peano con l'eliminazione del taglio fino all'ordinale $\varepsilon_0$. Richiede anche F3 e F5.

## F11 Teoria omotopica dei tipi

Il Capitolo 11 leggeva la dimostrazione di un'uguaglianza come un cammino ed enunciava l'assioma di univalenza. F11 costruisce la matematica su quella lettura: i tipi si comportano come spazi, i tipi induttivi superiori come il cerchio sono tipi con cammini come costruttori, e i gruppi di omotopia delle sfere si calcolano con programmi. Il suo traguardo è il teorema di sospensione di Freudenthal. Richiede anche G5.

## F24 Formalizzazione su larga scala

Il Capitolo 12 leggeva il kernel di Lean e gli assiomi che un teorema usa. F24 riguarda l'altro estremo: come si progetta, si pianifica e si verifica un grande progetto di matematica formalizzata, con Mathlib come esempio principale. Richiede anche A10 Algebra omologica.

## F3 Teoria degli insiemi

Le sezioni di collegamento dei Capitoli 10 e 13 nominavano ZFC, la gerarchia cumulativa e i cardinali inaccessibili, e il Capitolo 13 collocava le teorie dei tipi di questo libro tra le teorie degli insiemi. F3 le sviluppa a partire dagli assiomi: ordinali e cardinali, l'assioma della scelta e la gerarchia cumulativa, in cui lo stadio con indice inaccessibile è un modello di ZFC. Il suo ultimo capitolo legge gli insiemi in Lean.

## F6 Teoria delle categorie

Le sezioni di collegamento dei Capitoli 3, 5 e 11 nominavano le categorie cartesiane chiuse, le trasformazioni naturali e le equivalenze di categorie. F6 le sviluppa per intero. Il λ-calcolo con tipi semplici è il linguaggio interno di una categoria cartesiana chiusa, e i teoremi gratuiti del Capitolo 5 sono trasformazioni naturali. F10 Teoria dei topos, che si basa su F6, studia i topos, categorie con una logica interna in cui si può ragionare come con gli insiemi.

## F5 Calcolabilità

La sezione di collegamento del Capitolo 1 nominava il λ-calcolo come modello di calcolo. F5 dimostra che il λ-calcolo calcola esattamente le funzioni ricorsive parziali e che nessun algoritmo decide se un λ-termine ha una forma normale. Il Capitolo 2 di questo libro mostrava perché nessun calcolo tipato che termina sempre può calcolare ogni funzione calcolabile.

## Altri libri

Le note alla fine di ogni capitolo indicano i libri e gli articoli che ne approfondiscono l'argomento. Il libro di Girard, Lafont e Taylor è un breve complemento della Parte II. Il libro di Sørensen e Urzyczyn tratta le Parti I e II e il λ-cubo più in dettaglio, e il libro di Nederpelt e Geuvers è un'introduzione più graduale alla Parte III. Il libro di Barendregt è il riferimento sul λ-calcolo non tipato. Il libro sulla teoria omotopica dei tipi, scritto da molti autori nel 2013, è la base di F11.
