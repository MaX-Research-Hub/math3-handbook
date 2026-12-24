---
title: Note
source: content/S21-counting-and-probability/03-choosing-subsets/notes.md
source_hash: "55c81aaf"
translator: agent
reviewed_by: ""
---

## Storia

Mahavira scrisse il *Ganita Sara Samgraha* in India e il libro è datato 850 d.C. Contiene regole per permutazioni e combinazioni, che erano un argomento di particolare interesse nella matematica giaina [@oconnor2000mv].

In Europa, Jakob Bernoulli dedicò la seconda parte del suo *Ars conjectandi* alle permutazioni e alle combinazioni [@bernoulli1713]. Il libro fu stampato a Basilea nel 1713. A Bernoulli questi conteggi servivano per le probabilità nei giochi e nelle prove ripetute.

Il simbolo $\binom{n}{k}$ appare nel 1826, in *Die Combinatorische Analyse* di Andreas von Ettingshausen. Molte calcolatrici mostrano la forma nCr. George Chrystal usò questa forma nella sua *Algebra* del 1899 [@miller2026st].

## Dove porta questo capitolo

Il Capitolo 4 dispone i coefficienti binomiali nel triangolo di Tartaglia e dimostra la regola di Tartaglia contando in due modi, come nella @prop:cmb-chair. Il Capitolo 5 mostra che $\binom{n}{k}$ è il coefficiente di $a^{n-k} b^k$ in $(a + b)^n$ (@thm:bnt-binomial) e dimostra il @cor:cmb-sum ancora per via algebrica (@prop:bnt-row-sum). Nella @sec:eql-counting la probabilità di una mano di carte è un rapporto tra due coefficienti binomiali.

D1, *Matematica discreta*, conta in generale le combinazioni con ripetizione, e il metodo di stelle e barre della @sec:cmb-stars è un caso dei suoi risultati.

## Altri libri

Patrick [@patrick2007] decide in ogni problema se l'ordine conta, e conta comitati, mani di carte e distribuzioni di oggetti uguali. Benjamin e Quinn [@benjamin2003] dimostrano molte identità dei coefficienti binomiali contando un insieme in due modi, come nella @prop:cmb-chair.
