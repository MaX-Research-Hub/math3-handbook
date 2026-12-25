---
title: Note
source: content/F1-proofs/12-lean-proofs/notes.md
source_hash: "2deb1891"
translator: agent
reviewed_by: ""
---

## Storia

La dimostrazione dell'@ex:lp-euclid è una delle più antiche di questo libro. Gli *Elementi* di Euclide, scritti intorno al 300 a.C., dimostrano nel Libro IX, Proposizione 20, che «i numeri primi sono più di qualsiasi quantità assegnata di numeri primi» [@joyce1996b]. Euclide non parla di un insieme infinito. Prende tre primi, forma il loro prodotto più uno, e mostra che un divisore primo di questo numero è un nuovo primo. La forma con $n! + 1$ arrivò dopo.

Anche i consigli su come trovare e scrivere dimostrazioni sono antichi, ma i libri che un lettore può consultare sono del XX secolo. *How to Solve It* di George Pólya del 1945 offre un elenco di domande per ogni fase del lavoro su un problema: comprendere il problema, elaborare un piano, eseguire il piano, guardarsi indietro [@polya2014]. I quattro passi della @sec:reading-proofs seguono la stessa idea, ma dal lato del lettore. Leslie Lamport propose nel 1995 che le dimostrazioni fossero scritte come passi numerati, ciascuno con la propria breve dimostrazione, così che il lettore potesse vedere il piano e controllare ogni passo [@lamport1995]. Le sue dimostrazioni strutturate sono simili all'albero degli obiettivi della @fig:proof-outline, e al modo in cui si costruisce una dimostrazione in Lean.

L'idea che una macchina possa controllare una dimostrazione risale a Gottfried Wilhelm Leibniz, che sognava un linguaggio in cui una disputa si potesse risolvere con un calcolo. Il primo sistema pratico fu Automath, avviato da Nicolaas de Bruijn nel 1967. Nel 1976 Kenneth Appel e Wolfgang Haken dimostrarono il teorema dei quattro colori con una lunga ricerca al calcolatore, e molti matematici furono insoddisfatti perché nessuno poteva controllarla. Georges Gonthier e Benjamin Werner controllarono una dimostrazione completa nell'assistente di dimostrazione Coq nel 2005 [@gonthier2008]. Thomas Hales dimostrò la congettura di Kepler sull'impacchettamento di sfere nel 1998, con lunghi calcoli che i revisori non riuscirono a verificare del tutto. Il suo progetto Flyspeck completò una dimostrazione formale nel 2014 [@hales2017].

Leonardo de Moura avviò Lean nel 2013, e il progetto di Lean 4 fu pubblicato nel 2021 [@demoura2021]. Mathlib nacque nel 2017 come libreria per Lean 3, e passò a Lean 4 nel 2023 [@mathlib2020]. Alla fine del 2020 Peter Scholze chiese alla comunità Lean di controllare un difficile teorema del suo lavoro con Dustin Clausen, come «Liquid Tensor Experiment». La comunità controllò la parte principale in circa sei mesi, e l'intera dimostrazione nel 2022. Da allora, le dimostrazioni formali sono state usate per controllare ricerche nuove, e alcuni gruppi di ricerca scrivono ormai le loro dimostrazioni in Lean fin dall'inizio.

## Dove porta questo capitolo

Ogni volume successivo di questo manuale contiene enunciati Lean per i propri teoremi, e molti di essi hanno dimostrazioni Lean. Le sezioni Lean di F1 introducono la sintassi che si usa lì. Le tattiche della @sec:paper-to-lean bastano per leggere la maggior parte delle brevi dimostrazioni. Le dimostrazioni più lunghe aggiungono tattiche come `linarith`, `positivity`, `field_simp` ed `ext`, e ogni volume spiega una nuova tattica dove la usa per la prima volta.

I metodi della prima metà di questo capitolo si applicano a ogni dimostrazione in ogni volume. Gli errori della @sec:common-faults riappaiono in nuove forme. In N1, la divisione per zero diventa la divisione per una funzione che può annullarsi, e i quantificatori nell'ordine sbagliato diventano la differenza tra continuità e continuità uniforme.

## Altri libri

Il libro di Pólya [@polya2014] è ancora la migliore guida breve alla ricerca di una dimostrazione. *How to Prove It* di Velleman [@velleman2019] è un corso più ampio sulla struttura delle dimostrazioni, con molti esercizi. *Book of Proof* di Hammack [@hammack2018] è gratuito e contiene molte dimostrazioni svolte da leggere con il metodo della @sec:reading-proofs. L'articolo di Lamport [@lamport1995] è breve e vale la pena di leggerlo dopo questo capitolo.

Per Lean, *The Mechanics of Proof* di Heather Macbeth [@macbeth2023] è un primo corso sulle dimostrazioni, con ogni dimostrazione in Lean accanto alla dimostrazione in parole, al livello di questo libro. Il *Natural Number Game* [@buzzard2023] dimostra le regole della @sec:nat-arithmetic in Lean, un livello alla volta, in un browser web. La documentazione di Mathlib [@mathlib2026] è il riferimento per nomi ed enunciati.
