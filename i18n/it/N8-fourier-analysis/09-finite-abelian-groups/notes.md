---
title: Note
source: content/N8-fourier-analysis/09-finite-abelian-groups/notes.md
source_hash: "801949fa"
translator: agent
reviewed_by: ""
---

## Storia

Gauss trovò una trasformata rapida molto prima che esistessero i computer. Il suo trattato in latino sull'interpolazione con somme di coseni e seni divide un insieme di valori equidistanti in insiemi più piccoli e combina i risultati. Fu scritto intorno al 1805 e stampato solo nel 1866, nelle sue opere complete [@gauss1866]. [@heideman1984] descrive il testo e i lavori successivi che si avvicinarono alla stessa idea. Cooley e Tukey pubblicarono il loro articolo di cinque pagine nel 1965 [@cooley1965].

Dirichlet dimostrò il suo teorema sui primi in progressioni aritmetiche nel 1837 [@dirichlet1837]. Scrisse i caratteri con radici dell'unità, senza la nozione generale di gruppo. Walsh introdusse nel 1923 un sistema ortonormale completo di funzioni su un intervallo che assumono i valori $1$ e $-1$ lontano dai loro salti [@walsh1923].

## Dove porta

Il Capitolo 10 colloca la circonferenza, la retta, gli interi e i gruppi finiti in un'unica teoria, la dualità di Pontryagin. Il Capitolo 11 torna a $\mathbb{Z}/N\mathbb{Z}$ e mostra che una funzione e la sua trasformata non possono avere entrambe pochi valori non nulli. T3, *Teoria analitica dei numeri*, usa i caratteri di Dirichlet per i primi, e C6, *Elaborazione dei segnali*, usa la trasformata rapida per filtrare e comprimere segnali.

## Altri libri

[@steinshakarchi2003a, Capitoli 7 e 8] tratta i gruppi abeliani finiti e poi dimostra il teorema di Dirichlet nella sua forma completa. [@levin2017] è un libro sui tempi di mescolamento, e [@higham2002, Capitolo 24] studia gli errori di arrotondamento della trasformata rapida.

Mathlib ha i caratteri di un gruppo abeliano finito come `AddChar G ℂ`, e per $\mathbb{Z}/N\mathbb{Z}$ l'isomorfismo con il gruppo duale è `AddChar.zmodAddEquiv` [@mathlib2026]. Il @thm:fagr-orthogonality è `AddChar.wInner_cWeight_eq_boole`, la somma sui caratteri nell'@eq:fagr-dual-orthogonality è `AddChar.sum_apply_eq_ite`, e la base dei caratteri è `AddChar.complexBasis`. La trasformata su $\mathbb{Z}/N\mathbb{Z}$ è `ZMod.dft`, una somma senza fattore data da `ZMod.dft_apply`, con l'inversione `ZMod.invDFT_apply`. Il @thm:fagr-double-dual è `AddChar.doubleDualEquiv`. I caratteri di Dirichlet sono `DirichletCharacter`, e il teorema di Dirichlet è `Nat.infinite_setOfPred_prime_and_eq_mod`. In Mathlib non abbiamo trovato né la trasformata rapida né quella di Walsh-Hadamard. Un modulo Lean per questo capitolo sarebbe `Math3/N8/Ch09FiniteAbelianGroups.lean`.
